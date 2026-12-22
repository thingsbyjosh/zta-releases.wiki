# Jogando em VR

A mesma carreira, vivida de dentro do headset: o app aparece como um painel flutuante na sua frente, você clica nele olhando ou apontando, e ele sai do caminho quando você vai dirigir.

## O botão que leva você para o VR não é o que se chama VR overlay panel

Esses dois vivem sendo confundidos, então é por aqui que a gente começa.

**Modo de lançamento** (o modo como o app abre o jogo) é o que leva você para o VR. Deixe em **VR** e o **Jogar** abre o Automobilista 2 em realidade virtual. Se ficar em **Tela plana**, o jogo abre no monitor, não importa o que mais você mexa.

**Painel overlay em VR** (o painel do app dentro do headset) decide uma coisa só: se o app é desenhado dentro do headset. Desligue e o jogo continua rodando em VR exatamente como antes — o app simplesmente fica no monitor e você levanta o headset para usar. Sua carreira, seus grids e seus resultados são idênticos dos dois jeitos. O botão se explica sozinho: *mostra um painel flutuante com o app dentro do headset quando você joga em VR, com um ponteiro para clicar nele. Funciona igual no SteamVR e no Oculus. Aparece nos menus e se recolhe enquanto você dirige. Vale a partir da próxima vez que você abrir o jogo.*

Os dois ficam na tela **Jogar**, embaixo do botão. A linha se chama **Modo de lançamento** e oferece **Tela plana** e **VR**; ao apertar **VR** abre embaixo um bloco com o runtime, o botão do painel, o tamanho dele, a distância e a tecla de confirmação. Em **Ajustes** → **Preferências do app** também existe uma linha **Modo de lançamento**, mas lá são quatro botões lado a lado — **Tela plana**, **SteamVR**, **Oculus VR**, **Escolher no Steam** — e nada sobre o painel. O painel e os ajustes dele só existem ao lado do **Jogar**.

## Escolhendo o runtime

Com **VR** selecionado, **Runtime de VR** oferece três, cada um com a sua linha:

| Opção | O que o app diz sobre ela |
|---|---|
| **SteamVR** | **Any headset — recommended** (qualquer headset, recomendado), marcado como **Experimental** |
| **Oculus VR** | **Meta/Oculus nativo (Link) — menos latência** (rota nativa da Meta/Oculus, com menos latência), marcado como **Experimental** |
| **Escolher no Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** (abre o seletor de inicialização da Steam) |

Se você joga por OpenComposite (com o VDXR do Virtual Desktop, PimaxXR, WMR ou o OpenXR da Meta), o mod detecta sozinho: escolha **SteamVR** ou **Oculus VR** como de costume, o jogo abre direto em OpenComposite e o painel está no seu headset.

Essa escolha diz à Steam como abrir o jogo. Ela não decide por completo o caminho pelo qual o jogo vai renderizar depois: num Quest, uma sessão por cabo e uma sessão sem fio podem acabar em caminhos diferentes a partir da mesma opção. Tudo bem. Existem duas versões do painel do headset, uma para cada caminho, e o app entrega o trabalho para a que a sua sessão estiver usando de verdade. De dentro do headset você não consegue diferenciar, e nem precisa.

**Escolher no Steam** é a exceção que vale conhecer. Ela passa a decisão para a janela de inicialização da própria Steam, que é o único caminho até o modo OpenXR do AMS2 — o que as ferramentas de compensação de motion rig precisam. Como o app não tem como saber no que você clicou naquela janela, ele não prepara nada dentro do headset nesse modo: sem painel, sem teclado na tela, sem tela de largada. Isso também significa que o **Jogar** pode parar em **O AMS2 não iniciou a tempo.** enquanto o seletor da Steam espera uma resposta que ninguém deu. Responda o seletor e o app se conecta assim mesmo.

## Estar conectado e ter painel são duas coisas diferentes

**Conectado** na tela **Jogar** quer dizer que o app e o jogo se encontraram. Não diz nada sobre o headset, então **Conectado** com o headset vazio não é contradição.

O painel começa quando você aperta **Jogar**, não quando abre o app. Isso é de propósito: abrir o app antes de colocar o headset não encontraria headset nenhum, falharia uma vez e deixaria você sem nada pelo resto da sessão. A ordem que funciona é a natural — aperte **Jogar** e coloque o headset enquanto o AMS2 carrega. Ele fica procurando por uns dois minutos.

Se mesmo assim o painel nunca aparecer, **Ajustes** → **Suporte** → **Ver registro** diz o motivo com todas as letras, em vez de deixar você adivinhando entre causas que, de dentro de um headset, são idênticas: o botão do painel estava desligado, não existe SteamVR neste PC, o runtime é um ao qual ele não consegue se acoplar, ou o painel de dentro do jogo assumiu o lugar.

## Tamanho, distância e a tecla que clica

Embaixo do botão do painel, **Tamanho do painel** (o tamanho) e **Distância** aparecem em metros, com um **−** e um **+**. Começam com 2,8 m de largura e 1,50 m de distância, e os botões apagam nos extremos: de 1,2 m a 5,0 m de largura, de 0,75 m a 4,00 m de distância. Com o headset no rosto dá para ver o painel mudando enquanto você aperta, porque esses dois valem na hora e não na próxima abertura. Eles movem a versão SteamVR do painel; no que o mod desenha dentro do jogo ainda não estão ligados.

**Tecla de confirmação VR** é a tecla que age como o clique, tanto mirando com o olhar quanto com um controle. Começa como **M**. Você também pode confirmar com um botão do volante, button box ou controle, que funciona ao lado da tecla. Aperte **Mudar**, o botão vira **Pressione uma tecla…**, e a próxima tecla que você apertar passa a ser ela. Escolha uma que o Automobilista 2 também usa — Enter, Espaço, Esc, Backspace — e um aviso aparece ao lado: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.** Nada é bloqueado, mas um toque passa a fazer duas coisas de uma vez, e as pessoas acabam nas Options do jogo sem saber por quê. Essa vale na próxima vez que você abrir o jogo.

## Quando o painel aparece e quando ele não aparece

Você não precisa cuidar dele. Ele aparece enquanto você está nos menus do jogo e se recolhe enquanto você dirige.

Com você na pista, ele nunca aparece, e nada o traz de volta: nem a tecla, nem o controle. É uma regra firme, não um esquecimento: uma tela pendurada na sua frente a 200 km/h não é recurso, é estorvo.

Existe um caso intermediário. Depois que um fim de semana de corrida nosso está aberto — você está no box, nos boxes, lendo os tempos da classificação —, aqueles são menus do jogo, mas o painel fica de fora de propósito, porque no monitor o app também fica minimizado esse tempo todo. Ali o **Insert** faz o painel sair e voltar a se esconder, e no painel do SteamVR o botão de menu do controle faz o mesmo. Pense nisso como o Alt+Tab do headset: funciona nos menus, nunca passa por cima da regra da pista, e devolve o comando ao automático assim que você muda de contexto.

Depois da corrida o painel volta sozinho com o seu resultado. Você não precisa chamá-lo.

Ele também vai embora de vez se você fechar o app, porque o que você está vendo é uma cópia ao vivo da janela do próprio app. Sem o app, não há o que copiar, então ele é recolhido em vez de ficar pendurado sobre a sua corrida como uma fotografia congelada.

Ser uma cópia daquela janela significa que a barra superior vem junto. Embaixo do seu nome o canto mostra **RATING** com um número de quatro dígitos, que é o seu Rating. Os pontos de reputação são um número à parte, mostrado como **REP** em **Resultados**.

## Apontar, clicar, digitar

Duas formas de mirar, e você não escolhe entre elas. Mexa um controle e o laser dele assume, com o SteamVR desenhando o feixe e o ponto para você. Deixe os controles parados um instante — que é o que acontece com as duas mãos no volante — e a mira passa para o olhar: um anel branco marca para onde você está olhando, e ele se preenche no instante em que a tecla de confirmação é registrada, então dá para saber se o clique saiu ou não.

De qualquer jeito, quem clica é a tecla de confirmação. Só o gatilho não basta no painel do SteamVR, porque ali o jogo segura o foco de entrada; a tecla funciona nos dois, e é por isso que só existe um gesto para aprender.

Telas longas rolam de três jeitos. O analógico de um controle rola a lista para a qual você aponta; a própria barra de rolagem pode ser agarrada — aponte, segure o clique e mova; e duas setas ficam encostadas na borda direita do app, aparecendo só quando há o que rolar e escurecendo em cada ponta. No modo de olhar você rola olhando para uma delas. Listas suspensas — os campos de data ao criar um piloto, por exemplo — abrem dentro da janela com linhas grandes, para dar para acertá-las com um laser.

Clique num campo de texto e um **Teclado na tela** abre na parte de baixo: letras, números, **⇧** para uma maiúscula, **⌫**, além de **espaço**, **limpar** e **pronto**. O campo que está recebendo o texto fica contornado em cor, porque com o app em segundo plano não existe cursor piscando para dizer onde as letras estão indo. Não há Ñ nem acentos, e isso é de propósito — quanto menos teclas, menos lugares para errar com os olhos. Use para o nome do seu piloto, o nome da equipe, o nome de um perfil ou a busca de pinturas.

## Largando para uma corrida com o headset no rosto

A ordem é sempre a mesma, e saber disso é o que evita você mexer no que não deve.

Primeiro o aviso âmbar **Mãos longe por alguns segundos**: *estamos prestes a percorrer os menus do Automobilista 2 e escrever a sua corrida no Custom Race. O jogo não distingue os nossos cliques dos seus enquanto isso acontece, então nos dê alguns segundos.* Em VR ele lista três coisas em vez de duas — *não toque no mouse, no teclado nem no volante até ver ALL SET na tela*, *também não dê Alt+Tab na mão* e a que só importa dentro do headset: *no headset, evite deixar o olhar parado num ponto só: o Automobilista 2 dispara o ponteiro para onde você olha se você ficar parado tempo suficiente, e isso conta como clique no que estiver embaixo.*

Essa tela não bloqueia nada. Ela conta o tempo no próprio botão — **Continue · 5** — e libera sozinha, você apertando ou não. **Não mostrar de novo** esconde o aviso para sempre, e **Ajustes** → **Preferências do app** → **Aviso antes da corrida** traz ele de volta.

Depois o painel fica opaco com **Setting up your race…** (preparando a sua corrida), um indicador girando, a linha *não mexa nas configurações que ajustamos para esta corrida* e a lista completa do que está sendo escrito: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** e **TRACK**. O que o mod não está forçando aparece como **Não forçado**; o que você decidiu em **Ajustes** aparece como **Your setup**. No monitor, a janela do próprio jogo fica coberta por essa mesma tela; dentro do headset essa cobertura não chega até você, então quem cobre é o painel.

Depois o veredito, em uma de três formas:

- **ALL SET** — *sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.*
- **CHECK THE SETUP** — *não conseguimos aplicar tudo. Confira isto antes de apertar Start:*, seguido dos grupos que não entraram. **Carro** ou **Circuito** nessa linha quer dizer que a corrida sendo montada não é a que o seu calendário diz, e aí vale sair fora.
- **SHARED MEMORY OFF** — *esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.*, com a solução logo abaixo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*. Esse aviso passa na frente dos outros dois, porque é o que torna a corrida inteira inútil.

Alguns segundos depois o painel sai de cena sozinho e deixa você diante do Automobilista 2, com **Corrida lançada** — *dirija no Automobilista 2. Este painel sai agora e volta sozinho com o seu resultado quando a corrida for apurada.* — depois **Esperando a corrida terminar…** e um botão **Voltar**, caso você mude de ideia antes de dirigir. Aperte **Voltar** e o painel volta a decidir sozinho.

Se a configuração nunca confirmar — porque a tentativa foi abortada ou porque o jogo nunca respondeu —, o painel sai de cena assim mesmo depois de uns quarenta segundos, em vez de ficar em cima do botão **Start** onde você jamais o alcançaria.

## Por que o app para de pular para a frente

**Troca automática de foco** (a troca automática de janela) normalmente traz o Automobilista 2 para a frente quando uma corrida começa e traz o app de volta quando ela acaba. Com o painel do headset ligado, ela é desativada de propósito: tirar o foco do jogo em VR pode travar o carregamento dele, e você já tem o painel na sua frente, então não há para onde trocar. O painel substitui a troca.

Então, se você está em VR, o painel está ligado e você se pega dando Alt+Tab no desktop, o jeito é escolher um dos dois caminhos:

- Use o painel. O **Insert** faz ele aparecer e sumir nos menus, e ele volta sozinho com o seu resultado. Você não deveria precisar do desktop.
- Ou coloque **Painel overlay em VR** em **Desligado**. Com ele desligado, uma partida em VR se comporta exatamente como uma no monitor: o app vem para a frente quando o jogo chega ao menu, no modo de janela em que você o deixou, e sai de cena quando uma corrida começa. Para isso, **Ajustes** → **Preferências do app** → **Troca automática de foco** precisa estar em **Automático**, que é como ele já vem.

São só esses dois estados. Não existe combinação em que o painel esteja ligado e a janela do desktop também fique brincando de dança das cadeiras.

## Abrir o jogo em VR sem o app

Não serve para carreira. O arquivo do mod só fica na pasta do jogo enquanto o app está aberto, e o Automobilista 2 lê esse arquivo ao iniciar — então abrir o jogo pela Steam, por um atalho ou pela pasta dá o AMS2 puro em VR: sem carreira, sem os seus grids, sem resultado registrado. Não existe ajuste que mude isso nem jeito de se acoplar depois.

O que você pode escolher é como o jogo abre. **Escolher no Steam** entrega a você a janela de inicialização da própria Steam, então você escolhe o ponto de entrada enquanto o app ainda coloca o arquivo dele no lugar antes e se conecta depois. Esse é o caminho previsto para chegar ao modo OpenXR do AMS2.

## Se algo parecer errado

- **"O app diz Conectado mas nada aparece no headset"** - **Conectado** é sobre o app e o jogo se encontrarem; não diz nada sobre o painel. Aperte **Jogar** e ponha o headset enquanto o AMS2 carrega, já que o painel sobe com o jogo e continua procurando por uns dois minutos. Se nunca aparecer, **Ajustes** → **Suporte** → **Ver registro** diz o motivo.
- **"Liguei o Painel overlay em VR e o jogo mesmo assim abriu na tela plana"** - essa chave nunca abre nada. O **Modo de lançamento** precisa ser **VR**.
- **"Liguei o painel com o jogo já rodando e nada aconteceu"** - ele é lido na abertura. A **Tecla de confirmação VR** também. Relance por **Jogar**.
- **"Escolhi Oculus VR mas parece que está indo pelo SteamVR"** - a opção diz à Steam como iniciar o jogo; o caminho por onde ele acaba renderizando também depende de como o headset está conectado. Os dois caminhos estão cobertos, então o painel funciona dos dois jeitos.
- **"O painel sumiu e Insert não faz nada"** - se você está na pista, é a regra e nada a sobrepõe. Nos menus de um fim de semana de corrida ainda aberto, aperte **Insert** de novo ou o botão de menu do controle; se nenhum funcionar, a chave do painel estava desligada nesta abertura.
- **"Panel size e Distance não fazem nada"** - eles movem o painel do SteamVR. No painel que o mod desenha dentro do jogo ainda não estão ligados.
- **"O painel mostra uma imagem parada e os cliques caem um atrás"** - é a imagem envelhecendo, não o ponteiro errando. Confira se o app continua aberto e não minimizado e relance por **Jogar**; se repetir, relate com o log anexado.
- **"Clico num campo de texto e não aparece teclado"** - o teclado na tela só é armado em aberturas **SteamVR** e **Oculus VR**, não em **Escolher no Steam**. Confira qual está selecionado na tela **Jogar**.
- **"Apertar minha tecla de confirmar abre algo no AMS2"** - você escolheu uma tecla que o jogo também usa, e o aviso embaixo diz o nome. Aperte **Mudar**, escolha uma letra e relance.
- **"Fico clicando coisas sem querer só de olhar"** - é o ponteiro de olhar do próprio Automobilista 2. **Olhar clica no AMS2**, ao lado dos ajustes de VR, decide isso: vem desligado e é aplicado quando o jogo abre.
- **"Estou preso na tela sem as mãos"** - é uma contagem regressiva, não um portão. Libera sozinha depois de alguns segundos e **Continuar** a pula. Se o que te prende diz **Setting up your race…**, é a tela seguinte e ela some com um veredito; se a configuração nunca confirma, o painel sai da frente de todo jeito depois de uns quarenta segundos e te deixa no jogo.
- **"O painel me avisa que a Shared Memory está desligada"** - a corrida não vai ser contada. Corrija antes de apertar Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, depois reinicie o jogo.
- **"O app nunca vem para a frente em VR e fico dando Alt+Tab"** - é de propósito enquanto o painel do headset está ligado. Use o painel, ou ponha **Painel overlay em VR** em **Desligado** para recuperar o comportamento de tela.
- **"Abri pela Steam em VR e o app nunca se conectou"** - o app precisa iniciar o jogo. Use **Jogar**, e **Escolher no Steam** se precisar escolher o ponto de entrada.

## Veja também

- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Navegando sem mouse](PT-Navigating-Without-A-Mouse)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Settings](PT-Settings)
- [Sua primeira corrida, do início ao fim](PT-Your-First-Race-Start-To-Finish)
- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Playing-In-VR) · [Español](ES-Playing-In-VR) · **Português** · [Italiano](IT-Playing-In-VR) · [Deutsch](DE-Playing-In-VR) · [Français](FR-Playing-In-VR) · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
