# Ajustes obrigatórios no AMS2

Dois ajustes dentro do Automobilista 2 precisam estar certos antes de uma carreira funcionar: o Shared Memory e o modo de janela. O resto desta página trata dos ajustes de corrida que o mod escreve no jogo por você, e do que dentro do jogo pode passar por cima deles.

## Shared Memory

No AMS2, abra **Options** → **System** e ponha o **Shared Memory** em **Project CARS 2**. Depois reinicie o jogo: ele só abre esse canal ao iniciar, então o reinício faz parte do ajuste.

Esse canal é como o mod acompanha a sua corrida. Sem ele, o mod nunca vê a sessão começar nem vê você cruzar a linha, e a corrida não é apurada: sem resultado, sem prêmio, sem XP, sem pontos de campeonato. Você corre do mesmo jeito. Só não conta.

Você é avisado em três lugares, e os três dizem a mesma coisa:

- No app, uma faixa âmbar no alto: **Shared Memory disabled in AMS2**, com o caminho exato dentro dela. O app só sabe disso depois de conectado a um AMS2 rodando, então a faixa aparece depois da conexão, não antes. O **Dismiss** a esconde enquanto o app ficar aberto, e ela volta enquanto o ajuste não estiver ligado.
- No jogo, antes de você apertar Start, o selo no alto da tela fica âmbar: **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.*, esta corrida NÃO será apurada, o mod não consegue ver o início nem o fim dela. Esse aviso passa na frente de todos os outros que o selo pode mostrar, porque é o único que torna a corrida inteira inútil.
- Em VR, o mesmo aviso em âmbar no painel dentro do headset, com o caminho embaixo: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Se as corridas continuarem sem ser apuradas depois de você acertar isso, abra **Settings** → **Support** → **View log**. A linha a procurar diz que o motor não conseguiu ler a memória compartilhada do Automobilista 2 durante tantos segundos enquanto a sua corrida de carreira estava acontecendo, e que por isso ela não pode ser apurada. Ela termina pedindo que você envie o registro, e é exatamente isso que se deve fazer com ele: o ajuste já está ligado, e essa é uma falha ainda em investigação. [Reportando um bug](PT-Reporting-A-Bug) diz para onde mandar.

## Sem bordas, não em tela cheia

O AMS2 tem que rodar em modo de janela sem bordas. Nem tela cheia, nem janela comum.

O assistente de primeira execução confere isso no **Step 3 of 5**, **Display requirement**: *The app covers the game window in management mode, so AMS2 must run in borderless.* — o app cobre a janela do jogo no modo de administração, então o AMS2 precisa rodar sem bordas. Se já estiver certo, você recebe um **Borderless is enabled.** verde e o passo está feito. Se não estiver, recebe **AMS2 is not in borderless mode.** e dois botões:

- O **Fix it for me** escreve o ajuste sem você abrir o jogo, e antes copia o arquivo de configuração de vídeo do jogo (`graphicsconfigdx11.xml`, na sua pasta de documentos do Automobilista 2) para um `.bak` ao lado. O AMS2 tem que estar fechado: com o jogo rodando o botão fica apagado e uma linha âmbar diz **Close AMS2 first so I can edit the display config.**
- O **Re-check** lê o arquivo de novo, para quando você preferir acertar o ajuste dentro do próprio jogo.

O **Continue** fica desligado enquanto esse passo não ficar verde. Junto com encontrar o seu jogo, é a única coisa do assistente que você não pode pular.

O motivo é este. No modo de administração o app cobre a janela do jogo e, quando você aperta Race, ele sai de cena: se minimiza, põe o AMS2 na frente e volta sozinho quando a corrida acaba. Isso é o **Auto-switch focus**, em **Settings** → **App preferences**. Uma janela que o jogo controla em exclusivo não pode ser coberta, e o foco não volta para ela de forma limpa. O sintoma típico de errar isso não é uma trava: o foco fica pulando entre as duas janelas e o ponteiro escapa do jogo alguns segundos depois de você voltar para ele.

A conferência acontece uma vez, no assistente. Se você puser o AMS2 de volta em tela cheia meses depois, nada no app avisa — você descobre pelo ponteiro.

Não existe modo de tela cheia e não existe como desligar essa exigência: cobrir a janela do jogo e devolver o foco dependem dela.

O que o app não faz é ficar por cima do jogo enquanto você pilota. Com o **Auto-switch focus** em **Automatic**, que é como ele vem, o app fica minimizado desde o instante em que a corrida é lançada até o AMS2 voltar ao menu. Em **Manual** — e em VR com o **VR overlay panel** ligado — ele deixa as janelas por sua conta, com os controles no canto superior direito.

## O que o mod faz com o seu Custom Race

Toda corrida que você lança é escrita no próprio Custom Race do AMS2. O app percorre os menus do jogo e preenche aquela tela.

Você vê isso acontecer. Primeiro vem o **Hands off for a few seconds**: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* — vamos percorrer os menus do Automobilista 2 e escrever a sua corrida no Custom Race; enquanto isso, o jogo não distingue os nossos cliques dos seus, então nos dê alguns segundos. E a regra que vem junto: *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.* — não toque no mouse, no teclado nem no volante até ver ALL SET na tela; um clique seu cai no mesmo menu e desfaz o que acabamos de escrever.

Depois o jogo mostra **Setting up your race…** por cima de uma lista do que está entrando: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** e **PRACTICE / QUALI**. Um campo que você tenha deixado em **Inherited** também aparece na lista, com **Your setup** como valor, para você ver que ele foi deixado quieto de propósito. Quando essa cobertura sai, o selo diz como foi:

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Sua corrida está configurada; parte dela só aparece quando a corrida carrega, então não se preocupe se algo parecer errado: deixe como está e aperte Start. Leve isso ao pé da letra. Vários valores não aparecem na tela do Custom Race até a corrida carregar, e corrigi-los na mão é como uma corrida que estava certa deixa de estar.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:*, não conseguimos aplicar tudo, confira isto antes de apertar Start — seguido dos grupos que não entraram. Eles têm os mesmos nomes da cobertura, mais dois que a cobertura nunca lista porque não são ajustes: **CAR** e **TRACK**. Qualquer um desses dois nessa linha quer dizer que a corrida não é a que o seu calendário diz.

O **Auto race multipliers**, em **Settings** → **Race setup**, tem uma linha para **Tyre wear** (desgaste de pneus) e outra para **Fuel usage** (consumo de combustível), cada uma em **On** ou **Inherited**. Não existe Off: **On** aumenta desgaste e consumo nas corridas curtas para que a estratégia continue importando, a distância completa fica como está, e **Inherited** não escreve nada, então vale o valor do seu próprio Custom Race. As duas linhas terminam igual: *Either way your global setting is restored after each race.* — de um jeito ou de outro, o seu ajuste global é restaurado depois de cada corrida.

Uma coisa para depois: se você for jogar on-line em seguida, feche o app e reinicie o jogo antes.

## Presets, e o que o Inherited herda de verdade

Duas coisas podem decidir os ajustes de corrida no lugar do mod, e as duas parecem defeito do mod.

**Os presets do próprio jogo.** Um preset filtra a lista de pistas e escreve as regras dele no Custom Race — a mesma tela em que nós escrevemos. É fácil de reconhecer dentro do jogo: com um preset ativo, a lista de autódromos na tela de pistas fica curta, e aparecem dois botões extras embaixo da foto da pista, ao lado do que seleciona o circuito, um aplicando as pistas padrão do preset e outro desligando o filtro dele. Desligue esse filtro antes de lançar uma corrida pelo app. Se uma corrida vier com uma regra ou uma pista que você não escolheu, essa é a primeira coisa a olhar.

**Campos herdados.** Em **Settings** → **Race setup**, o bloco **Auto or Inherited** decide campo a campo quem manda: *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* — por campo: Auto, a carreira define por você; Inherited, deixamos quieto e vale o seu próprio acerto no Custom Race. Os campos são **Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty** e **Practice & qualifying**. A observação embaixo do bloco é a parte que todo mundo pula: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* — vale para as corridas do calendário; a corrida de calibração, os testes de contrato e os eventos especiais sempre usam o acerto próprio deles; Inherited quer dizer que o jogo mantém o que quer que aquele campo tivesse no Custom Race da última vez. Essa última frase inclui o que um preset tiver deixado ali na última vez que você usou um. Junte um preset com uns dois campos em Inherited e as suas corridas saem com as regras de outra pessoa.

Um campo tem uma exceção própria. O **AI difficulty** em **Inherited** devolve a força da IA ao jogo em todo lugar, menos numa corrida: *Gate qualifiers still force maximum AI* — as classificatórias de acesso continuam forçando IA no máximo. É a etapa marcada com **SUPERLICENSE TEST**, que roda no máximo independentemente do que você tenha escolhido.

O clima não está nesse bloco. Ele tem controle próprio, na seção **Weather** da mesma tela: **Weather source**, onde **Inherited** deixa o que você tiver posto no Custom Race, **Random** deixa o jogo sortear, e **Your picks** monta uma sequência a partir dos climas que você marcar.

## O safety car

**Settings** → **Race setup**, no bloco **Auto race multipliers**: **Safety car / Full Course Yellow**, com **On**, **Off** e **Inherited**. O padrão é **On**.

**On** força a regra ligada em toda corrida que o app lança: uma bandeira amarela em todo o circuito pode ser acionada depois de um incidente na pista. Armado não é o mesmo que garantido — o jogo continua decidindo se um incidente merece uma, então uma tarde limpa simplesmente nunca vê nenhuma. **Off** força desligado em todo lugar. **Inherited** não escreve a regra, então vale o que o seu próprio Custom Race tiver, e um preset conta como sendo seu.

Ou seja: se você quer o safety car disponível em toda corrida, **On** é a resposta inteira, e você não precisa tocar em nada dentro do jogo. Se você nunca vê nenhum, leia essa linha primeiro: em **Inherited** o mod não está nem pedindo.

## As aberturas em VR leem outra configuração de vídeo

Sem bordas é um ajuste de tela comum. O assistente lê e escreve a configuração de vídeo que o jogo usa para a janela de desktop, e é a única em que ele mexe. Quando você abre por **SteamVR**, por **Oculus VR** ou no modo OpenXR do AMS2 via **Choose in Steam**, o jogo monta a janela dele a partir dos ajustes de vídeo de VR, que o app não lê nem corrige. Um visto verde no assistente não é uma promessa sobre aquela janela.

Isso importa por causa de como a corrida é montada: o mod dirige os menus do jogo na janela de desktop. Se essa janela estiver minimizada, escondida atrás de algo ou nem chegar a ser desenhada, as escritas entram pela metade — o que chega até você como **CHECK THE SETUP** com uma lista de grupos, ou como uma corrida com o carro ou a pista errados. Deixe o espelho de desktop do AMS2 visível na tela enquanto a montagem roda, e espere o **ALL SET** antes de tocar em qualquer coisa.

O Shared Memory é exatamente a mesma exigência em VR, e o aviso sobre ele aparece no painel dentro do headset.

## Quando o mod não consegue desenhar nada dentro do jogo

Se a cobertura e o selo nunca aparecem — nada de **Setting up your race…**, nada de **ALL SET** — tem outra coisa acoplada ao renderizador do jogo, e o overlay dentro do jogo nunca chega a ser desenhado.

O Smooth Motion da NVIDIA é o caso conhecido: desligue no NVIDIA App, em **Graphics** → **Automobilista 2** → **Smooth Motion**, e reinicie o jogo. Overlays de captura e transmissão que se acoplam ao DirectX podem fazer o mesmo.

Você não precisa adivinhar qual é o programa. **Settings** → **Support** → **View log** diz o nome dele.

## O que exige reiniciar o AMS2

- Ligar o Shared Memory.
- A correção da janela sem bordas, que é escrita com o jogo fechado.
- Desligar o Smooth Motion.
- Mudar o **Most cars on track**, em **Settings** → **Performance**: *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.* — novo limite salvo; o AMS2 o lê ao iniciar, então, se o jogo estiver aberto agora, reinicie para correr com esse limite.
- A faixa **The grids on track are out of date**: houve troca de pilotos enquanto o jogo estava rodando, e o AMS2 só lê os grids ao iniciar. A faixa traz um botão **Restart AMS2 now** que faz isso por você.

## Se algo parecer errado

- **"Terminei a corrida e ela nunca contou"** - Shared Memory. Antes de você apertar Start, o selo dentro do jogo teria dito **SHARED MEMORY OFF**. Ajuste no AMS2 e reinicie o jogo.
- **"O selo diz CHECK THE SETUP"** - leia a última linha do selo: ela nomeia os grupos que não entraram. Um preset ativo no Custom Race e, em VR, uma janela de desktop que não está na tela são os dois motivos de sempre.
- **"O mouse fica escapando da janela do jogo depois de alguns segundos"** - o AMS2 não está em janela sem bordas.
- **"O assistente não me deixa continuar"** - o **Display requirement** não está verde. Feche o AMS2 e aperte **Fix it for me**; o passo fica verde na hora. O **Re-check** é para quando você preferir ajustar dentro do jogo.
- **"A corrida começou com uma pista ou uma regra que eu não escolhi"** - ou um filtro de preset ficou ligado no jogo, ou aquele campo está em **Inherited**, em **Settings** → **Race setup**.
- **"Nunca aparece safety car"** - confira o **Safety car / Full Course Yellow**. Em **Inherited** quem decide é o valor do próprio jogo; **On** arma para toda corrida, embora o jogo ainda precise julgar que um incidente merece uma.
- **"Não aparece nada dentro do jogo: nem cobertura, nem selo"** - tem algo envolvendo o renderizador. **Settings** → **Support** → **View log** diz o nome.
- **"Coloquei sem bordas, mas o jogo continua abrindo em tela cheia no VR"** - as aberturas em VR leem os ajustes de vídeo próprios delas, nos quais o assistente não mexe.
- **"Sem bordas me custa frames em comparação com tela cheia"** - sem bordas é obrigatório e não existe modo de tela cheia. Em **Automatic** o app fica minimizado durante a corrida inteira, então ele não está desenhando por cima do jogo enquanto você pilota. A alavanca que existe é **Settings** → **Performance** → **Most cars on track**.

## Veja também

- [Instalação](PT-Installing)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [A tela de pré-corrida](PT-Pre-Race)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Settings](PT-Settings)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [Jogando em VR](PT-Playing-In-VR)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · **Português** · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
