# Player DOOH e toolchain de firmware para set-top boxes Android

Sistema de mídia digital para telas em pontos físicos: um player Android dedicado, o firmware customizado do aparelho que o executa, e as ferramentas de build, provisionamento e operação remota da frota.

> **Repositório de vitrine.** O código-fonte deste projeto é proprietário e permanece privado. Este README documenta o projeto (problema, arquitetura e decisões técnicas) para fins de portfólio. Não há código de produção publicado aqui, e detalhes de negócio, endpoints, credenciais e dados de clientes foram deliberadamente omitidos ou generalizados.

[Read this in English](#english-version)

---

## O problema

A operação usava set-top boxes Android de baixo custo (SoC ARM Allwinner H313, Android 10) rodando um player de terceiros distribuído apenas como APK, sem código-fonte. Isso criava três problemas encadeados:

1. **Sem controle sobre o software.** Qualquer ajuste (orientação da tela, layout, comportamento de rede) só era possível editando o bytecode do APK de terceiro. Cada mudança era frágil e não sobrevivia à versão seguinte do fornecedor.
2. **Defeitos de campo que exigiam visita presencial.** Congelamento de vídeo, relógio errado após queda de energia, player que não subia depois de reiniciar. Cada ocorrência significava deslocamento até o ponto físico.
3. **Preparo de aparelho novo era manual e irreprodutível.** Cada unidade era configurada à mão, com resultado diferente entre aparelhos e sem forma confiável de reproduzir uma unidade que funcionava.

O objetivo foi trazer a pilha inteira para dentro: o player, o firmware que o hospeda e o processo que transforma um aparelho de fábrica em um ponto de mídia operante.

## A solução

Três camadas, construídas em conjunto porque nenhuma resolve o problema sozinha.

**1. Player Android próprio.** Aplicativo dedicado que baixa a programação (JSON) e as mídias do servidor, monta a playlist filtrada por data, hora e dia da semana, e reproduz em loop contínuo. Suporta divisão de tela em regiões, barra de informações configurável (relógio, data, clima, câmbio, texto, logomarca), comunicados intercalados, orientação retrato ou paisagem definida pelo servidor, e rodízio de itens entre voltas da playlist. Opera offline com o último conteúdo válido em cache.

**2. Firmware customizado.** Imagem do aparelho reconstruída com o player embarcado como aplicativo privilegiado do sistema, permissões pré-concedidas, decodificação de vídeo corrigida e o player como aplicação inicial. Um aparelho novo recebe a imagem e já sobe operante.

**3. Ferramental de operação.** Scripts de dump, build, gravação e provisionamento via ADB, watchdog externo, canal de comando remoto e envio de relatório de exibição.

```
   Servidor de conteúdo                       Aparelho em campo
  +--------------------+                +---------------------------+
  | programação (JSON) |   HTTP (pull)  |  Serviço atualizador      |
  | arquivos de mídia  |<---------------|   . baixa programação     |
  | manifesto de       |                |   . baixa mídias faltantes|
  | atualização (OTA)  |                |   . valida tamanho + MD5  |
  +--------------------+                |   . checa update do app   |
           ^                            +------------+--------------+
           |                                         | broadcast
           | relatório de exibição                   v
           | heartbeat / comandos            +---------------------+
           +---------------------------------|  Activity do player |
                                             |   . playlist        |
                                             |   . regiões de tela |
                                             |   . barra de info   |
                                             |   . watchdog        |
                                             +---------------------+

  Ciclo de firmware (fora do fluxo de runtime):

  aparelho "golden" --dump--> partições --patch--> imagem --gravação--> aparelho novo
                                          (binário)            (ADB)
```

## Decisões e desafios de arquitetura

### Reescrever o player em vez de continuar aplicando patch no APK de terceiro

A primeira fase do projeto foi engenharia reversa: desmontar o APK do fornecedor, localizar as estruturas de configuração e a lógica de agendamento, e aplicar correções direto no bytecode. Isso funcionou como diagnóstico e como prova de que o comportamento desejado era possível naquele hardware, mas não era base de manutenção: cada patch dependia de posições exatas dentro do APK, e não havia forma de testar ou versionar as mudanças.

A decisão foi usar aquela fase como especificação executável. O comportamento observado no player de terceiro (formato do JSON de programação, regras de agendamento, semântica das regiões de tela) virou requisito documentado, e o player foi reescrito do zero com o mesmo contrato de servidor. Isso preservou a compatibilidade com o backend existente, que não podia ser alterado no mesmo ciclo, e ao mesmo tempo devolveu controle total sobre o cliente.

Um efeito colateral relevante: durante a reescrita foi possível corrigir defeitos herdados que existiam no player original, agora com o benefício de conhecer a causa em vez de apenas o sintoma.

### O decodificador de vídeo do fabricante era o gargalo, e a correção foi desligá-lo

O sintoma era uma tela preta perceptível entre cada item da playlist. A investigação por logs do sistema mostrou que a biblioteca de decodificação de vídeo do fornecedor do SoC não implementava o modo de buffer dinâmico introduzido no Android 10. A cada troca de vídeo o decodificador era destruído e recriado, caía em um modo de cópia, e realocava um conjunto grande de buffers gráficos. O custo registrado nos testes ficou em torno de 950 ms de tela preta por transição.

A solução contraintuitiva foi desabilitar o decodificador de hardware e forçar o caminho de software. Isso foi feito no firmware, não no aplicativo: a entrada do codec do fabricante foi invalidada nos arquivos de configuração de mídia do sistema, o que faz o Android recair automaticamente no decodificador de software. A transição caiu para a ordem de 50 ms.

O trade-off foi medido antes de ser aceito: o decodificador de software consome de 25% a 35% de um núcleo para o perfil de vídeo usado nas telas, em um SoC de quatro núcleos, e suporta com folga a resolução em uso. Trocar capacidade de decodificação ociosa por transições limpas era o negócio certo para uma tela que exibe conteúdo em loop o dia inteiro.

Detalhe de implementação que exigiu cuidado: os patches são aplicados em arquivos dentro de um sistema de arquivos ext4 embutido em uma imagem de firmware, sem montar a imagem. Para não invalidar a estrutura, as substituições preservam o comprimento exato das strings originais e os checksums afetados são recalculados. Alterar o tamanho teria deslocado o conteúdo e corrompido a partição.

### Vídeos fora de especificação precisavam de um teto de tempo, não de rejeição

Com o decodificador de software, materiais entregues fora da especificação (taxa de quadros alta) não eram decodificados em tempo real e se esticavam: um item contratado para 15 segundos chegou a ocupar 24 segundos de tela. Rejeitar esses arquivos não era opção, porque a operação não controla o que o anunciante envia.

A resposta foi tratar a duração como contrato, e não como consequência da reprodução. Cada item recebe um teto de tempo com margem sobre a duração esperada, e o avanço da playlist é forçado ao atingir esse teto. O ciclo passa a ser previsível independentemente da qualidade do arquivo recebido.

### Relógio confiável em um aparelho sem relógio confiável

Toda a lógica de agendamento (o que toca, em que data, em que faixa de horário, em que dia da semana) e o reinício diário programado dependem do relógio do sistema. O hardware não tem relógio de tempo real com bateria confiável: após uma queda de energia no ponto, o aparelho podia voltar com a data zerada. O resultado seria pior do que um erro visível, seria conteúdo errado no ar sem ninguém perceber.

A estratégia tem duas camadas, e a ordem importa:

1. **Âncora monotônica local, aplicada antes de depender de rede.** A última hora conhecida como boa é persistida em disco. No boot, se o relógio do sistema está atrás da âncora, ele é empurrado para frente até ela. Se está adiante, a âncora avança. O relógio nunca retrocede, mesmo sem internet no momento do boot.
2. **Sincronização com o servidor a cada ciclo de atualização.** A hora autoritativa vem do servidor e é aplicada, com rejeição de respostas implausíveis, e a âncora é atualizada em seguida.

A camada 1 existe porque a camada 2 pode não estar disponível justamente no pior momento: um ponto que voltou de queda de energia e ainda não reconectou.

### Permissões privilegiadas sem root, via firmware

O player precisa de capacidades que um aplicativo comum não tem: instalar APK silenciosamente (atualização própria), reiniciar o aparelho (reinício programado) e ajustar o relógio do sistema (sincronização). Depender de root em campo é frágil e varia entre aparelhos.

A decisão foi embarcar o aplicativo no firmware como aplicativo privilegiado, assinado de forma coerente com a plataforma, e declarar as permissões correspondentes no arquivo de permissões privilegiadas do sistema. Junto disso, as permissões de execução (armazenamento) são pré-concedidas na configuração de permissões padrão do firmware, o que elimina o diálogo de permissão no primeiro boot. Um ponto de mídia não tem alguém na frente da tela para tocar em "permitir".

### Atualização remota do aplicativo, e a armadilha de assinatura

O player consulta um manifesto de atualização no servidor, baixa o APK, valida integridade e instala. A instalação usa o instalador de pacotes do sistema, viável porque o aplicativo é privilegiado.

Duas restrições moldaram essa parte:

* **A validação do APK baixado depende do esquema de assinatura v1.** A API usada para inspecionar um APK avulso, nesta versão do Android e nesta placa, só enxerga a assinatura antiga. Assinado apenas com os esquemas modernos, o pacote é rejeitado pela própria validação e a atualização nunca ocorre. O build assina com v1, v2 e v3 simultaneamente.
* **A chave de assinatura é imutável na prática.** Trocar a chave quebraria a atualização de todos os aparelhos já instalados em campo, que passariam a rejeitar o novo pacote. Isso está registrado como restrição explícita na configuração de build, e não como conhecimento tácito de quem escreveu o código.

O manifesto controla a adoção por token de release, com registro de aplicação e de falha, para que um pacote problemático não entre em laço de reinstalação.

### Autorrecuperação, porque o custo real é a visita técnica

Cada falha que exige deslocamento até o ponto é cara. O sistema foi construído partindo do princípio de que ninguém vai estar lá.

* **Watchdog de reprodução dentro do próprio aplicativo.** Verifica periodicamente se a reprodução avançou. Se o estado ficar parado além de um limite, dispara recuperação, com intervalo mínimo entre tentativas para não entrar em laço.
* **Watchdog externo.** Script independente que acompanha o relatório de exibição gravado pelo aparelho e detecta ausência de progresso mesmo quando o processo do aplicativo está formalmente vivo.
* **Reinício diário programado**, agendado pelo gerenciador de alarmes do sistema e reagendado após boot a partir do horário persistido, para que um aparelho reiniciado fora de hora não perca a agenda.
* **Modo offline com cache validado.** Cada arquivo local é conferido por tamanho e hash antes de ser usado. Arquivo corrompido é descartado e rebaixado, e o player continua com o que tem em vez de exibir tela preta.
* **Reabertura automática** caso o player perca o foco para outro processo do sistema, e subida garantida no boot via receptor de inicialização.

### Diagnóstico remoto com orçamento de rede pequeno

Os pontos ficam em conexões de qualidade variável, então observabilidade não podia custar banda relevante.

* **Canal UDP leve** com heartbeat e comandos, resolvendo o servidor a partir da configuração já existente e reconectando sozinho. Comandos passam por normalização e por verificação de destino, para que um aparelho só execute o que foi endereçado a ele.
* **Relatório de exibição** enviado ao servidor no ciclo de atualização, com rotação local do arquivo para não crescer indefinidamente no armazenamento do aparelho.
* **Captura de tela sob demanda**, enviada como quadros para inspeção visual remota, com duração máxima de sessão embutida para que uma sessão esquecida se encerre sozinha.
* **Tela de diagnóstico em campo** acionada por teclas de função no controle remoto, mostrando estado da playlist, comunicados carregados e uso de armazenamento. É o que permite a alguém não técnico no local descrever o problema com precisão por telefone.

### O firmware como artefato reprodutível

Preparar aparelho novo à mão não escala e não é auditável. O processo foi transformado em pipeline:

1. **Dump** de todas as partições de um aparelho de referência já validado, com manifesto e hashes.
2. **Reconstrução** em um container de imagem aceito pela ferramenta de gravação do fabricante. A ferramenta não aceita um dump bruto do armazenamento, então a imagem é montada preservando os metadados do container e substituindo apenas as cargas de partição.
3. **Patches** aplicados sobre a imagem: player embarcado como aplicativo privilegiado, permissões, configuração de codecs, aplicação inicial.
4. **Gravação e provisionamento** via ADB, com verificação posterior de que as permissões críticas foram efetivamente concedidas.

A verificação no fim do passo 4 não é cerimônia. Uma permissão privilegiada que silenciosamente não foi concedida produz um aparelho que parece funcionar e falha semanas depois, na primeira atualização remota.

### Recuperação de falha catastrófica

Gravar partições de baixo nível em hardware barato eventualmente inutiliza um aparelho. Em vez de tratar isso como acidente, o modo de falha foi documentado como parte do sistema: sintomas observáveis, causa mais provável (corrupção da partição de ambiente do carregador de inicialização), o que não fazer em campo, tentativa de recuperação por cartão SD a partir de um clone de aparelho saudável, e o limite honesto do procedimento, o ponto a partir do qual só recuperação por hardware resolve.

Documentar o limite importa tanto quanto documentar o procedimento. Sem isso, alguém gasta um dia tentando recuperar por software um aparelho que já não tem recuperação por software.

## Stack

| Camada | Tecnologias |
|---|---|
| Aplicativo | Java, Android SDK (mínimo Android 10, alvo Android 14), AndroidX Media3 / ExoPlayer, OkHttp, Gradle |
| Reprodução e agendamento | ExoPlayer com múltiplas instâncias para regiões de tela, AlarmManager, serviços em primeiro plano |
| Ferramental de firmware | Python 3, NumPy para manipulação binária de imagens, ADB, ferramentas de empacotamento do fabricante |
| Formatos e internos de plataforma | ext4, partições dinâmicas, aplicativos privilegiados do AOSP, permissões padrão do sistema, container de imagem do fabricante |
| Operação e automação | PowerShell, ADB, scripts de dump, gravação, provisionamento e watchdog |
| Integração com servidor | HTTP com JSON (programação, manifesto de atualização, relatório), canal UDP para comando e telemetria |

## Resultado

Sem números de frota ou financeiros aqui, porque não seriam meus para publicar. Em termos qualitativos, o que mudou:

* **O software do ponto passou a ser nosso.** Mudança de comportamento virou alteração de código versionada, compilada e testada, em vez de patch em bytecode de terceiro.
* **Aparelho novo virou processo repetível.** Gravar a imagem e provisionar substituiu a configuração manual unidade a unidade, e duas unidades preparadas pelo mesmo processo passaram a ser efetivamente iguais.
* **Correção passou a ser remota.** A atualização do aplicativo é distribuída pelo servidor com validação de integridade, sem visita ao ponto.
* **As falhas mais comuns de campo deixaram de exigir alguém no local.** Congelamento de reprodução, relógio incorreto após queda de energia e player fora do ar depois de reiniciar são hoje detectados e tratados pelo próprio aparelho.
* **Problema em campo passou a ser observável.** Relatório de exibição, canal de comando e inspeção visual remota substituíram o diagnóstico por descrição verbal.
* **A transição entre itens ficou limpa.** A tela preta entre vídeos, que era o defeito visível para quem olhava a tela, foi eliminada na origem.

---

<a id="english-version"></a>

# DOOH player and firmware toolchain for Android set-top boxes

Digital signage system for screens in physical venues: a dedicated Android player, the custom device firmware that runs it, and the build, provisioning and remote operation tooling for the fleet.

> **Showcase repository.** The source code of this project is proprietary and remains private. This README documents the project (problem, architecture and technical decisions) for portfolio purposes. No production code is published here, and business details, endpoints, credentials and customer data were deliberately omitted or generalized.

## The problem

The operation ran on low-cost Android set-top boxes (ARM Allwinner H313 SoC, Android 10) executing a third-party player shipped only as an APK, with no source code. That created three chained problems:

1. **No control over the software.** Any adjustment (screen orientation, layout, network behavior) was only possible by editing the third-party APK's bytecode. Every change was brittle and did not survive the vendor's next release.
2. **Field failures that required an on-site visit.** Video freezes, wrong clock after a power outage, player not coming back up after a reboot. Each occurrence meant traveling to the physical venue.
3. **Preparing a new device was manual and irreproducible.** Each unit was configured by hand, with different results across devices and no reliable way to reproduce a unit that worked.

The goal was to bring the whole stack in-house: the player, the firmware hosting it, and the process that turns a factory device into a working media endpoint.

## The solution

Three layers, built together because none of them solves the problem alone.

**1. In-house Android player.** Dedicated app that downloads the schedule (JSON) and media files from the server, builds the playlist filtered by date, time and weekday, and plays it in a continuous loop. It supports screen region splitting, a configurable information bar (clock, date, weather, currency, text, logo), interleaved announcements, portrait or landscape orientation set by the server, and item rotation across playlist cycles. It keeps running offline from the last valid cached content.

**2. Custom firmware.** Device image rebuilt with the player embedded as a privileged system app, permissions pre-granted, video decoding fixed and the player set as the home application. A new device receives the image and boots operational.

**3. Operations tooling.** Dump, build, flash and provisioning scripts over ADB, an external watchdog, a remote command channel and playback reporting.

```
    Content server                              Device in the field
  +--------------------+                +---------------------------+
  |  schedule (JSON)   |   HTTP (pull)  |  Updater service          |
  |  media files       |<---------------|   . fetches schedule      |
  |  update manifest   |                |   . fetches missing media |
  |  (OTA)             |                |   . validates size + MD5  |
  +--------------------+                |   . checks app update     |
           ^                            +------------+--------------+
           |                                         | broadcast
           | playback report                         v
           | heartbeat / commands            +---------------------+
           +---------------------------------|  Player activity    |
                                             |   . playlist        |
                                             |   . screen regions  |
                                             |   . info bar        |
                                             |   . watchdog        |
                                             +---------------------+

  Firmware cycle (outside the runtime flow):

  "golden" device --dump--> partitions --patch--> image --flash--> new device
                                        (binary)          (ADB)
```

## Architecture decisions and challenges

### Rewriting the player instead of continuing to patch a third-party APK

The first phase of the project was reverse engineering: taking the vendor APK apart, locating its configuration structures and scheduling logic, and applying fixes directly to the bytecode. That worked as diagnosis and as proof that the desired behavior was achievable on that hardware, but it was no basis for maintenance: each patch depended on exact positions inside the APK, and there was no way to test or version the changes.

The decision was to treat that phase as an executable specification. The observed behavior of the third-party player (schedule JSON format, scheduling rules, screen region semantics) became documented requirements, and the player was rewritten from scratch against the same server contract. That preserved compatibility with the existing backend, which could not be changed in the same cycle, while returning full control over the client.

One relevant side effect: during the rewrite it became possible to fix inherited defects present in the original player, now with the benefit of knowing the cause rather than only the symptom.

### The vendor video decoder was the bottleneck, and the fix was to turn it off

The symptom was a visible black screen between playlist items. Investigation through system logs showed that the SoC vendor's video decoding library did not implement the dynamic buffer mode introduced in Android 10. On every video change the decoder was destroyed and recreated, fell back to a copy mode, and reallocated a large set of graphics buffers. The cost recorded in testing was around 950 ms of black screen per transition.

The counterintuitive fix was to disable the hardware decoder and force the software path. This was done in the firmware, not in the app: the vendor codec entry was invalidated in the system media configuration files, which makes Android fall back to the software decoder automatically. Transitions dropped to the order of 50 ms.

The trade-off was measured before being accepted: the software decoder uses 25% to 35% of one core for the video profile used on the screens, on a quad-core SoC, and comfortably supports the resolution in use. Trading idle decode capacity for clean transitions was the right deal for a screen looping content all day.

An implementation detail that required care: the patches are applied to files inside an ext4 filesystem embedded in a firmware image, without mounting the image. To avoid invalidating the structure, replacements preserve the exact length of the original strings and the affected checksums are recomputed. Changing the size would have shifted content and corrupted the partition.

### Out-of-spec videos needed a time ceiling, not rejection

With the software decoder, material delivered out of specification (high frame rate) was not decoded in real time and stretched: an item contracted for 15 seconds took up to 24 seconds of screen time. Rejecting those files was not an option, because the operation does not control what the advertiser submits.

The answer was to treat duration as a contract rather than as a consequence of playback. Each item gets a time ceiling with margin over its expected duration, and the playlist is forced forward when the ceiling is reached. The cycle becomes predictable regardless of the quality of the incoming file.

### A reliable clock on a device without a reliable clock

All scheduling logic (what plays, on which date, in which time window, on which weekday) and the scheduled daily reboot depend on the system clock. The hardware has no dependable battery-backed real time clock: after a power outage at the venue, a device could come back with a zeroed date. The result would be worse than a visible error, it would be wrong content on air with nobody noticing.

The strategy has two layers, and the order matters:

1. **Local monotonic anchor, applied before depending on the network.** The last known-good time is persisted to disk. At boot, if the system clock is behind the anchor, it is pushed forward to it. If it is ahead, the anchor advances. The clock never moves backwards, even with no connectivity at boot time.
2. **Server synchronization on every update cycle.** Authoritative time comes from the server and is applied, with implausible responses rejected, and the anchor is updated afterwards.

Layer 1 exists because layer 2 may be unavailable at exactly the worst moment: a venue coming back from a power outage that has not reconnected yet.

### Privileged permissions without root, through the firmware

The player needs capabilities a regular app does not have: installing an APK silently (self-update), rebooting the device (scheduled restart) and setting the system clock (time sync). Depending on root in the field is brittle and varies across devices.

The decision was to embed the app in the firmware as a privileged application, signed consistently with the platform, and declare the corresponding permissions in the system's privileged permissions file. Alongside that, runtime permissions (storage) are pre-granted in the firmware's default permissions configuration, which removes the permission dialog on first boot. A media endpoint has nobody standing in front of the screen to tap "allow".

### Remote app updates, and the signing trap

The player checks an update manifest on the server, downloads the APK, validates integrity and installs it. Installation goes through the system package installer, which is viable because the app is privileged.

Two constraints shaped this part:

* **Validating the downloaded APK depends on the v1 signature scheme.** The API used to inspect a standalone APK, on this Android version and this board, only sees the legacy signature. Signed with modern schemes only, the package is rejected by the validation itself and the update never happens. The build signs with v1, v2 and v3 simultaneously.
* **The signing key is immutable in practice.** Rotating the key would break updates for every device already deployed in the field, which would start rejecting the new package. This is recorded as an explicit constraint in the build configuration, not as tacit knowledge of whoever wrote the code.

The manifest controls adoption through a release token, recording both application and failure, so a bad package does not enter a reinstall loop.

### Self-recovery, because the real cost is the technician visit

Every failure that requires traveling to the venue is expensive. The system was built on the assumption that nobody will be there.

* **In-app playback watchdog.** Periodically checks whether playback advanced. If the state stays stalled past a threshold, it triggers recovery, with a minimum interval between attempts to avoid looping.
* **External watchdog.** Independent script that follows the playback report written by the device and detects lack of progress even when the app process is formally alive.
* **Scheduled daily reboot**, set through the system alarm manager and rescheduled after boot from the persisted time, so a device restarted off-hours does not lose its schedule.
* **Offline mode with validated cache.** Every local file is checked by size and hash before use. Corrupted files are discarded and demoted, and the player keeps going with what it has instead of showing a black screen.
* **Automatic reopening** if the player loses focus to another system process, and guaranteed startup at boot through a boot receiver.

### Remote diagnostics on a small network budget

Venues sit on connections of varying quality, so observability could not cost meaningful bandwidth.

* **Lightweight UDP channel** with heartbeat and commands, resolving the server from the existing configuration and reconnecting automatically. Commands go through normalization and target verification, so a device only executes what was addressed to it.
* **Playback report** sent to the server on the update cycle, with local file rotation so it does not grow without bound on device storage.
* **On-demand screen capture**, sent as frames for remote visual inspection, with a built-in maximum session duration so a forgotten session ends by itself.
* **On-site diagnostic screen** triggered by function keys on the remote control, showing playlist state, loaded announcements and storage usage. This is what lets a non-technical person at the venue describe the problem accurately over the phone.

### Firmware as a reproducible artifact

Preparing new devices by hand does not scale and is not auditable. The process was turned into a pipeline:

1. **Dump** of all partitions from a validated reference device, with a manifest and hashes.
2. **Rebuild** into an image container accepted by the vendor's flashing tool. That tool does not accept a raw storage dump, so the image is assembled preserving the container metadata and replacing only the partition payloads.
3. **Patches** applied over the image: player embedded as a privileged app, permissions, codec configuration, home application.
4. **Flashing and provisioning** over ADB, with a follow-up check that critical permissions were effectively granted.

The verification at the end of step 4 is not ceremony. A privileged permission that silently failed to be granted produces a device that looks fine and fails weeks later, on its first remote update.

### Catastrophic failure recovery

Writing low-level partitions on cheap hardware eventually bricks a device. Instead of treating that as an accident, the failure mode was documented as part of the system: observable symptoms, most likely cause (corruption of the bootloader environment partition), what not to do in the field, a recovery attempt via SD card cloned from a healthy device, and the honest limit of the procedure, the point beyond which only hardware-level recovery works.

Documenting the limit matters as much as documenting the procedure. Without it, someone spends a day trying to software-recover a device that no longer has a software recovery path.

## Stack

| Layer | Technologies |
|---|---|
| Application | Java, Android SDK (min Android 10, target Android 14), AndroidX Media3 / ExoPlayer, OkHttp, Gradle |
| Playback and scheduling | ExoPlayer with multiple instances for screen regions, AlarmManager, foreground services |
| Firmware tooling | Python 3, NumPy for binary image manipulation, ADB, vendor packaging tools |
| Platform formats and internals | ext4, dynamic partitions, AOSP privileged apps, system default permissions, vendor image container |
| Operations and automation | PowerShell, ADB, dump, flash, provisioning and watchdog scripts |
| Server integration | HTTP with JSON (schedule, update manifest, report), UDP channel for command and telemetry |

## Outcome

No fleet or financial numbers here, because they would not be mine to publish. In qualitative terms, what changed:

* **The endpoint software became ours.** A behavior change became a versioned, compiled and tested code change, instead of a patch on third-party bytecode.
* **New devices became a repeatable process.** Flashing the image and provisioning replaced unit-by-unit manual configuration, and two units prepared by the same process became effectively identical.
* **Fixes became remote.** App updates are distributed by the server with integrity validation, without visiting the venue.
* **The most common field failures no longer require someone on site.** Playback freezes, an incorrect clock after a power outage and a player that is down after a reboot are now detected and handled by the device itself.
* **Field problems became observable.** Playback reporting, a command channel and remote visual inspection replaced diagnosis by verbal description.
* **Item transitions became clean.** The black screen between videos, the visible defect for anyone looking at the screen, was eliminated at the source.

---

**Maitê Doin**

[github.com/maitedoin](https://github.com/maitedoin) · [linkedin.com/in/maitedoin](https://linkedin.com/in/maitedoin)
