# DLC e conteúdo que falta

O que a carreira faz com os pacotes do Automobilista 2 que você não tem, e como conferir o que ela acha que você tem.

## Você não precisa de nada disso

O Zero to Apex foi feito para rodar no AMS2 básico. No **Tree** (a aba da árvore de categorias), 27 dos 102 cards levam a etiqueta roxa **DLC**; as outras 75 categorias rodam com conteúdo que o jogo já te deu. Dá para subir os sete níveis, ganhar campeonatos e se aposentar sem comprar um pacote sequer.

Conteúdo faltando nunca interrompe a carreira, ele a desvia. Uma etapa num circuito que você não tem se muda para outro circuito. Uma categoria sem nenhum carro que você possa usar tranca, e a escada segue em volta dela. Os eventos especiais são o único lugar que não se muda nem se desvia.

Duas coisas para deixar claras antes de tudo. A etiqueta **DLC** de um card do **Tree** é um fato sobre a categoria — *isto é conteúdo pago* — e ela nunca verifica se você tem, então fica ali de qualquer jeito. E um pacote que você comprou mas nunca instalou conta como faltando: a carreira lê a sua instalação, não as suas notas fiscais.

## Onde o app te diz o que encontrou

**Settings** → **Content & DLC** → **Manage**. A linha em Settings diz *Packs detected in your AMS2 install. Disable one to simulate it missing.*

O pop-up lista todos os pacotes, uma linha cada: o nome do pacote, depois **Track pack**, **Car pack** ou **Cars & tracks**, depois **Detected** ou **Not detected**, e por fim três botões.

| Botão | O que ele faz |
|---|---|
| **Auto** | O padrão. O pacote segue o que o app encontra na sua instalação, e a linha diz para que lado foi: **on by detection** ou **off by detection**. |
| **On** | Você está dizendo ao app que tem o pacote, não importa o que ele ache. |
| **Off** | Você está dizendo ao app para jogar como se você não tivesse. |

A nota embaixo do título diz o mesmo: *Auto follows what the app finds in your install. On and Off are your own call and stay put through game updates.* Um **On** ou um **Off** é seu até você devolver a linha para **Auto** — um patch do jogo ou uma nova detecção não passa por cima disso.

O app só consegue ler a sua instalação com o AMS2 rodando, então uma instalação recém-feita começa sem saber de nada e diz isso: **Waiting for the game catalog — launch AMS2 once to detect your content.** Enquanto essa frase estiver de pé, todo pacote aparece como **Not detected** e nada é trancado ou substituído em lugar nenhum da carreira: sem prova, o app não bloqueia nada. Inicie o AMS2 e deixe ele nos menus por um ou dois minutos; se a frase ainda estiver lá quando você voltar, abra uma vez a tela de Custom Race do próprio jogo, que é o que faz ele carregar as listas completas de carros e pistas. Depois que ele viu tudo, ele lembra, e toda inicialização posterior do app já sabe.

Reabrir o **Manage** pergunta de novo. A leitura não fica congelada no momento em que você conectou, então, se você abriu o pop-up poucos segundos depois de iniciar o jogo e ele pareceu errado, feche com **Close** e abra outra vez.

## Detectado não é o mesmo que possuído

O AMS2 põe os arquivos de todos os pacotes em todas as instalações. Comprar um pacote é o que o libera nos menus do próprio jogo, não o que baixa os arquivos. Então "os arquivos estão no disco" te daria a loja inteira, e é por isso que o app também pergunta à Steam quais pacotes a sua conta possui.

Quando a Steam responde que um pacote não é seu, a linha ganha um **Not in your Steam account** em âmbar embaixo do nome do pacote e o conteúdo dele passa a ser tratado como faltando — mesmo quando a mesma linha diz **Detected**, porque os arquivos estarem lá é exatamente o que essa verificação existe para resolver. Comprar um circuito vendido separadamente de dentro de um pacote maior conta: aquela compra credita a parte dela do pacote.

O botão **On** fica apagado nessas linhas. Passar o mouse explica por quê: *Steam says this pack is not on your account, so it cannot be turned on. Its circuits are replaced by ones you own.* A posse é a resposta da Steam, não um interruptor deste app, então não existe aqui botão que te deixe correr com conteúdo que você não comprou. **Auto** e **Off** continuam funcionando nessas linhas.

Esse bloqueio só cai diante de um *não* claro. Se a Steam nunca responder — o app não conseguiu falar com ela, ou aquele pacote não tem contra o que ser verificado —, o app não afirma nada, o **Auto** volta a seguir só a detecção e o **On** volta a ser apertável. Esse é o caso que importa se você tem um pacote por compartilhamento familiar ou por uma segunda conta e o app não está vendo: sem resposta, o interruptor fica na sua mão, e ele fica onde você o deixar.

## Um pacote de pistas que você não tem

A etapa se muda em vez de sumir. No card dela no **Race** (a aba das corridas), um pequeno **⇄ swapped** fica ao lado do nome do circuito, e passar o mouse conta a história inteira: *Runs here instead of* o circuito original, *— that circuit belongs to* o pacote, *which is not on your Steam account.* O **Championships** lista o mesmo substituto naquela etapa, então as duas telas concordam. Você recebe esse selo seja qual for o motivo pelo qual o circuito sumiu, inclusive um pacote que você mesmo colocou em **Off**.

O substituto é escolhido, não sorteado, e a mesma etapa sempre recebe o mesmo. O app procura primeiro o mesmo autódromo em uma época que você tenha — uma versão mais antiga ou mais nova daquele circuito serve, e ele pega a mais próxima da era da própria série — e depois qualquer traçado daquele autódromo. Falhando isso, ele pega outro circuito do mesmo tipo: uma pista mista é substituída por uma pista mista, um oval por um oval, um kartódromo por um kartódromo, e ele prefere uma de porte parecido no mesmo continente antes de se preocupar com era ou país. Os traçados monstruosos, a Nordschleife e a Gesamtstrecke completa, nunca são usados como substitutos da etapa de outro; eles são disputados quando o calendário realmente pede.

Só o autódromo muda. A data, o formato, a duração da corrida, o tamanho do grid, os pontos e o prêmio continuam sendo os da etapa que o campeonato escreveu. Quando um fim de semana reúne várias classes, o fim de semana inteiro se muda para um único substituto, então um encontro multiclasse nunca é dividido em dois circuitos.

Quando nada adequado está instalado, a etapa tranca em vez de se mudar. A etiqueta de estado dela diz **Locked**, o card traz **Requires DLC** seguido do nome do pacote, e não dá para entrar. O filtro **Locked**, no topo do **Race**, reúne todas elas. Essa trava vive no **Race**: o **Championships** é uma tela informativa e continua imprimindo o nome do circuito original da etapa.

## Um pacote de carros que você não tem

Carros não são substituídos. Se uma categoria acaba sem nenhum carro que você possa usar, a série inteira tranca — todas as etapas, a temporada toda, marcadas como **Locked** e **Requires DLC** com o pacote de que precisam. Essa verificação roda antes da verificação de circuito, então uma série trancada pelos carros continua trancada onde quer que fosse correr.

Essa trava vai além do calendário. O **Market** para de oferecer vagas naquela série, porque uma oferta que você não teria como correr é uma armadilha, e uma promoção de categoria de base também nunca te leva para lá. Os rivais do pacote somem junto: um grid é montado só com os modelos que você pode usar, então um carro que você não tem nunca se alinha ao seu lado.

Quando uma categoria ainda tem alguns dos carros dela, nada tranca. O grid simplesmente usa os que você tem.

Duas nuances valem saber. Colocar um pacote em **Off** remove exatamente os carros que aquele pacote vende, então desligar um pacote que acrescenta um único carro a uma categoria de resto básica tira aquele carro e deixa a categoria em paz. E onde vários pacotes alimentam a mesma categoria — as classes de topo são assim —, uma resposta *não é sua* da Steam não tira carros de lá, porque não dá para saber de qual pacote vieram os carros de uma categoria compartilhada e o app derrubaria carros que são seus.

## Eventos especiais

Um evento é o circuito dele e o carro dele, então nada nele é trocado. A verificação acontece antes de você entrar, e não enquanto a corrida é montada.

No card da grade de eventos, onde um evento no ar diria **ENTER**, um bloqueado diz **NEEDS** e o nome do pacote, e o card não abre. Quando o app sabe que falta alguma coisa mas não consegue nomear o produto, ele diz **MISSING CONTENT**. O mesmo bloqueio aparece na prévia do evento no **Hub**.

Se você chegar à tela de pré-corrida do evento, tudo é explicado por extenso: **You need {pack}**, com *This event runs on content you don't own yet: {pack}. Once you have it, the event opens up on its own.* A versão sem nome diz **Missing content** — *This event runs on content you don't have installed.*

Um evento multiclasse só é bloqueado quando você não tem carro para nenhuma das classes dele. Se você tiver carro para uma delas, entra e corre com ela; a classe que falta fica fora do grid.

## Testar um pacote antes de comprar

É para isso que serve o **Off**. Ponha um pacote em **Off** e a carreira passa a se comportar exatamente como para quem não o tem: os circuitos dele são substituídos, as séries dele trancam, os carros dele somem dos grids. Corra uma temporada assim para ver quanto de calendário você estaria perdendo de verdade, depois devolva a linha para **Auto** e tudo volta.

Suas escolhas ficam com o app, não com a sua carreira, então elas sobrevivem a uma atualização do jogo e são as mesmas em todos os perfis.

## Quando um carro some da sua Garage

Antes de o AMS2 ter rodado uma vez, o app não filtra nada, então a **Garage** e as listas de carros mostram o catálogo inteiro. Na primeira vez que o app lê a sua instalação, tudo o que ele decide que você não pode usar cai fora de todas as listas em que aparecia, **Garage** incluída. A linha embaixo do título, **{n} owned · {m} classes**, cai junto, e uma garagem que ficou sem nada mostra **You need a car in this class**.

Três coisas causam isso, e **Settings** → **Content & DLC** diz qual delas foi:

- O pacote do carro diz **Not detected**. O AMS2 não está mais listando aquele carro, o que em geral significa verificar ou reinstalar os arquivos do jogo.
- A linha diz **Not in your Steam account**. Os arquivos estão lá, mas a sua conta não é dona do pacote.
- Você mesmo pôs aquele pacote em **Off**.

O carro não foi vendido, nem perdido, nem reembolsado. A posse fica no save da sua carreira, intocada. Instale o pacote, compre, ou devolva a linha para **On** onde isso for permitido, e o carro está de volta na prateleira com a mesma pintura que você deu a ele. Nada mais no save se mexe, para um lado nem para o outro.

## Se alguma coisa parecer errada

- **"Uma etapa está sendo disputada num circuito que não está no calendário do campeonato"** - você não tem o original. Passe o mouse pelo selo **⇄ swapped** ao lado do nome do circuito para ver qual circuito ele substitui e qual pacote ele queria.
- **"Todas as etapas de uma série dizem Requires DLC"** - essa é a trava de carro, não a de pista: a categoria não tem nenhum carro que você possa usar. O nome do pacote está no selo.
- **"Um pacote que eu tenho diz Not detected"** - o app ainda não leu a sua instalação, ou o AMS2 não está listando o pacote. Inicie o AMS2, deixe ele chegar aos menus, abra a tela de Custom Race dele uma vez e volte. Se ainda disser **Not detected**, ponha a linha em **On**.
- **"Uma linha diz Detected e Not in your Steam account ao mesmo tempo"** - os arquivos estão instalados, a compra não está na sua conta. O AMS2 distribui os arquivos de todos os pacotes para todo mundo, então essa dupla é a cara normal de um pacote que você não comprou.
- **"O botão On não aperta"** - a Steam respondeu que o pacote não está na sua conta, e nenhum interruptor daqui passa por cima disso. Compre o pacote, ou use **Off** e **Auto**, que continuam funcionando naquela linha.
- **"Um pacote está em On e o conteúdo dele sumiu mesmo assim"** - a mesma coisa: a linha recebeu um *não é sua* da Steam depois de você tê-la ajustado. Aperte **Auto** para arrumar a linha.
- **"Comprei o pacote e a etapa continua trancada"** - o app lê a sua instalação e pergunta à Steam com o AMS2 rodando. Inicie o jogo uma vez para ele pegar o conteúdo novo, depois abra o **Manage** de novo e confira se a linha diz **Detected** sem a frase âmbar.
- **"Um carro sumiu da minha Garage"** - veja a seção acima. Ele continua no seu save e volta junto com o pacote dele.
- **"O Tree mostra a etiqueta DLC numa categoria que eu tenho"** - aquela etiqueta quer dizer que a categoria é conteúdo pago e nunca verifica a sua instalação. **Settings** → **Content & DLC** é a tela que sabe o que você tem.
- **"Um evento especial não me deixa entrar, mas uma etapa normal naquele circuito funciona"** - etapas normais ganham um circuito substituto; eventos não. Um evento é o circuito dele e o carro dele.
- **"Nada estava trancado quando eu comecei e agora etapas estão trancando"** - o app não tinha visto a sua instalação naquela primeira vez, então não bloqueou nada. O que você está vendo agora é o estado real.
- **"O Championships ainda mostra o circuito original de uma etapa que o Race diz estar Locked"** - aquela tela imprime o calendário como foi escrito. A trava, e a entrada, vivem no **Race**.
- **"Coloquei um pacote em Off e quero tudo de volta"** - ponha a linha em **Auto**. A detecção reassume e as substituições e travas que ela causou desaparecem.

## Veja também

- [O Tree](PT-Tree)
- [Race](PT-Race)
- [Championships](PT-Championships)
- [Garage](PT-Garage)
- [Settings](PT-Settings)
- [Eventos especiais](PT-Special-Events)
- [Circuitos fictícios](PT-Fictional-Tracks)
- [Séries e eras](PT-Series-And-Eras)
- [Rivais e grids](PT-Rivals-And-Grids)
- [O mercado de pilotos](PT-The-Driver-Market)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](DLC-And-Missing-Content) · [Español](ES-DLC-And-Missing-Content) · **Português** · [Italiano](IT-DLC-And-Missing-Content) · [Deutsch](DE-DLC-And-Missing-Content) · [Français](FR-DLC-And-Missing-Content) · [Русский](RU-DLC-And-Missing-Content) · [한국어](KO-DLC-And-Missing-Content)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
