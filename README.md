# GTA 1 para macOS e Windows · GTA 1 for macOS and Windows

[Português](#português) · [English](#english)

![Menu em 16:9 · Menu in 16:9](docs/screenshots/menu-16x9.jpg)

> Sem vínculo com a Rockstar Games ou a Take-Two Interactive; "Grand Theft Auto" é marca delas. ·
> Not affiliated with or endorsed by Rockstar Games or Take-Two Interactive; "Grand Theft Auto" is their trademark.

---

## Português

Uma versão moderna do **Grand Theft Auto** original de 1997, o de visão de cima, para Macs e PCs de hoje: o jogo de 1997 reescrito função por função a partir do executável original, com movimento suave a 60 fps, telas largas, gráficos mais nítidos, mapa da cidade, jogos salvos e outras comodidades.

| | |
|---|---|
| ![Jogo em 16:9](docs/screenshots/gameplay-16x9.jpg) | ![Mapa da fase na tecla M](docs/screenshots/stage-map.jpg) |
| O jogo em tela larga 16:9 | O mapa da fase na tecla **M** |

### O que é, e o que não é

**Não é possível distribuir o jogo completo:** os dados do jogo (gráficos, mapas, sons, textos, músicas e vídeos) são propriedade da Rockstar Games. Por isso este projeto **não traz nenhum arquivo do jogo de 1997**.

Esta versão funciona como um **mod moderno**: um programa novo que roda **sobre os dados de uma cópia original**, tirados do jogo instalado, do **disco original** ou da **imagem do disco** (`.cue` / `.iso`). Os dados são copiados uma vez e o original nunca é alterado. A ideia é a mesma dos mods e dos source ports de jogos antigos: quem tem uma cópia original usa os próprios arquivos, de forma privada, com as modificações. O entendimento deste projeto é que isso não infringe os direitos de ninguém, já que nada do jogo é distribuído aqui; não é uma orientação jurídica.

### Um source port do executável, função por função

Este não é um "remake" nem um jogo parecido: é o **código do próprio `gtawin.exe` de 1997, lido e reescrito função por função** em C++ moderno. Cada função do jogo foi desmontada, decompilada, lida e portada com as mesmas regras, os mesmos números e a mesma ordem de execução do original, e o comportamento foi comparado com o original rodando num emulador. O código do port cita os endereços das funções do original de onde cada parte veio.

O motor por baixo começou no projeto [Carnage3D](https://github.com/codenamecpp/carnage3d) e foi trocado aos poucos pelo do original. O que é novo de propósito (o desenho em OpenGL, as telas largas, o som, a rede entre Mac e Windows) está documentado, assim como cada mudança de regra. Os 53 bugs do jogo original que foram corrigidos também têm registro.

Tecnicamente não é um *decomp* no sentido estrito (um código que recompila o executável original byte a byte): é uma **reimplementação por engenharia reversa** completa, um *source port* do executável.

**Os números da engenharia reversa**

| | Funções | Bytes de código |
|---|---:|---:|
| Executável original `gtawin.exe` (909.824 bytes; seção de código de 748.032 bytes) | 2.030 identificadas | 689.336 |
| **Código do jogo** | **1.426 (todas lidas e verificadas, 100%)** | **592.151** |
| … portado linha a linha | 1.033 | 432.073 |
| … mudado de propósito, documentado | 97 | 106.779 |
| … trocado pela estrutura do port (carregar dados, memória, quadros) | 249 | 45.823 |
| … da plataforma, ou sem uso no port | 47 | 7.476 |
| Bibliotecas e sistema (DirectX, Windows, runtime C, Miles Sound System), classificadas e substituídas | 604 | 97.185 |

Mais: 6.092 citações de endereços do original espalhadas pelo código do port (1.818 endereços diferentes), 165 descobertas registradas, 441 documentos de notas (cerca de 3 MB), e um roteiro de 40 itens com 241 tarefas, todos fechados.

### Recursos modernos

**Tela e imagem**
- **Qualquer resolução**, inclusive Retina e 4K, em janela ou tela cheia (F11 alterna).
- **Formato da tela 4:3, 16:9 ou 16:10:** a imagem mantém a altura do original e mostra mais da cidade dos lados; o menu ganhou um fundo em alta resolução alargado para tela larga.
- Uma **visão um pouco mais ampla** da cidade (cerca de 19% a mais), sem mudar nenhuma regra: o que acontece fora da tela é o mesmo do original.
- **HUD nítido** em qualquer tamanho de tela, com opção de tamanho.
- **Antialiasing**, suavização nítida dos blocos, carros e pessoas, ajuste de contraste e saturação; algumas placas e estruturas redesenhadas em alta resolução.

**Movimento**
- **60 fps de verdade** (ou a taxa da sua tela), com o jogo na velocidade exata do original: carros, pessoas e câmera são desenhados entre os passos do jogo, guiados pelo refresh da tela, sem trancos.
- **Câmera flutuante** suave, que anda junto com o carro e abre espaço à frente dele quanto mais rápido você vai; pager e créditos rolam suavemente.
- Nada carrega no meio do jogo: sons e texturas carregam com a fase, e o rádio decodifica em segundo plano.

**Som e música**
- **Músicas da pasta `music`:** o rádio toca as faixas do CD (convertidas na instalação) ou **seus próprios arquivos `.mp3`** (e `.m4a`, `.wav`), em ordem de nome, com a mesma lógica de rádio do original.
- Opções de rádio a pé e de desligar a música; ajuste do volume dos motores.

**Jogabilidade**
- **Mapa da fase na tecla M:** a cidade inteira com os nomes dos bairros, você, o objetivo, telefones e trabalhos, frenesis de mortes, oficinas de pintura e de bombas, guindastes, plataformas de trem e todos os itens, com zoom (Enter), bairros (B) e estatísticas (S); o jogo para enquanto o mapa está aberto.
- **Jogo salvo:** o progresso é salvo a cada missão cumprida e você continua de onde parou ao voltar à fase; **F12** salva na hora (pontos, vidas, armas e colete).
- Teclas configuráveis e suporte a controle (gamepad).
- Opções extras, todas desligadas por padrão (desligado = como o original): todas as armas e itens, tanque atira a qualquer hora, pintar qualquer carro.
- **53 bugs do original corrigidos**; as manias do original que eram de propósito ficaram.

**Idiomas, à escolha na instalação**
- **Português do Brasil:** tradução completa feita para este port, num português informal no tom do original, com os **nomes reais das localidades e dos carros**: Brooklyn Navy Yard, Rikers Island, Central Park, Miramar, Market Street…; Aston Martin DB7, Mercedes-Benz SL…
- **Inglês (e francês, alemão, italiano):** os **textos originais do jogo**, exatamente como em 1997, com os nomes fictícios da época.

### Download

Versão atual: **1.0.6**, na página de [Releases](https://github.com/bhsardinha/GTA1MacWin/releases/latest)

| Sistema | Arquivo |
|---|---|
| macOS 10.9 ou mais novo, Intel e Apple Silicon | [`GTA1-1.0.6-macOS.pkg`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-macOS.pkg) |
| Windows 7 SP1 a 11, x64 e ARM64 | [`GTA1-1.0.6-Windows-Setup.exe`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-Setup.exe) (instalador) |
| Windows sem instalar | [`GTA1-1.0.6-Windows-x64.zip`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-x64.zip) ou [`GTA1-1.0.6-Windows-ARM64.zip`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-ARM64.zip) (descompacte onde quiser e abra o `gta.exe`) |

**Novidades na 1.0.6**

- **Jogo em rede refeito:** um relógio único para todas as máquinas, com o host como referência. Cada computador desenha na sua própria taxa de quadros (180 fps num, 60 no outro) sem que um espere o outro; um jogador com lag só atrasa a si mesmo e se reposiciona quando volta. Testado por bastante tempo com três máquinas, Mac e Windows.
- **Sala de jogo (lobby):** Criar jogo, Procurar jogos e Entrar por endereço; os jogos da rede aparecem na hora, e a sala mostra o sistema, a latência e a versão de cada jogador e as regras do host.
- **Queda de conexão sem travar:** depois de 1 segundo aparece "Esperando…" ou "sem sinal"; aos 8 segundos o jogador sai e os outros continuam jogando.
- **Mundos sempre iguais:** várias correções de sincronia entre Mac e Windows, inclusive numa segunda partida sem fechar o jogo.
- **Sons no jogo em rede:** cada máquina ouve o mundo a partir do seu próprio jogador (motor e pneus dos convidados voltam a tocar).
- **Gráfico de rede** com a latência real de cada jogador; **G** reduz o gráfico de quadros a só o fps.
- O Enter do teclado numérico funciona como Enter; sem ponteiro do mouse sobre o jogo em tela cheia; a versão aparece no canto do menu principal.

Esta versão substitui a 1.0.5 e traz também as novidades dela:

- **Taxa de quadros** no lugar do VSync: a do monitor (padrão) ou metade, um terço, um quarto dela, sempre sem cortar a imagem; o movimento da câmera volta a ser suave em Macs antigos e em monitores de 144/180 Hz.
- **Menu de opções reorganizado:** Configurações de vídeo (com perfis Baixo, Médio e Alto), Configurações de áudio, Idioma (muda na hora), Velocidade do texto, Tamanho do HUD e Extras; ao sair com mudanças, o jogo pergunta se salva. Multiplayer ganhou seu próprio submenu.
- **Sombras sutis** sob carros e pedestres (Vídeo > Sombras), mais suaves e fracas com a altura.
- **A imagem na ordem do original:** carros e pedestres não flutuam mais ao lado de rampas; cones e barreiras em rampas aparecem antes de serem atingidos.
- **Introdução em HD**, que ocupa a janela inteira (o filme original continua disponível).
- **Polícia:** viaturas sem estrela de procurado não andam mais de ré sozinhas.
- **Câmera e respawn:** ao morrer afogado ou ser preso, a câmera fica no lugar certo e o hospital/delegacia é o mais próximo de onde aconteceu.
- O jogador não aparece mais por cima do carro na primeira vez que entra nele; o corpo fica por cima da poça de sangue.
- **macOS 10.9:** o instalador chega à tela "Dados do jogo", e o seletor do próprio app mostra o progresso da cópia do CD.

### O que você precisa

- **Os dados do jogo original**, de uma destas fontes:
  - o CD do jogo de 1997, ou a imagem dele (`.cue` / `.iso`), ou
  - a pasta de uma cópia instalada do jogo de PC de 1997.
- Uma placa de vídeo com OpenGL 3.1 ou mais novo (Windows), ou qualquer Mac com macOS 10.9 ou mais novo.

As músicas vêm das faixas de áudio do CD (convertidas na cópia). Sem elas o rádio fica mudo, ou você pode pôr seus próprios `.mp3` na pasta `music`.

### Instalação

**Mac**
1. Abra o `GTA1-1.0.6-macOS.pkg`. O pacote não é assinado: se o macOS recusar, clique com o botão direito e escolha **Abrir**, ou permita em **Ajustes do Sistema > Privacidade e Segurança**.
2. Na tela **Dados do jogo**, escolha o **idioma** (Português do Brasil, ou English para o texto original) e o CD, a imagem ou a pasta de uma cópia instalada.
3. O jogo vai para **Aplicativos**. Dados, músicas, ajustes e jogos salvos ficam em `~/Library/Application Support/Grand Theft Auto`.

**Windows**
1. Rode o `GTA1-1.0.6-Windows-Setup.exe`. O SmartScreen pode avisar de editor desconhecido: escolha **Mais informações > Executar assim mesmo**.
2. Na primeira abertura, escolha o **idioma** (Português do Brasil, ou English para o texto original) e o CD, a imagem ou a pasta de uma cópia instalada; uma janela mostra o progresso da cópia.
3. Tudo (dados do jogo, músicas, ajustes, jogos salvos) fica na própria pasta do jogo, como no original.

Instalar uma versão nova por cima da antiga mantém os dados e os jogos salvos.

### Ajustes

A maioria das opções está nos menus do jogo. Alguns ajustes ficam em `config/sys_config.json` (feche o jogo antes de editar):

| Ajuste | Padrão | Significado |
|---|---|---|
| `g_gamelang` | o escolhido | Idioma: `pt` tradução deste port, `en`/`fr`/`de`/`it` textos originais |
| `r_fullscreen` | `false` | Tela cheia (F11 também alterna) |
| `r_aspect` | `0` | Formato: `0` 4:3, `1` 16:9, `2` 16:10 (também nas opções do jogo) |
| `r_multisample` | `4` | Amostras de antialiasing por pixel (`0` desliga) |
| `r_texFiltering` | `true` | Suaviza os blocos e sprites entre os pixels |
| `r_texSharpness` | `0.8` | `0` suavização macia, `1` pixels sólidos com bordas suaves |
| `r_contrast` | `1.1` | Contraste (`1` as cores originais) |
| `r_saturation` | `1.15` | Saturação (`1` as cores originais) |
| `r_frameRate` | `1` | Taxa de quadros: `1` a do monitor, `2`..`4` metade, um terço, um quarto (também em Vídeo) |
| `r_shadows` | `true` | Sombras sob carros e pedestres |
| `r_frameGraph` | `false` | Mostra um gráfico de quadros (fps, quadros perdidos, tempo da GPU; no jogo em rede, a latência); no jogo, **G** reduz o gráfico a só o fps |

Em placas de vídeo mais antigas, escolha o perfil **Baixo** em Configurações de vídeo, ou baixe `r_multisample` para `2` ou `0` e desligue `r_texFiltering`: o jogo fica mais leve.

### Jogo em rede

O jogo em rede funciona **entre Mac e Windows**, com até quatro jogadores, desde que todos usem **a mesma versão** (hoje, a 1.0.6): versões diferentes recusam a conexão. O host é a referência: cada máquina desenha na sua própria taxa de quadros, e quem tem lag só atrasa a si mesmo. Numa rede com fio fica bem mais estável que no Wi-Fi. Ainda pode ter bugs.

### Limitações conhecidas

- O jogo em rede ainda tem bugs (veja acima).
- Os instaladores não são assinados, por isso os sistemas avisam antes da primeira execução.

### Créditos

- O motor começou no [Carnage3D](https://github.com/codenamecpp/carnage3d) (licença MIT, Copyright (c) 2019 jericho).
- Usa [GLFW](https://www.glfw.org), [GLEW](https://glew.sourceforge.net) (Windows) e [OpenAL Soft](https://github.com/kcat/openal-soft) (Windows, LGPL).
- Aviso e termos de uso: [`LICENSE.md`](LICENSE.md): nenhum direito reivindicado, todos são da Rockstar; **somente uso não comercial**, para quem possui o jogo original ou uma cópia oficial adquirida legalmente.
- Textos das licenças: [`licences/`](licences).

O jogo original, os dados e as músicas pertencem aos seus donos; este projeto não distribui nenhum deles.

---

## English

A modern version of the original 1997 top-down **Grand Theft Auto** for today's Macs and PCs: the 1997 game rewritten function by function from the original executable, with smooth 60 fps motion, widescreen, sharper graphics, a city map, saved games and other comforts.

| | |
|---|---|
| ![Gameplay in 16:9](docs/screenshots/gameplay-16x9.jpg) | ![Stage map on the M key](docs/screenshots/stage-map.jpg) |
| The game in 16:9 widescreen | The stage map on the **M** key |

### What it is, and what it isn't

**The complete game can't be distributed:** the game's data (graphics, maps, sounds, texts, music and videos) is the property of Rockstar Games. That's why this project **ships no file of the 1997 game**.

This version works as a **modern mod**: a new program that runs **on the data of an original copy**, taken from the installed game, from the **original disc** or from the **disc image** (`.cue` / `.iso`). The data is copied once and the original is never changed. The idea is the same as with mods and source ports of old games: owners of an original copy use their own files, privately, with the modifications. This project's understanding is that this infringes no one's rights, since nothing of the game is distributed here; it is not legal advice.

### A source port of the executable, function by function

This isn't a remake or a look-alike: it is **the 1997 `gtawin.exe`'s own code, read and rewritten function by function** in modern C++. Every function of the game was disassembled, decompiled, read and ported with the same rules, the same numbers and the same order of execution as the original, and its behaviour was compared with the original running in an emulator. The port's code cites the address of the original function each part comes from.

The engine underneath started as the [Carnage3D](https://github.com/codenamecpp/carnage3d) project and was replaced bit by bit with the original's. What is new on purpose (the OpenGL drawing, widescreen, the sound, networking between Mac and Windows) is documented, as is every rule change. The 53 bugs of the original game that were fixed are on record too.

Technically it isn't a *decomp* in the strict sense (code that recompiles to the original executable byte for byte): it is a complete **reverse-engineered reimplementation**, a *source port* of the executable.

**The reverse-engineering numbers**

| | Functions | Bytes of code |
|---|---:|---:|
| Original executable `gtawin.exe` (909,824 bytes; 748,032-byte code section) | 2,030 identified | 689,336 |
| **Game code** | **1,426 (all read and checked, 100%)** | **592,151** |
| … ported line by line | 1,033 | 432,073 |
| … changed on purpose, documented | 97 | 106,779 |
| … replaced by the port's own structure (data loading, memory, frames) | 249 | 45,823 |
| … platform, or of no use in the port | 47 | 7,476 |
| Libraries and system (DirectX, Windows, C runtime, Miles Sound System), classified and replaced | 604 | 97,185 |

Plus: 6,092 citations of original addresses across the port's code (1,818 different addresses), 165 recorded discoveries, 441 note documents (about 3 MB), and a 40-item roadmap with 241 tasks, all closed.

### Modern features

**Screen and picture**
- **Any resolution**, Retina and 4K included, windowed or full screen (F11 switches).
- **4:3, 16:9 or 16:10:** the picture keeps the original's height and shows more of the city at the sides; the menu has a high-resolution background widened for widescreen.
- A **slightly wider view** of the city (about 19% more), with no rule changed: what happens off screen is the same as in the original.
- A **sharp HUD** at any screen size, with a size option.
- **Antialiasing**, sharp smoothing of the tiles, cars and people, contrast and saturation settings; some signs and structures redrawn in high resolution.

**Motion**
- **True 60 fps** (or your screen's rate) with the game at exactly the original's speed: cars, people and the camera are drawn between the game's steps, paced by the screen's refresh, without jerks.
- A smooth **floating camera** that moves with the car and opens up room ahead of it the faster you go; the pager and the credits scroll smoothly.
- Nothing loads in the middle of play: sounds and textures load with the level, and the radio decodes in the background.

**Sound and music**
- **Music from the `music` folder:** the radio plays the CD's tracks (converted when installing) or **your own `.mp3` files** (and `.m4a`, `.wav`), in name order, with the original's radio logic.
- Options for the radio on foot and for turning the music off; an engine volume setting.

**Gameplay**
- **Stage map on the M key:** the whole city with its districts' names, you, the objective, phones and jobs, kill frenzies, spray and bomb shops, cranes, train platforms and every item, with zoom (Enter), districts (B) and statistics (S); the game stands still while it's open.
- **Saved games:** progress is saved after each mission you complete and you continue where you left off when you return to the level; **F12** saves on the spot (score, lives, weapons and armour).
- Rebindable keys and gamepad support.
- Extra options, all off by default (off = as the original): all weapons and items, the tank fires any time, spray any car.
- **53 bugs of the original fixed**; the original's quirks that were intended are kept.

**Languages, chosen when you install**
- **English (and French, German, Italian):** the **original game's texts**, exactly as in 1997, with their fictional names.
- **Brazilian Portuguese:** a complete translation made for this port, in informal Portuguese matching the original's tone, with the **real names of the places and cars**: Brooklyn Navy Yard, Rikers Island, Central Park, Miramar, Market Street…; Aston Martin DB7, Mercedes-Benz SL…

### Download

Latest version: **1.0.6**, on the [Releases](https://github.com/bhsardinha/GTA1MacWin/releases/latest) page

| System | File |
|---|---|
| macOS 10.9 or later, Intel and Apple Silicon | [`GTA1-1.0.6-macOS.pkg`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-macOS.pkg) |
| Windows 7 SP1 to 11, x64 and ARM64 | [`GTA1-1.0.6-Windows-Setup.exe`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-Setup.exe) (installer) |
| Windows without installing | [`GTA1-1.0.6-Windows-x64.zip`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-x64.zip) or [`GTA1-1.0.6-Windows-ARM64.zip`](https://github.com/bhsardinha/GTA1MacWin/releases/latest/download/GTA1-1.0.6-Windows-ARM64.zip) (unpack anywhere and run `gta.exe`) |

**What's new in 1.0.6**

- **The network game rebuilt:** one clock for every machine, with the host as the reference. Each computer draws at its own frame rate (180 fps on one, 60 on another) without waiting for the others; a lagging player only lags themselves and jumps back in place when they recover. Played for a long time with three machines, Mac and Windows.
- **A lobby:** Create game, Find games and Join by address; the games on the network show up live, and the room lists each player's system, latency and version and the host's rules.
- **A dropped connection no longer freezes the game:** after 1 second a "Waiting for…" or "no signal" message shows; at 8 seconds the player is dropped and the others play on.
- **Worlds that stay the same:** several sync fixes between Mac and Windows, including a second game without quitting.
- **Sound in a network game:** each machine hears the world from its own player (the guests' engines and tyres play again).
- **A network graph** with each player's real latency; **G** shrinks the frame graph to the fps alone.
- The keypad's Enter works as Enter; no mouse pointer over the game in fullscreen; the version shows in the main menu's corner.

This version replaces 1.0.5 and also brings its changes:

- **Frame rate** in place of VSync: the screen's own (default) or a half, third or quarter of it, never tearing; the camera's glide is smooth again on old Macs and on 144/180 Hz monitors.
- **A reorganised options menu:** Video settings (with Low, Medium and High presets), Audio settings, Language (switches at once), Text speed, HUD size and Extras; leaving with changes asks whether to save. Multiplayer has its own submenu.
- **Subtle shadows** under cars and pedestrians (Video > Shadows), softer and fainter with height.
- **The picture in the original's order:** cars and pedestrians no longer float beside ramps; cones and barriers on ramps show before they are hit.
- **An HD intro** that fills the window (the original movie is still there).
- **Police:** patrol cars with no wanted level no longer creep backwards on their own.
- **Camera and respawn:** drowning or getting busted keeps the camera in the right place, and the hospital or station is the one nearest to where it happened.
- The player is no longer drawn over the car the first time they get in; a body lies on top of its blood pool.
- **macOS 10.9:** the installer reaches the "Game data" screen, and the app's own picker shows the CD copy's progress.

### What you need

- **The original game data**, from either:
  - the 1997 game CD, or its `.cue` / `.iso` image, or
  - the folder of an installed copy of the 1997 PC game.
- A graphics card with OpenGL 3.1 or later (Windows), or any Mac that runs macOS 10.9 or later.

The music comes from the CD's audio tracks (converted during the copy). Without them the radio is silent, or you can put your own `.mp3` files in the `music` folder.

### Installing

**Mac**
1. Open `GTA1-1.0.6-macOS.pkg`. The package is not signed: if macOS refuses to open it, right-click it and choose **Open**, or allow it under **System Settings > Privacy & Security**.
2. On the **Game data** screen, choose the **language** (English for the original text, or Brazilian Portuguese) and the CD, its image or an installed copy's folder.
3. The game goes to **Applications**. Your data, music, settings and saves live in `~/Library/Application Support/Grand Theft Auto`.

**Windows**
1. Run `GTA1-1.0.6-Windows-Setup.exe`. Windows SmartScreen may warn about an unknown publisher: choose **More info > Run anyway**.
2. On the first launch, choose the **language** (English for the original text, or Brazilian Portuguese) and the CD, its image or an installed copy's folder; a progress window shows the copy.
3. Everything (game data, music, settings, saves) stays in the game's own folder, as with the original.

Installing a newer version over an older one keeps your data and saves.

### Settings

Most options are in the game's own menus. A few are in `config/sys_config.json` (close the game before editing):

| Setting | Default | Meaning |
|---|---|---|
| `g_gamelang` | your choice | Language: `en`/`fr`/`de`/`it` the original texts, `pt` this port's translation |
| `r_fullscreen` | `false` | Full screen (F11 also switches) |
| `r_aspect` | `0` | Shape: `0` 4:3, `1` 16:9, `2` 16:10 (also in the game's options) |
| `r_multisample` | `4` | Antialiasing samples per pixel (`0` off) |
| `r_texFiltering` | `true` | Smooth the tiles and sprites between their pixels |
| `r_texSharpness` | `0.8` | `0` soft blending, `1` solid pixels with smooth edges |
| `r_contrast` | `1.1` | Picture contrast (`1` the original's colours) |
| `r_saturation` | `1.15` | Picture saturation (`1` the original's colours) |
| `r_frameRate` | `1` | Frame rate: `1` the screen's, `2`..`4` a half, third, quarter of it (also in Video) |
| `r_shadows` | `true` | Shadows under cars and pedestrians |
| `r_frameGraph` | `false` | Show a frame-time graph (fps, dropped frames, GPU time); in a game, **G** shrinks the graph to the fps alone |

On older graphics chips, choose the **Low** preset in Video settings, or lower `r_multisample` to `2` or `0` and turn `r_texFiltering` off: the game gets lighter.

### Network game

The network game works **between Mac and Windows**, with up to four players, as long as everyone runs **the same version** (currently 1.0.6): different versions refuse to connect. The host is the reference: each machine draws at its own frame rate, and a lagging player only lags themselves. A wired network is much steadier than Wi-Fi. It may still have bugs.

### Known limits

- The network game still has bugs (see above).
- The installers are not signed, so the systems warn before the first run.

### Credits

- The engine started as [Carnage3D](https://github.com/codenamecpp/carnage3d) (MIT licence, Copyright (c) 2019 jericho).
- Uses [GLFW](https://www.glfw.org), [GLEW](https://glew.sourceforge.net) (Windows) and [OpenAL Soft](https://github.com/kcat/openal-soft) (Windows, LGPL).
- Notice and terms of use: [`LICENSE.md`](LICENSE.md): no rights claimed, all are Rockstar's; **non-commercial use only**, for people who own the original game or an official copy acquired legally.
- Licence texts: [`licences/`](licences).

The original game, its data and its music belong to their owners; this project ships none of them.
