# Resolvendo problemas em VR

O que conferir quando o headset fica vazio, quando uma corrida sai escrita pela metade, ou quando as ferramentas do seu rig param de funcionar no instante em que você abre o jogo pelo app.

## Connected no app, nada no headset

**Connected** na tela **Play** quer dizer uma coisa só: o app e o jogo se encontraram. O painel dentro do headset é outra máquina, com botão próprio, condições próprias e formas próprias de falhar. **Connected** com o headset vazio não é contradição. Quer dizer que a metade que carrega a sua carreira está funcionando e a metade que desenha isso na sua frente não.

Dê um tempo para a conexão antes de concluir qualquer coisa. Em VR o motor demora uns quinze segundos a mais para responder do que numa partida no monitor, porque o jogo ainda está carregando enquanto o app pergunta. Nesse intervalo você pode ver **AMS2 is running but not linked to the app. Press Link to attach.** (o AMS2 está rodando mas não está conectado ao app) e isso não significa absolutamente nada. Some sozinho.

Depois disso, siga esta lista. Os dois primeiros itens explicam a maioria dos casos.

**Aperte Play primeiro e coloque o headset depois.** O painel começa quando você aperta **Play**, não quando abre o app. Essa ordem é de propósito: um app aberto antes do headset não encontra headset nenhum, falha uma vez e deixaria você sem nada pelo resto da sessão. Amarrado ao **Play**, a ordem natural vira a ordem certa — aperte, e coloque o headset enquanto o Automobilista 2 carrega. O app fica procurando por uns dois minutos depois que você aperta.

**O botão é lido na abertura do jogo.** Ao lado do **Play**, o **Game launch mode** precisa estar em **VR**, o que abre o bloco de opções embaixo, e o **VR overlay panel** nesse bloco precisa dizer **On**. A descrição dele termina justamente na parte que as pessoas não leem: *aparece nos menus e se recolhe enquanto você dirige. Vale a partir da próxima vez que você abrir o jogo.* Ligar com o jogo já aberto não muda nada até você abrir de novo. O mesmo vale para a **VR confirm key**.

**O Choose in Steam não prepara nada no headset.** Das três entradas de **VR runtime**, só **SteamVR** e **Oculus VR** colocam alguma coisa no seu headset. **Choose in Steam** passa a decisão para a janela de inicialização da própria Steam e, como o app não tem como saber qual entrada você escolheu ali, ele não prepara nada da maquinaria do headset: sem painel, sem teclado na tela, sem tela de preparação da corrida. Esse é o modo dos motion rigs, e ele tem uma seção própria mais abaixo.

**Deixe o app aberto e não minimizado.** O que você vê no headset é uma cópia ao vivo da janela do próprio app. Feche o app com o jogo rodando e o painel é recolhido de propósito, em vez de ficar pendurado sobre a sua corrida como uma fotografia congelada.

**E então leia o log.** **Settings** (as configurações) → **Support** → **View log** traz uma linha para cada motivo pelo qual o painel não subiu: o botão estava desligado nas suas preferências, não existe runtime SteamVR neste PC, o runtime é um ao qual ele não consegue se acoplar, ou o painel de dentro do jogo assumiu o lugar. Quatro causas que, de dentro de um headset, são idênticas, nomeadas uma a uma. Leia antes de sair trocando de runtime.

## Quest 3: o botão de runtime não decide qual painel você recebe

Existem dois painéis por trás daquele único botão. Um é desenhado pelo app através do SteamVR. O outro é desenhado pelo mod dentro do jogo, e é o que você recebe quando o jogo está rodando pela rota nativa da Meta/Oculus. Você não escolhe entre eles, e de dentro do headset os dois são iguais: mesmo botão, mesma tecla de confirmação, mesma imagem.

Qual deles você recebe é decidido pelo que o jogo carregou de fato, não pelo botão que você apertou. Num Quest 3 isso importa, porque o mesmo botão vai para os dois lados dependendo de como o headset está conectado: por Link o jogo costuma carregar a rota nativa, enquanto o mesmo headset por Steam Link ou Virtual Desktop passa pelo SteamVR. Por isso o app pergunta ao jogo em vez de confiar no botão e, quando o painel de dentro do jogo está vivo, o do SteamVR se desliga em vez de disputar o mesmo espaço com ele.

O que o botão de runtime decide de verdade é como a Steam abre o jogo. **SteamVR**, com a dica *Any headset — recommended*, pede à Steam a entrada SteamVR do jogo. **Oculus VR**, com a dica *Native Meta/Oculus (Link) — lower latency*, pede a entrada Oculus. Os dois vêm marcados como **Experimental**. Então, se o sintoma é o jogo não abrir em VR de jeito nenhum — e não o painel faltando dentro de uma sessão VR que funciona —, é essa dupla que você deve mexer: abra de novo com a outra opção e veja qual entrada o seu transporte aceita.

Há um jeito de saber em qual painel você caiu. Aperte **−** e **+** em **Panel size** ou **Distance** com o headset no rosto. Se o painel se mexer enquanto você olha, você está no do SteamVR. Se nada acontecer, você está no painel que o mod desenha dentro do jogo, onde esses dois ainda não estão ligados. O botão e a **VR confirm key** funcionam nos dois.

## OpenComposite: o painel é pulado de propósito

Se o OpenComposite é o seu runtime OpenVR ativo, o app confere isso antes de encostar no runtime e não sobe o painel do SteamVR. O jogo continua rodando em VR, a conexão continua funcionando, sua carreira continua sendo registrada. O app simplesmente fica no monitor, e escreve o motivo no log.

Essa verificação existe porque aqui não há falha educada possível: pedir uma sobreposição àquele runtime encerra o processo do app na hora. O caso chegou até nós como *o AMS2 abre em VR normalmente, mas o app fecha quando eu clico em OK*. Detectar antes e ficar de fora é a solução inteira, então, se essa é a queda que você lembra, é isso que ficou no lugar dela.

Só conta o runtime que está ativo agora. Ter experimentado o OpenComposite uma vez e voltado para o SteamVR não bloqueia nada.

Você tem dois caminhos:

- Aponte o seu runtime ativo de volta para o SteamVR pelo alternador do próprio OpenComposite, abra o jogo de novo e o painel volta.
- Ou fique com o OpenComposite e coloque **VR overlay panel** em **Off**. Isso não é rebaixar para nada. Com o painel desligado, o app se comporta exatamente como numa partida no monitor: vem para a frente quando o jogo chega ao menu, sai de cena no instante em que a corrida começa e volta com o seu resultado. Isso é o **Auto-switch focus** (a troca automática de janela), em **Settings** → **App preferences**, e ele só fica suprimido enquanto o painel do headset está ligado, porque tirar o foco do jogo em VR pode travar o carregamento.

## Motion rigs e o modo OpenXR do AMS2

As ferramentas de compensação de movimento se acoplam ao modo OpenXR do jogo. Nem **SteamVR** nem **Oculus VR** abrem esse modo — eles pedem à Steam as entradas SteamVR e Oculus —, e é por isso que um rig que compensa perfeitamente quando você abre o Automobilista 2 pela sua biblioteca Steam fica mudo no instante em que você abre pelo app. Nada está sendo bloqueado. O jogo está rodando um modo diferente do que a sua ferramenta observa.

O caminho é **VR runtime** → **Choose in Steam**, com a dica *Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite*. Aperte **Play**, a Steam mostra a mesma janela de inicialização que aparece na sua biblioteca, você escolhe a entrada OpenXR e o seu rig funciona como sempre funcionou. O app continua colocando o arquivo dele no lugar antes e continua se conectando depois, então o lado da carreira não muda.

Duas coisas vêm junto com essa escolha. O app não prepara nada dentro do seu headset, pelo motivo acima. E o **Play** agora depende de você: a janela da Steam está aberta, o app está contando o tempo e, se você deixar o seletor sem resposta por tempo demais, aparece **AMS2 didn't start in time.** Essa mensagem não é o fim da tentativa — responda o seletor e, quando o jogo finalmente subir, o app se conecta sozinho.

Não existe jeito de abrir o jogo por conta própria e se acoplar depois, nem em VR nem no monitor. Quem tem que abrir o jogo é o app.

## Uma corrida que sai escrita pela metade

Esse é o caso que parece o mod se comportando mal e quase sempre é uma janela.

Sua corrida é escrita no Custom Race do próprio Automobilista 2 percorrendo os menus do jogo, e esses cliques sintéticos só são despachados enquanto a janela de desktop do jogo está em primeiro plano. O mod puxa essa janela para a frente e espera uns cinco segundos o foco assentar antes de seguir assim mesmo. Em VR esse passo é frágil, porque o espelho no desktop é a janela para a qual ninguém está olhando: ela fica atrás do app, ou minimizada, ou você clica em outra coisa enquanto a preparação corre. Cliques que caem em outro lugar se perdem, e a corrida acaba montada com o que o menu estivesse mostrando.

**O OpenXR piora isso, e vale entender por quê.** O ajuste de exibição que o assistente de primeira execução confere e corrige é o que o jogo usa para a janela de desktop, e é o único no qual o app encosta. Uma partida em VR — **SteamVR**, **Oculus VR** ou OpenXR pelo seletor — monta a janela dela a partir dos ajustes de exibição de VR do próprio jogo, que o app não lê nem escreve. Então um **Display requirement** verde no assistente não promete nada sobre a janela que uma partida em VR produz, e uma janela-espelho que nunca é desenhada direito é exatamente a condição que deixa a escrita pela metade.

Dá para ver o resultado antes de se comprometer com ele. O painel mostra **Setting up your race…** com a lista do que está entrando, e depois um veredito:

- **ALL SET** — *sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.*
- **CHECK THE SETUP**, em âmbar — *não conseguimos aplicar tudo. Confira isto antes de apertar Start:* — seguido dos grupos que não passaram, nomeados como a lista de preparação os nomeia: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

**CAR** ou **TRACK** nessa linha quer dizer que a corrida sendo montada não é a que o seu calendário diz. Saia fora em vez de largar.

Então, antes de apertar **Race**: deixe a janela de desktop do Automobilista 2 visível e na frente, e depois tire as mãos dela. O aviso âmbar que aparece durante o processo diz as duas partes e, em VR, diz uma terceira: *não toque no mouse, no teclado nem no volante até ver ALL SET na tela. Um clique seu cai no mesmo menu e desfaz o que acabamos de escrever.*, *também não dê Alt+Tab na mão. O app sai de cena sozinho e volta quando a corrida acabar.* e *no headset, evite deixar o olhar parado num ponto só: o Automobilista 2 dispara o ponteiro para onde você olha se você ficar parado tempo suficiente, e isso conta como clique no que estiver embaixo.*

Esse último é o ponteiro por olhar do próprio jogo, um ajuste das opções de VR dele e não algo nosso, e é por isso que uma corrida pode ser desfeita por alguém que não encostou em nada.

Se você dispensou o aviso com **Don't show this again**, ele volta por **Settings** → **App preferences** → **Pre-race reminder**.

## O ponteiro escapando da janela do jogo

O sintoma é inconfundível: você clica dentro do Automobilista 2 e, alguns segundos depois, o foco pula e o seu ponteiro está fora da janela do jogo de novo.

Isso é o jogo não estar em janela sem bordas. É uma exigência da tela plana, não do VR — o app cobre a janela do jogo no modo de gestão e devolve o foco quando uma corrida começa, e nenhuma das duas coisas funciona numa janela que o jogo detém com exclusividade. Quem joga em VR esbarra nisso com mais frequência mesmo assim, pelo motivo da seção anterior: a verificação do assistente sempre olhou só para o lado da janela de desktop, e uma partida em VR não lê esse ajuste.

A verificação também roda uma vez, no assistente, e nunca mais. Volte para tela cheia meses depois e nada avisa; você descobre pelo ponteiro. A página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o lado do assistente, incluindo o **Fix it for me** e o **Re-check**.

## Shared Memory, lida de dentro do headset

O aviso que mais importa em VR é o que torna a corrida inteira inútil. No painel, em âmbar, antes de você apertar Start: **SHARED MEMORY OFF** — *esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.* — com a solução logo abaixo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*.

Ele passa na frente do **CHECK THE SETUP** naquela tela porque é o único que não tem salvação. Dá para correr com a regra de pit errada e mesmo assim guardar o resultado; uma corrida que o mod nunca viu simplesmente não existe. O reinício faz parte do ajuste — o jogo só abre esse canal quando inicia.

## O painel indo embora, e quando isso está certo

Três das formas de o painel sumir não são defeito.

Ele nunca aparece enquanto você dirige, e nada passa por cima disso: nem a tecla de confirmação, nem o controle. Depois que a corrida largou e até você voltar ao menu principal do jogo, a regra automática o mantém recolhido até nos menus internos do evento, porque aquilo ainda é a sua corrida. A tecla de confirmação traz ele de volta ali se você quiser, o que é a versão do Alt+Tab dentro do headset.

Ele sai de cena alguns segundos depois que a sua corrida é configurada, e avisa ao sair: **Race launched** — *dirija no Automobilista 2. Este painel sai agora e volta sozinho com o seu resultado quando a corrida for apurada.* — depois **Waiting for the race to finish…** e um botão **Back**. Quando a corrida é apurada, ele volta sozinho.

E ele sai de cena assim mesmo, depois de uns quarenta segundos, se a configuração nunca confirmar — uma tentativa abortada ou um jogo que não respondeu. Isso também é de propósito: um painel estacionado sobre o botão **Start**, que você nunca conseguiria alcançar, seria pior do que nenhum painel.

## Um rótulo do painel para ler com atenção

O painel é uma cópia da janela do app, então a barra de cima vem junto, erro incluído. Embaixo do seu nome, o canto mostra **REP** seguido de um número de quatro dígitos. **Esse número é o seu Rating, não os seus pontos de reputação.** O rótulo está no lugar errado e vai ser corrigido. Até lá, leia aquele canto como o seu Rating; seus pontos de reputação são o número de dois ou três dígitos em **Market** (o mercado), embaixo de **REPUTATION**.

## Se algo parecer errado

- **"O app diz Connected mas não tem nada no meu headset"** - a conexão e o painel são coisas separadas. Confira se você apertou **Play** com o **Game launch mode** em **VR**, se o **VR overlay panel** diz **On** e se o **VR runtime** está em **SteamVR** ou **Oculus VR**, e não em **Choose in Steam**. Depois vá em **Settings** → **Support** → **View log**, que diz o motivo.
- **"Liguei o painel com o jogo já rodando e não aconteceu nada"** - ele é lido na abertura do jogo. A **VR confirm key** também. Abra de novo pelo **Play**.
- **"Quest 3: funciona no cabo e não sem fio"** - ou o contrário. O botão de runtime só decide como a Steam abre o jogo; o painel que você recebe é decidido pelo que o jogo carregou, e Link e Steam Link não carregam a mesma coisa. Os dois são cobertos, então comece lendo o log em vez de trocando o botão.
- **"Escolhi SteamVR e o jogo nunca abriu em VR"** - isso é a entrada de inicialização, não o painel. Abra de novo com **Oculus VR** e veja qual entrada o seu transporte aceita.
- **"Panel size e Distance não fazem nada"** - eles movem só o painel do SteamVR, e movem enquanto você olha. Se nada se mexe, você está no painel que o mod desenha dentro do jogo, onde esses dois ainda não estão ligados.
- **"Nada no headset, e eu uso OpenComposite"** - ali o painel é pulado de propósito, porque pedir uma sobreposição àquele runtime fecharia o app. Aponte o seu runtime ativo de volta para o SteamVR, ou coloque **VR overlay panel** em **Off** e use o fluxo do monitor, que passa a se comportar exatamente como no plano.
- **"O app fechava quando eu clicava em OK com o OpenComposite"** - era essa mesma causa, e agora ela é detectada antes de o runtime ser tocado.
- **"Meu motion rig compensa quando eu abro o jogo pela Steam mas não pelo app"** - a sua ferramenta observa o modo OpenXR, e nenhuma das duas opções de VR abre esse modo. Use **VR runtime** → **Choose in Steam** e escolha a entrada OpenXR na janela da própria Steam. Nesse modo não vai nada para o headset.
- **"O Play disse AMS2 didn't start in time, e a Steam tinha uma janela aberta"** - aquela janela é o seletor de inicialização da Steam esperando resposta. O app não pode responder por você, e ele continua escutando depois da mensagem.
- **"CHECK THE SETUP, e o carro ou a pista está errado"** - a janela de desktop do jogo não estava na frente enquanto a preparação corria, ou alguma coisa foi clicada durante ela. Saia fora em vez de largar naquela corrida, ponha a janela do Automobilista 2 na frente e comece de novo.
- **"Configurei janela sem bordas no assistente e as corridas continuam saindo pela metade em VR"** - o assistente lê o ajuste de exibição da janela de desktop. Uma partida em VR monta a janela dela a partir dos ajustes de VR do próprio jogo, nos quais o app não encosta.
- **"O mouse escapa da janela do jogo depois de alguns segundos"** - o Automobilista 2 não está em janela sem bordas. A verificação do assistente roda uma vez e só cobre o lado do desktop, então um sinal verde de meses atrás não prova nada hoje.
- **"Não cliquei em nada e a corrida saiu errada mesmo assim"** - o ponteiro por olhar do próprio jogo dispara para onde você olha se você ficar parado tempo suficiente. Mantenha o olhar em movimento até ver **ALL SET**.
- **"A corrida não contou"** - o painel teria mostrado **SHARED MEMORY OFF** antes de você apertar Start. Ajuste nas opções do jogo e reinicie o jogo uma vez.
- **"O painel sumiu no instante em que a corrida começou"** - comportamento correto. Ele volta sozinho com o seu resultado. Para vê-lo no meio do fim de semana, aperte a sua tecla de confirmação.
- **"O painel está mostrando uma imagem congelada do app"** - ele é uma cópia ao vivo da janela do app, então confira se o app continua aberto e não minimizado.
- **"O canto do painel diz REP e aquele número parece o meu rating"** - é o seu Rating mesmo. O rótulo está errado e vai ser corrigido. Seus pontos de reputação estão em **Market**, embaixo de **REPUTATION**.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
