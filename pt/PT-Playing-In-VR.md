# Jogando em VR

A mesma carreira, vivida de dentro do headset: o app aparece como um painel flutuante na sua frente, você clica nele olhando ou apontando, e ele sai do caminho quando você vai dirigir.

## O botão que leva você para o VR não é o que se chama VR overlay panel

Esses dois vivem sendo confundidos, então é por aqui que a gente começa.

**Game launch mode** (o modo como o app abre o jogo) é o que leva você para o VR. Deixe em **VR** e o **Play** abre o Automobilista 2 em realidade virtual. Se ficar em **Flat**, o jogo abre no monitor, não importa o que mais você mexa.

**VR overlay panel** (o painel do app dentro do headset) decide uma coisa só: se o app é desenhado dentro do headset. Desligue e o jogo continua rodando em VR exatamente como antes — o app simplesmente fica no monitor e você levanta o headset para usar. Sua carreira, seus grids e seus resultados são idênticos dos dois jeitos. O botão se explica sozinho: *mostra um painel flutuante com o app dentro do headset quando você joga em VR, com um ponteiro para clicar nele. Funciona igual no SteamVR e no Oculus. Aparece nos menus e se recolhe enquanto você dirige. Vale a partir da próxima vez que você abrir o jogo.*

Os dois ficam na tela **Play** (a tela de onde o jogo é aberto), embaixo do botão. A linha se chama **Game launch mode** e oferece **Flat** e **VR**; ao apertar **VR** abre embaixo um bloco com o runtime, o botão do painel, o tamanho dele, a distância e a tecla de confirmação. Em **Settings** (as configurações) → **App preferences** também existe uma linha **Game launch mode**, mas lá são quatro botões lado a lado — **Flat**, **SteamVR**, **Oculus VR**, **Choose in Steam** — e nada sobre o painel. O painel e os ajustes dele só existem ao lado do **Play**.

## Escolhendo o runtime

Com **VR** selecionado, **VR runtime** oferece três, cada um com a sua linha:

| Opção | O que o app diz sobre ela |
|---|---|
| **SteamVR** | **Any headset — recommended** (qualquer headset, recomendado), marcado como **Experimental** |
| **Oculus VR** | **Native Meta/Oculus (Link) — lower latency** (rota nativa da Meta/Oculus, com menos latência), marcado como **Experimental** |
| **Choose in Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** (abre o seletor de inicialização da Steam) |

Essa escolha diz à Steam como abrir o jogo. Ela não decide por completo o caminho pelo qual o jogo vai renderizar depois: num Quest, uma sessão por cabo e uma sessão sem fio podem acabar em caminhos diferentes a partir da mesma opção. Tudo bem. Existem duas versões do painel do headset, uma para cada caminho, e o app entrega o trabalho para a que a sua sessão estiver usando de verdade. De dentro do headset você não consegue diferenciar, e nem precisa.

**Choose in Steam** é a exceção que vale conhecer. Ela passa a decisão para a janela de inicialização da própria Steam, que é o único caminho até o modo OpenXR do AMS2 — o que as ferramentas de compensação de motion rig precisam. Como o app não tem como saber no que você clicou naquela janela, ele não prepara nada dentro do headset nesse modo: sem painel, sem teclado na tela, sem tela de largada. Isso também significa que o **Play** pode parar em **AMS2 didn't start in time.** (o AMS2 não abriu a tempo) enquanto o seletor da Steam espera uma resposta que ninguém deu. Responda o seletor e o app se conecta assim mesmo.

## Estar conectado e ter painel são duas coisas diferentes

**Connected** na tela **Play** quer dizer que o app e o jogo se encontraram. Não diz nada sobre o headset, então **Connected** com o headset vazio não é contradição.

O painel começa quando você aperta **Play**, não quando abre o app. Isso é de propósito: abrir o app antes de colocar o headset não encontraria headset nenhum, falharia uma vez e deixaria você sem nada pelo resto da sessão. A ordem que funciona é a natural — aperte **Play** e coloque o headset enquanto o AMS2 carrega. Ele fica procurando por uns dois minutos.

Se mesmo assim o painel nunca aparecer, **Settings** → **Support** → **View log** diz o motivo com todas as letras, em vez de deixar você adivinhando entre causas que, de dentro de um headset, são idênticas: o botão do painel estava desligado, não existe SteamVR neste PC, o runtime é um ao qual ele não consegue se acoplar, ou o painel de dentro do jogo assumiu o lugar.

## Tamanho, distância e a tecla que clica

Embaixo do botão do painel, **Panel size** (o tamanho) e **Distance** (a distância) aparecem em metros, com um **−** e um **+**. Começam com 2,8 m de largura e 1,50 m de distância, e os botões apagam nos extremos: de 1,2 m a 5,0 m de largura, de 0,75 m a 4,00 m de distância. Com o headset no rosto dá para ver o painel mudando enquanto você aperta, porque esses dois valem na hora e não na próxima abertura. Eles movem a versão SteamVR do painel; no que o mod desenha dentro do jogo ainda não estão ligados.

**VR confirm key** (a tecla de confirmação em VR) é a tecla que faz as vezes do clique, esteja você mirando com o olhar ou com um controle. Ela começa como **M**. Aperte **Change**, o botão vira **Press a key…** e a próxima tecla que você apertar toma o lugar. Se escolher uma que o Automobilista 2 também usa — Enter, Espaço, Esc, Backspace — aparece um aviso ao lado: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.** (essa tecla também confirma no AMS2, então apertá-la vai quase certamente fazer outra coisa além do clique). Nada é bloqueado, mas dali em diante um toque faz duas coisas ao mesmo tempo, e as pessoas acabam nas Opções do jogo sem entender por quê. Esse ajuste vale a partir da próxima vez que você abrir o jogo.

## Quando o painel aparece e quando ele não aparece

Você não precisa cuidar dele. Ele aparece enquanto você está nos menus do jogo e se recolhe enquanto você dirige.

Com você na pista, ele nunca aparece, e nada o traz de volta: nem a tecla, nem o controle. É uma regra firme, não um esquecimento: uma tela pendurada na sua frente a 200 km/h não é recurso, é estorvo.

Existe um caso intermediário. Depois que um fim de semana de corrida nosso está aberto — você está no box, nos boxes, lendo os tempos da classificação —, aqueles são menus do jogo, mas o painel fica de fora de propósito, porque no monitor o app também fica minimizado esse tempo todo. Ali o **Insert** faz o painel sair e voltar a se esconder, e no painel do SteamVR o botão de menu do controle faz o mesmo. Pense nisso como o Alt+Tab do headset: funciona nos menus, nunca passa por cima da regra da pista, e devolve o comando ao automático assim que você muda de contexto.

Depois da corrida o painel volta sozinho com o seu resultado. Você não precisa chamá-lo.

Ele também vai embora de vez se você fechar o app, porque o que você está vendo é uma cópia ao vivo da janela do próprio app. Sem o app, não há o que copiar, então ele é recolhido em vez de ficar pendurado sobre a sua corrida como uma fotografia congelada.

Como é uma cópia daquela janela, a barra de cima vem junto — e tem um rótulo ali que precisa ser lido com atenção. Embaixo do seu nome, o canto mostra **REP** seguido de um número de quatro dígitos. **Esse número é o seu Rating, não os seus pontos de reputação.** O rótulo está no lugar errado e vai ser corrigido; até lá, leia aquele canto como o seu Rating. Seus pontos de reputação são o número de dois ou três dígitos em **Market**, embaixo de **REPUTATION**.

## Apontar, clicar, digitar

Duas formas de mirar, e você não escolhe entre elas. Mexa um controle e o laser dele assume, com o SteamVR desenhando o feixe e o ponto para você. Deixe os controles parados um instante — que é o que acontece com as duas mãos no volante — e a mira passa para o olhar: um anel branco marca para onde você está olhando, e ele se preenche no instante em que a tecla de confirmação é registrada, então dá para saber se o clique saiu ou não.

De qualquer jeito, quem clica é a tecla de confirmação. Só o gatilho não basta no painel do SteamVR, porque ali o jogo segura o foco de entrada; a tecla funciona nos dois, e é por isso que só existe um gesto para aprender.

Telas longas rolam de duas maneiras. O analógico do controle rola a lista para a qual você estiver apontando, e duas setas ficam encostadas na borda direita do app, aparecendo só quando há o que rolar e apagando em cada extremo. As listas suspensas — os campos de data quando você cria um piloto, por exemplo — abrem dentro da janela, com linhas grandes, para poderem ser acertadas com o laser.

Clique num campo de texto e um **On-screen keyboard** (teclado na tela) abre na parte de baixo: letras, números, **⇧** para uma maiúscula, **⌫**, além de **space**, **clear** e **done**. O campo que está recebendo o texto fica contornado em cor, porque com o app em segundo plano não existe cursor piscando para dizer onde as letras estão indo. Não há Ñ nem acentos, e isso é de propósito — quanto menos teclas, menos lugares para errar com os olhos. Use para o nome do seu piloto, o nome da equipe, o nome de um perfil ou a busca de pinturas.

## Largando para uma corrida com o headset no rosto

A ordem é sempre a mesma, e saber disso é o que evita você mexer no que não deve.

Primeiro o aviso âmbar **Hands off for a few seconds** (tire as mãos por alguns segundos): *estamos prestes a percorrer os menus do Automobilista 2 e escrever a sua corrida no Custom Race. O jogo não distingue os nossos cliques dos seus enquanto isso acontece, então nos dê alguns segundos.* Em VR ele lista três coisas em vez de duas — *não toque no mouse, no teclado nem no volante até ver ALL SET na tela*, *também não dê Alt+Tab na mão* e a que só importa dentro do headset: *no headset, evite deixar o olhar parado num ponto só: o Automobilista 2 dispara o ponteiro para onde você olha se você ficar parado tempo suficiente, e isso conta como clique no que estiver embaixo.*

Essa tela não bloqueia nada. Ela conta o tempo no próprio botão — **Continue · 5** — e libera sozinha, você apertando ou não. **Don't show this again** esconde o aviso para sempre, e **Settings** → **App preferences** → **Pre-race reminder** traz ele de volta.

Depois o painel fica opaco com **Setting up your race…** (preparando a sua corrida), um indicador girando, a linha *não mexa nas configurações que ajustamos para esta corrida* e a lista completa do que está sendo escrito: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** e **TRACK**. O que o mod não está forçando aparece como **Not forced**; o que você decidiu em **Settings** aparece como **Your setup**. No monitor, a janela do próprio jogo fica coberta por essa mesma tela; dentro do headset essa cobertura não chega até você, então quem cobre é o painel.

Depois o veredito, em uma de três formas:

- **ALL SET** — *sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.*
- **CHECK THE SETUP** — *não conseguimos aplicar tudo. Confira isto antes de apertar Start:*, seguido dos grupos que não entraram. **CAR** ou **TRACK** nessa linha quer dizer que a corrida sendo montada não é a que o seu calendário diz, e aí vale sair fora.
- **SHARED MEMORY OFF** — *esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.*, com a solução logo abaixo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*. Esse aviso passa na frente dos outros dois, porque é o que torna a corrida inteira inútil.

Alguns segundos depois o painel sai de cena sozinho e deixa você diante do Automobilista 2, com **Race launched** — *dirija no Automobilista 2. Este painel sai agora e volta sozinho com o seu resultado quando a corrida for apurada.* — depois **Waiting for the race to finish…** e um botão **Back**, caso você mude de ideia antes de dirigir. Aperte **Back** e o painel volta a decidir sozinho.

Se a configuração nunca confirmar — porque a tentativa foi abortada ou porque o jogo nunca respondeu —, o painel sai de cena assim mesmo depois de uns quarenta segundos, em vez de ficar em cima do botão **Start** onde você jamais o alcançaria.

## Por que o app para de pular para a frente

**Auto-switch focus** (a troca automática de janela) normalmente traz o Automobilista 2 para a frente quando uma corrida começa e traz o app de volta quando ela acaba. Com o painel do headset ligado, ela é desativada de propósito: tirar o foco do jogo em VR pode travar o carregamento dele, e você já tem o painel na sua frente, então não há para onde trocar. O painel substitui a troca.

Então, se você está em VR, o painel está ligado e você se pega dando Alt+Tab no desktop, o jeito é escolher um dos dois caminhos:

- Use o painel. O **Insert** faz ele aparecer e sumir nos menus, e ele volta sozinho com o seu resultado. Você não deveria precisar do desktop.
- Ou coloque **VR overlay panel** em **Off**. Com ele desligado, uma partida em VR se comporta exatamente como uma no monitor: o app vem para a frente quando o jogo chega ao menu, no modo de janela em que você o deixou, e sai de cena quando uma corrida começa. Para isso, **Settings** → **App preferences** → **Auto-switch focus** precisa estar em **Automatic**, que é como ele já vem.

São só esses dois estados. Não existe combinação em que o painel esteja ligado e a janela do desktop também fique brincando de dança das cadeiras.

## Abrir o jogo em VR sem o app

Não serve para carreira. O arquivo do mod só fica na pasta do jogo enquanto o app está aberto, e o Automobilista 2 lê esse arquivo ao iniciar — então abrir o jogo pela Steam, por um atalho ou pela pasta dá o AMS2 puro em VR: sem carreira, sem os seus grids, sem resultado registrado. Não existe ajuste que mude isso nem jeito de se acoplar depois.

O que você pode escolher é como o jogo abre. **Choose in Steam** entrega a você a janela de inicialização da própria Steam, então você escolhe o ponto de entrada enquanto o app ainda coloca o arquivo dele no lugar antes e se conecta depois. Esse é o caminho previsto para chegar ao modo OpenXR do AMS2.

## Se algo parecer errado

- **"O app diz Connected e não aparece nada no headset"** - **Connected** é sobre o app e o jogo terem se encontrado; não diz nada sobre o painel. Aperte **Play** e coloque o headset enquanto o AMS2 carrega, já que o painel sobe junto com o jogo e fica procurando por uns dois minutos. Se nunca aparecer, **Settings** → **Support** → **View log** diz o motivo.
- **"Liguei o VR overlay panel e o jogo abriu no monitor mesmo assim"** - esse botão não abre nada. O **Game launch mode** é que precisa estar em **VR**.
- **"Liguei o painel com o jogo já aberto e não aconteceu nada"** - ele é lido na abertura do jogo. A **VR confirm key** também. Abra de novo pelo **Play**.
- **"Escolhi Oculus VR e parece que está indo pelo SteamVR"** - a opção diz à Steam como abrir o jogo; o caminho pelo qual ele acaba renderizando depende também de como o seu headset está conectado. Os dois caminhos são cobertos, então o painel funciona de qualquer jeito.
- **"O painel sumiu e o Insert não faz nada"** - se você está na pista, essa é a regra e nada passa por cima dela. Nos menus de um fim de semana ainda aberto, aperte **Insert** de novo, ou o botão de menu do seu controle; se nenhum dos dois resolver, o botão do painel estava desligado nessa abertura.
- **"Panel size e Distance não fazem nada"** - eles movem o painel do SteamVR. No painel que o mod desenha dentro do jogo, esses dois ainda não estão ligados.
- **"O painel mostra uma imagem parada e os cliques caem um atrás"** - é a imagem que ficou velha, não o ponteiro se comportando mal. Verifique se o app continua aberto e não minimizado e abra de novo pelo **Play**; se repetir, reporte com o log anexado.
- **"Clico num campo de texto e nenhum teclado aparece"** - o teclado na tela só é preparado para partidas em **SteamVR** e **Oculus VR**, não para **Choose in Steam**. Veja qual está selecionado na tela **Play**.
- **"Apertar minha tecla de confirmação abre alguma coisa no AMS2"** - você escolheu uma tecla que o jogo também usa, e o aviso embaixo dela diz isso pelo nome. Aperte **Change**, escolha uma letra e abra o jogo de novo.
- **"Fico clicando em coisas sem querer só de olhar"** - esse é o ponteiro por olhar do próprio Automobilista 2, não o nosso: fique com os olhos parados num botão dele por tempo suficiente e ele dispara. É por isso que o aviso de tirar as mãos pede para você manter o olhar em movimento enquanto a corrida está sendo escrita.
- **"Estou travado na tela de tirar as mãos"** - é uma contagem, não uma barreira. Ela libera sozinha depois de alguns segundos e o **Continue** pula. Se o que está na sua frente for o **Setting up your race…**, essa é a tela seguinte e ela sai com um veredito; e se a configuração nunca confirmar, o painel sai de cena assim mesmo depois de uns quarenta segundos e deixa você no jogo.
- **"O painel avisa que a Shared Memory está desligada"** - a corrida não vai contar de jeito nenhum. Resolva antes de apertar Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, e reinicie o jogo.
- **"O app nunca vem para a frente em VR e eu fico dando Alt+Tab"** - isso é de propósito enquanto o painel do headset está ligado. Use o painel, ou coloque **VR overlay panel** em **Off** para ter de volta o comportamento do monitor.
- **"Abri pela Steam em VR e o app nunca conectou"** - quem tem que abrir o jogo é o app. Use o **Play** e, se precisar escolher o ponto de entrada, o **Choose in Steam**.
- **"O canto do painel diz REP e aquele número parece o meu rating"** - é o seu Rating mesmo. O rótulo está errado e vai ser corrigido. Seus pontos de reputação estão em **Market**, embaixo de **REPUTATION**.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
