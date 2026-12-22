# Resolvendo problemas em VR

O que conferir quando o headset fica vazio, quando uma corrida sai escrita pela metade, ou quando as ferramentas do seu rig param de funcionar no instante em que você abre o jogo pelo app.

## Connected no app, nada no headset

**Conectado** na tela **Jogar** quer dizer uma coisa só: o app e o jogo se encontraram. O painel dentro do headset é outra máquina, com botão próprio, condições próprias e formas próprias de falhar. **Conectado** com o headset vazio não é contradição. Quer dizer que a metade que carrega a sua carreira está funcionando e a metade que desenha isso na sua frente não.

Dê um momento à conexão antes de supor qualquer coisa. Em VR o motor demora uns quinze segundos a mais para responder que numa abertura em tela plana, porque o jogo ainda está carregando enquanto o app pergunta. Nesse intervalo você pode ver **O AMS2 está aberto mas não conectado ao app. Aperte Reiniciar o AMS2 para conectar.** e isso não quer dizer nada. Some sozinho.

Depois disso, siga esta lista. Os dois primeiros itens explicam a maioria dos casos.

**Aperte Play primeiro e coloque o headset depois.** O painel começa quando você aperta **Jogar**, não quando abre o app. Essa ordem é de propósito: um app aberto antes do headset não encontra headset nenhum, falha uma vez e deixaria você sem nada pelo resto da sessão. Amarrado ao **Jogar**, a ordem natural vira a ordem certa — aperte, e coloque o headset enquanto o Automobilista 2 carrega. O app fica procurando por uns dois minutos depois que você aperta.

**O botão é lido na abertura do jogo.** Ao lado do **Jogar**, o **Modo de lançamento** precisa estar em **VR**, o que abre o bloco de opções embaixo, e o **Painel overlay em VR** nesse bloco precisa dizer **Ligado**. A descrição dele termina justamente na parte que as pessoas não leem: *aparece nos menus e se recolhe enquanto você dirige. Vale a partir da próxima vez que você abrir o jogo.* Ligar com o jogo já aberto não muda nada até você abrir de novo. O mesmo vale para a **Tecla de confirmação VR**.

**O Choose in Steam não prepara nada no headset.** Das três entradas de **Runtime de VR**, só **SteamVR** e **Oculus VR** colocam alguma coisa no seu headset. **Escolher no Steam** passa a decisão para a janela de inicialização da própria Steam e, como o app não tem como saber qual entrada você escolheu ali, ele não prepara nada da maquinaria do headset: sem painel, sem teclado na tela, sem tela de preparação da corrida. Esse é o modo dos motion rigs, e ele tem uma seção própria mais abaixo.

**Deixe o app aberto e não minimizado.** O que você vê no headset é uma cópia ao vivo da janela do próprio app. Feche o app com o jogo rodando e o painel é recolhido de propósito, em vez de ficar pendurado sobre a sua corrida como uma fotografia congelada.

**E então leia o log.** **Ajustes** → **Suporte** → **Ver registro** traz uma linha para cada motivo pelo qual o painel não subiu: o botão estava desligado nas suas preferências, não existe runtime SteamVR neste PC, o runtime é um ao qual ele não consegue se acoplar, ou o painel de dentro do jogo assumiu o lugar. Quatro causas que, de dentro de um headset, são idênticas, nomeadas uma a uma. Leia antes de sair trocando de runtime.

## Quest 3: o botão de runtime não decide qual painel você recebe

Existem dois painéis por trás daquele único botão. Um é desenhado pelo app através do SteamVR. O outro é desenhado pelo mod dentro do jogo, e é o que você recebe quando o jogo está rodando pela rota nativa da Meta/Oculus. Você não escolhe entre eles, e de dentro do headset os dois são iguais: mesmo botão, mesma tecla de confirmação, mesma imagem.

Qual deles você recebe é decidido pelo que o jogo carregou de fato, não pelo botão que você apertou. Num Quest 3 isso importa, porque o mesmo botão vai para os dois lados dependendo de como o headset está conectado: por Link o jogo costuma carregar a rota nativa, enquanto o mesmo headset por Steam Link ou Virtual Desktop passa pelo SteamVR. Por isso o app pergunta ao jogo em vez de confiar no botão e, quando o painel de dentro do jogo está vivo, o do SteamVR se desliga em vez de disputar o mesmo espaço com ele.

O que o botão de runtime decide de verdade é como a Steam abre o jogo. **SteamVR**, com a dica *Any headset — recommended*, pede à Steam a entrada SteamVR do jogo. **Oculus VR**, com a dica *Meta/Oculus nativo (Link) — menos latência*, pede a entrada Oculus. Os dois vêm marcados como **Experimental**. Então, se o sintoma é o jogo não abrir em VR de jeito nenhum — e não o painel faltando dentro de uma sessão VR que funciona —, é essa dupla que você deve mexer: abra de novo com a outra opção e veja qual entrada o seu transporte aceita.

Há um jeito de saber em qual painel você caiu. Aperte **−** e **+** em **Tamanho do painel** ou **Distância** com o headset no rosto. Se o painel se mexer enquanto você olha, você está no do SteamVR. Se nada acontecer, você está no painel que o mod desenha dentro do jogo, onde esses dois ainda não estão ligados. O botão e a **Tecla de confirmação VR** funcionam nos dois.

## OpenComposite

O OpenComposite funciona, com o painel do app no seu headset. Se você joga por ele (com o VDXR do Virtual Desktop, PimaxXR, WMR ou o OpenXR da Meta), o mod detecta sozinho: escolha **SteamVR** ou **Oculus VR** como de costume e o jogo abre direto em OpenComposite sem abrir o SteamVR. Nos menus o app é um painel na sua frente, como no modo Oculus: mire com a cabeça e confirme com a tecla ou o botão.

A versão 0.8.1 podia fazer o AMS2 mostrar um erro do OpenComposite e fechar assim que carregava o VR. A 0.8.2 corrigiu, então atualize se está na 0.8.1.

## Stutter pelo Virtual Desktop e SteamVR

VR pelo Virtual Desktop e SteamVR pode engasgar, com ou sem o mod. Quest Link no modo **Oculus VR**, ou OpenComposite com VDXR, que pula o SteamVR, rodam lisos na máquina onde isso foi visto.

## Motion rigs e o modo OpenXR do AMS2

As ferramentas de compensação de movimento se acoplam ao modo OpenXR do jogo. Nem **SteamVR** nem **Oculus VR** abrem esse modo — eles pedem à Steam as entradas SteamVR e Oculus —, e é por isso que um rig que compensa perfeitamente quando você abre o Automobilista 2 pela sua biblioteca Steam fica mudo no instante em que você abre pelo app. Nada está sendo bloqueado. O jogo está rodando um modo diferente do que a sua ferramenta observa.

O caminho é **Runtime de VR** → **Escolher no Steam**, com a dica *Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite*. Aperte **Jogar**, a Steam mostra a mesma janela de inicialização que aparece na sua biblioteca, você escolhe a entrada OpenXR e o seu rig funciona como sempre funcionou. O app continua colocando o arquivo dele no lugar antes e continua se conectando depois, então o lado da carreira não muda.

Duas coisas vêm junto com essa escolha. O app não prepara nada dentro do seu headset, pelo motivo acima. E o **Jogar** agora depende de você: a janela da Steam está aberta, o app está contando o tempo e, se você deixar o seletor sem resposta por tempo demais, aparece **O AMS2 não iniciou a tempo.** Essa mensagem não é o fim da tentativa — responda o seletor e, quando o jogo finalmente subir, o app se conecta sozinho.

Não existe jeito de abrir o jogo por conta própria e se acoplar depois, nem em VR nem no monitor. Quem tem que abrir o jogo é o app.

## Uma corrida que sai escrita pela metade

Esse é o caso que parece o mod se comportando mal e quase sempre é uma janela.

Sua corrida é escrita no Custom Race do próprio Automobilista 2 percorrendo os menus do jogo, e esses cliques sintéticos só são despachados enquanto a janela de desktop do jogo está em primeiro plano. O mod puxa essa janela para a frente e espera uns cinco segundos o foco assentar antes de seguir assim mesmo. Em VR esse passo é frágil, porque o espelho no desktop é a janela para a qual ninguém está olhando: ela fica atrás do app, ou minimizada, ou você clica em outra coisa enquanto a preparação corre. Cliques que caem em outro lugar se perdem, e a corrida acaba montada com o que o menu estivesse mostrando.

**O OpenXR piora isso, e vale entender por quê.** O ajuste de exibição que o assistente de primeira execução confere e corrige é o que o jogo usa para a janela de desktop, e é o único no qual o app encosta. Uma partida em VR — **SteamVR**, **Oculus VR** ou OpenXR pelo seletor — monta a janela dela a partir dos ajustes de exibição de VR do próprio jogo, que o app não lê nem escreve. Então um **Requisito de tela** verde no assistente não promete nada sobre a janela que uma partida em VR produz, e uma janela-espelho que nunca é desenhada direito é exatamente a condição que deixa a escrita pela metade.

Dá para ver o resultado antes de se comprometer com ele. O painel mostra **Setting up your race…** com a lista do que está entrando, e depois um veredito:

- **ALL SET** — *sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.*
- **CHECK THE SETUP**, em âmbar — *não conseguimos aplicar tudo. Confira isto antes de apertar Start:* — seguido dos grupos que não passaram, nomeados como a lista de preparação os nomeia: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

**Carro** ou **Circuito** nessa linha quer dizer que a corrida sendo montada não é a que o seu calendário diz. Saia fora em vez de largar.

Então, antes de apertar **Corridas**: deixe a janela de desktop do Automobilista 2 visível e na frente, e depois tire as mãos dela. O aviso âmbar que aparece durante o processo diz as duas partes e, em VR, diz uma terceira: *não toque no mouse, no teclado nem no volante até ver ALL SET na tela. Um clique seu cai no mesmo menu e desfaz o que acabamos de escrever.*, *também não dê Alt+Tab na mão. O app sai de cena sozinho e volta quando a corrida acabar.* e *no headset, evite deixar o olhar parado num ponto só: o Automobilista 2 dispara o ponteiro para onde você olha se você ficar parado tempo suficiente, e isso conta como clique no que estiver embaixo.*

Esse último é o ponteiro por olhar do próprio jogo, um ajuste das opções de VR dele e não algo nosso, e é por isso que uma corrida pode ser desfeita por alguém que não encostou em nada.

Se você dispensou o aviso com **Não mostrar de novo**, ele volta por **Ajustes** → **Preferências do app** → **Aviso antes da corrida**.

## O ponteiro escapando da janela do jogo

O sintoma é inconfundível: você clica dentro do Automobilista 2 e, alguns segundos depois, o foco pula e o seu ponteiro está fora da janela do jogo de novo.

Isso é o jogo não estar em janela sem bordas. É uma exigência da tela plana, não do VR — o app cobre a janela do jogo no modo de gestão e devolve o foco quando uma corrida começa, e nenhuma das duas coisas funciona numa janela que o jogo detém com exclusividade. Quem joga em VR esbarra nisso com mais frequência mesmo assim, pelo motivo da seção anterior: a verificação do assistente sempre olhou só para o lado da janela de desktop, e uma partida em VR não lê esse ajuste.

A verificação também roda uma vez, no assistente, e nunca mais. Volte para tela cheia meses depois e nada avisa; você descobre pelo ponteiro. A página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o lado do assistente, incluindo o **Corrigir para mim** e o **Verificar de novo**.

## Shared Memory, lida de dentro do headset

O aviso que mais importa em VR é o que torna a corrida inteira inútil. No painel, em âmbar, antes de você apertar Start: **SHARED MEMORY OFF** — *esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.* — com a solução logo abaixo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*.

Ele passa na frente do **CHECK THE SETUP** naquela tela porque é o único que não tem salvação. Dá para correr com a regra de pit errada e mesmo assim guardar o resultado; uma corrida que o mod nunca viu simplesmente não existe. O reinício faz parte do ajuste — o jogo só abre esse canal quando inicia.

## O painel indo embora, e quando isso está certo

Três das formas de o painel sumir não são defeito.

Ele nunca aparece enquanto você dirige, e nada passa por cima disso: nem a tecla de confirmação, nem o controle. Depois que a corrida largou e até você voltar ao menu principal do jogo, a regra automática o mantém recolhido até nos menus internos do evento, porque aquilo ainda é a sua corrida. A tecla de confirmação traz ele de volta ali se você quiser, o que é a versão do Alt+Tab dentro do headset.

Ele sai de cena alguns segundos depois que a sua corrida é configurada, e avisa ao sair: **Corrida lançada** — *dirija no Automobilista 2. Este painel sai agora e volta sozinho com o seu resultado quando a corrida for apurada.* — depois **Esperando a corrida terminar…** e um botão **Voltar**. Quando a corrida é apurada, ele volta sozinho.

E ele sai de cena assim mesmo, depois de uns quarenta segundos, se a configuração nunca confirmar — uma tentativa abortada ou um jogo que não respondeu. Isso também é de propósito: um painel estacionado sobre o botão **Start**, que você nunca conseguiria alcançar, seria pior do que nenhum painel.

## O número no canto do painel

O painel é uma cópia da janela do app, então a barra superior vem junto. Embaixo do seu nome o canto mostra **RATING** com um número de quatro dígitos, que é o seu Rating. Os pontos de reputação são um número à parte, mostrado como **REP** em **Resultados**.

## Se algo parecer errado

- **"O app diz Conectado mas não há nada no meu headset"** - a conexão e o painel são coisas separadas. Confira se você apertou **Jogar** com **Modo de lançamento** em **VR**, se **Painel overlay em VR** diz **Ligado** e se **Runtime de VR** é **SteamVR** ou **Oculus VR** em vez de **Escolher no Steam**. Depois **Ajustes** → **Suporte** → **Ver registro**, que diz o motivo.
- **"Liguei o painel com o jogo rodando e nada aconteceu"** - ele é lido na abertura. A **Tecla de confirmação VR** também. Relance por **Jogar**.
- **"Quest 3: funciona no cabo e não sem fio"** - ou o contrário. O botão de runtime só decide como a Steam inicia o jogo; o painel que você recebe é decidido pelo que o jogo carregou, e Link e Steam Link não carregam a mesma coisa. Os dois estão cobertos, então comece lendo o log em vez de mudar o botão.
- **"Escolhi SteamVR mas o jogo nunca abriu em VR"** - isso é a entrada de abertura, não o painel. Relance com **Oculus VR** e veja qual entrada o seu transporte aceita.
- **"Panel size e Distance não fazem nada"** - movem só o painel do SteamVR, e movem enquanto você olha. Se nada se move, você está no painel que o mod desenha dentro do jogo, onde esses dois ainda não estão ligados.
- **"Nada no headset, e uso OpenComposite"** - deveria funcionar; confira se está na versão mais recente e se **Painel overlay em VR** está **Ligado**.
- **"Meu rig de movimento compensa quando inicio o jogo pela Steam mas não pelo app"** - a sua ferramenta observa o modo OpenXR, e nenhuma das opções de runtime VR o inicia. Use **Runtime de VR** → **Escolher no Steam** e escolha a entrada OpenXR na janela da própria Steam. Nada vai para o headset nesse modo.
- **"Jogar disse que o AMS2 não iniciou a tempo, e a Steam tinha uma janela aberta"** - essa janela é o seletor de abertura da Steam esperando resposta. O app não pode respondê-la e continua ouvindo depois da mensagem.
- **"CHECK THE SETUP, e o carro ou a pista estão errados"** - a janela de desktop do jogo não estava na frente enquanto a configuração rodava, ou algo foi clicado durante ela. Volte em vez de começar essa corrida, ponha a janela do Automobilista 2 na frente e lance de novo.
- **"Ajustei sem bordas no assistente e as corridas ainda saem meio aplicadas em VR"** - o assistente lê o ajuste de tela da janela de desktop. Uma abertura em VR monta a janela pelos ajustes de VR do próprio jogo, que o app não toca.
- **"O mouse escapa da janela do jogo depois de alguns segundos"** - o Automobilista 2 não está sem bordas. A checagem do assistente roda uma vez e cobre só o lado do desktop, então um verde de meses atrás não prova nada agora.
- **"Não cliquei em nada e a corrida mesmo assim saiu errada"** - se **Olhar clica no AMS2** está ligado, o ponteiro de olhar do jogo dispara onde você olha. Vem desligado.
- **"A corrida não contou"** - o painel teria mostrado **SHARED MEMORY OFF** antes de você apertar Start. Ajuste nas opções do jogo e reinicie-o uma vez.
- **"O painel sumiu no momento em que a corrida começou"** - comportamento certo. Ele volta sozinho com o resultado. Para vê-lo no meio do fim de semana, aperte a tecla de confirmar.
- **"O painel mostra uma imagem congelada do app"** - é uma cópia ao vivo da janela do app, então confira se o app continua aberto e não minimizado.

## Veja também

- [Jogando em VR](PT-Playing-In-VR)
- [Navegando sem mouse](PT-Navigating-Without-A-Mouse)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Settings](PT-Settings)
- [A tela de pré-corrida](PT-Pre-Race)
- [Limitações conhecidas](PT-Known-Limitations)
- [Resolvendo problemas](PT-Troubleshooting)
- [Reportando um bug](PT-Reporting-A-Bug)

---

[English](VR-Troubleshooting) · [Español](ES-VR-Troubleshooting) · **Português** · [Italiano](IT-VR-Troubleshooting) · [Deutsch](DE-VR-Troubleshooting) · [Français](FR-VR-Troubleshooting) · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
