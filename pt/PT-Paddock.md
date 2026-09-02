# Paddock

A aba em que você olha todas as vagas do mundo: quem dirige cada uma, até que ano, quais estão em jogo agora e com o que você já se comprometeu.

## O cabeçalho

O título **PADDOCK** vem com um selo que diz em que ponto do ano você está: **SEASON** (temporada), **TRANSFER WINDOW** (janela de transferências) ou **DECISION WEEK** (semana de decisão). À direita fica **Signing for {year}** — a temporada para a qual valem as vagas desta tela, que no seu primeiro ano, o ano comprimido, é este mesmo ano e não o seguinte.

Depois dele vem uma contagem regressiva, que muda conforme a fase. Em **SEASON** ela diz **{days} days to the window**. Com a janela aberta, passa a **{days} days to the decision**. Você nunca vê as duas, e só o avanço do relógio mexe em qualquer uma delas.

O número na própria aba **Paddock** conta as ofertas em que você pode agir, mais as negociações à espera da sua resposta. Ofertas ainda travadas acima do seu nível não entram na conta.

## Três sub-abas

| Aba | O que tem dentro |
|---|---|
| **OPPORTUNITIES** | A lista de ofertas — tudo o que uma equipe realmente colocou na sua frente. Este é o mercado, e o Paddock abre aqui. |
| **THE PADDOCK** | O mundo. As vagas **IN PLAY** em cima, e embaixo cada categoria, cada equipe e cada piloto. |
| **MY CONTRACTS** | O que você já assinou, o que isso exige de você e quanto custaria sair. |

Na **DECISION WEEK** as três abas desaparecem. Aquela semana não tem outro assunto, então a tela vira duas colunas e fica assim até a semana passar.

## THE PADDOCK: o mundo

A barra da esquerda lista todas as categorias do mundo que têm vagas, você podendo entrar nelas ou não, agrupadas por disciplina — **Single-seater** (monopostos), **Touring** (turismo), **GT**, **Endurance**, **Entry** (categorias de entrada) e **Offroad** —, cada uma com a sua cor na lateral da linha. Sob o nome da categoria vem **{n} seats**, e **you race here** quando ela é uma das suas. A barra abre na categoria em que você corre; se você não corre em nenhuma, abre na que tem mais coisa acontecendo.

Cada linha pode carregar até três contadores, e eles querem dizer coisas diferentes:

- O da cor de destaque, com uma estrela, **{n} seats you are in**, é onde você se candidatou ou foi sondado. Vem primeiro porque é o único que diz respeito diretamente a você.
- O ciano, **{n} seats in play**, conta as demais vagas daquela categoria que esta janela colocou na mesa.
- O dourado de contorno, **{n} contracts expire this year**, ainda não é oportunidade. São as vagas que virarão oportunidade quando a janela abrir. Ele continua na tela mesmo com a janela aberta, porque saber que outras três estão prestes a cair é o que faz valer a pena esperar em vez de assinar a primeira coisa que aparece.

Escolha uma categoria e o lado direito lista as equipes dela. O cabeçalho acima delas repete **TIER {n}**, **{n} seats** e, quando houver, **{n} expire this year** e **{n} in play**. Sua própria equipe vem primeiro, com o selo **YOUR TEAM**; depois as equipes com uma vaga em jogo, marcadas com o estado dessa vaga; depois as que têm contrato vencendo neste ano; e então todas as outras, em ordem de grid.

Clique numa equipe para abri-la. Cada carro dela mostra o piloto, a idade entre parênteses e **until {year}**. Um carro que ninguém ocupa diz **open seat**.

## IN PLAY, e o que os estados querem dizer

Acima do mundo fica **IN PLAY**: as vagas que esta janela colocou na mesa, agrupadas por categoria com **TIER {n}** ao lado de cada uma, do nível mais alto para o mais baixo. Fora da janela não há nenhuma, e o bloco explica por que em vez de ficar em branco: **No seats in play — the window opens later in the year.** Nada está quebrado; simplesmente não é a hora.

Nem toda vaga livre do mundo chega a essa lista. As categorias de época, aquelas que você corre como [Memories](PT-Memories) em vez de disputar, nunca abrem janela. Também não abrem as categorias cujos carros ou pistas você não instalou, nem as muito abaixo do nível que você já alcançou. Todas continuam ali embaixo para você navegar.

Cada linha de vaga mostra a equipe, depois o piloto que a ocupa hoje com **until {year}**, e então um selo de estado:

| Selo | O que quer dizer |
|---|---|
| **FREE** | Em jogo, ninguém se candidatou ainda. |
| **SOUNDED OUT** | A equipe veio falar com você sobre essa vaga. Ela continua aberta, e candidatar-se continua sendo por sua conta. |
| **CONTESTED** | Alguém está brigando por ela. Se você se candidatou, esse alguém inclui você. |
| **OFFERED** | A semana de decisão foi a seu favor. A vaga é sua, é só assinar. |
| **TURNED DOWN** | A semana de decisão foi contra você. A linha traz **taken by {name}**. |
| **RENEWED** | O piloto que estava nela ficou. Não há mais nada em jogo. |

Duas etiquetas podem aparecer antes do estado. **THEY ASKED ABOUT YOU** vai em toda vaga para a qual uma equipe sondou você, e continua na linha depois que você se candidata e o estado vira **CONTESTED**. **YOU APPLIED** quer dizer que você já está na briga por ela. Nenhuma das duas é uma oferta, e nenhuma inscreve você em nada: a etiqueta é o movimento da equipe, **Apply** é o seu.

As equipes sondam você por dois motivos. Ou você tem histórico com elas — é a barra **RELATION** no painel da vaga — ou a vaga está no nível que você já alcançou, ou abaixo dele. Uma vaga bem acima de você chega sem convite. Essa você vai buscar sozinho.

## O que o Apply faz

**Apply** coloca você na disputa por aquela vaga. É só isso. Nenhum dinheiro se move, nenhum contrato é criado e nada é prometido a você. O estado da vaga muda de **FREE** ou **SOUNDED OUT** para **CONTESTED**, a linha ganha a etiqueta **YOU APPLIED** e o painel da vaga passa a dizer **You are in the fight for this seat**. Todo o resto espera a semana de decisão. A linha acima da lista em **OPPORTUNITIES** resume tudo numa frase: **Applying commits nothing — everything resolves in decision week.**

Você não pode retirar uma candidatura, e candidatar-se duas vezes não faz nada. O botão só aparece numa vaga **FREE** ou **SOUNDED OUT** em que você ainda não se candidatou — em qualquer outra não há nada em que entrar.

Um aviso, porque a mesma palavra faz dois trabalhos diferentes. Numa linha de vaga aqui, **Apply** só inscreve você. Em **OPPORTUNITIES**, abra uma oferta com **See more ->** e o botão no fim dela diz **APPLY** numa vaga aberta e **ACCEPT CONTRACT** numa que a equipe mandou — e os dois assinam o contrato ali mesmo, na hora.

Duas coisas fazem o **Apply** não fazer absolutamente nada, sem mensagem nenhuma. Uma vaga mais de um degrau acima do seu nível de carreira está fora de alcance — um degrau acima é de propósito, dois não são —, e o mesmo vale para uma categoria cuja superlicença você não conquistou. Se você apertar e a linha não virar **CONTESTED**, compare o **TIER {n}** da vaga com o **Unlocked to L{n}** da aba **Tree** (a árvore de progressão) e confira o painel **Superlicenses** em **Profile** (o seu perfil).

## O painel da vaga

Clique em qualquer linha de vaga e um painel desliza pela direita. Escape fecha, o **✕** também, e clicar na área escura de fora também.

O topo dele nomeia a equipe, repete o estado e diz quem está saindo: **frees {name}**, com a idade dele e o **until {year}**. À direita, **RELATION** desenha uma barra para a sua relação com aquela equipe — o histórico que vocês têm, as ofertas dela que você aceitou ou desprezou. É por isso que algumas equipes vêm atrás de você e outras nunca vêm.

Embaixo vem **Team car**: a máquina que aquela vaga dirige, com foto. Numa classe que roda vários carros diferentes, essa linha é o que separa duas vagas que de resto são iguais.

### WHAT THEY ASK, OUT LOUD

Esta é a parte que vale ler antes de se candidatar.

Ela começa com uma frase sobre o caráter da equipe, uma entre seis: **They pick on merit** (escolhem por mérito), **They build around youth** (constroem em torno da juventude), **They want a safe pair of hands** (querem alguém seguro), **They follow the money** (seguem o dinheiro), **They race under their own flag** (correm sob a própria bandeira) e **They reward loyalty to the brand** (premiam a lealdade à marca).

Depois vem a exigência dura: **A rating of at least {n}**, com o seu próprio número ao lado e um tique verde ou um xis vermelho na frente.

Depois, até quatro linhas desenhadas como duas barras sobrepostas cada uma — a barra fraca é o quanto aquela equipe liga para aquele fator, a barra sólida é o que você entrega. Os fatores são **Raw pace** (ritmo puro), **Clean racing** (correr limpo), **Time in this category** (tempo na categoria), **History with them** (histórico com eles), **A name in the paddock** (nome no paddock), **Sharing their flag** (mesma bandeira), **Being young** (ser jovem) e **Money you bring** (dinheiro que você traz). Só aparecem os quatro que mais pesam para aquela equipe em particular. Onde a sua barra sólida fica curta diante de uma barra fraca comprida está exatamente o motivo pelo qual aquela equipe vai contratar outro.

**TEAM SHORTLIST**, logo abaixo, nomeia os pilotos com quem você está disputando, com **{n} candidates**.

### Por que você pode se candidatar a uma vaga com xis vermelho

Porque a exigência não é conferida agora. Ela é conferida na semana de decisão.

O **Apply** continua disponível numa vaga cuja barra você não alcança, e isso é de propósito. Uma vaga acima de você é para ser um alvo da temporada, não uma porta trancada: corra bem daqui até a semana de decisão, puxe o seu rating para além daquele número e você o alcança a tempo de ser julgado por ele. É também por isso que o painel imprime o seu número ao lado da barra, em vez de só a exigência: transforma um dado que você teria de ir procurar numa distância que você pode encurtar.

Fique aquém quando a semana chegar e aquela vaga recusa você, por melhor que você se compare aos outros candidatos. Alcançar a barra também não basta sozinho: você ainda precisa sair na frente da lista de candidatos. Os dois, ou nada.

Essa disputa só existe acima do seu próprio nível. Uma vaga cujo **TIER {n}** esteja no nível de **Tree** ou abaixo dele não é disputada — não há ninguém a ser batido por ela, e se você se candidatou, a semana de decisão simplesmente a entrega a você. É por isso que uma temporada em que tudo o que era ambicioso foi para outro ainda assim termina com algo assinado.

Um cuidado com o número em si. A cifra de quatro dígitos no canto superior direito do app está rotulada como **REP**, mas é o seu **Rating** — o mesmo número que este painel compara com a barra. Não são os seus pontos de reputação, que são o número bem menor embaixo de **REPUTATION**, na lista de ofertas. O rótulo do canto está no lugar errado e vai ser corrigido. Até lá, o canto e esta barra estão na mesma escala, e é essa a comparação a fazer.

### A parte de baixo do painel

**CONDITIONS ON THE TABLE** só aparece depois que uma vaga foi de fato oferecida a você, e são três células: **ON SIGNING**, que mostra **—** porque vaga de janela não tem bônus de assinatura; **PER RACE**, com o dinheiro; e **COMMITMENT**, que é **1 season**.

O botão embaixo é aquele que couber: **Apply**, ou **Sign** numa vaga já oferecida, ou a linha **You are in the fight for this seat** se você já se candidatou, ou **✓ Seat signed** depois de assinada.

## MY CONTRACTS

Uma carta por contrato ativo. Os anos aparecem grandes no canto — **{from}–{until}** — com **{n} season(s) left** embaixo, e os dois ficam dourados na temporada final.

**AGREED OBJECTIVE** diz o que a equipe quer: **Finish P{pos} or better**, ou **No objective agreed** num acordo que não define alvo. Ao lado, quando há uma tabela de campeonato para ler, a sua posição atual aparece em corpo grande com **asks P{pos}** ao lado e um selo de veredito: **ON TARGET** em verde ou **AT RISK** em vermelho. As duas metades são necessárias para o veredito, então uma categoria em que você ainda não correu neste ano mostra o objetivo e nenhum julgamento — o que não é a mesma coisa que ouvir que você vai bem.

**₡ {n} per race** é o que a vaga paga a você.

Onde a equipe roda dois carros, **TEAMMATE** nomeia o outro piloto e acrescenta duas leituras. **you lead, P{pos}** ou **ahead of you, P{pos}** é a ordem no campeonato hoje. **{w}-{l} against him** é a contagem corrida de corridas em que você terminou à frente dele contra as em que ele terminou à frente de você. Mesmo carro, mesma equipe: é a única comparação para a qual um resultado ruim não tem desculpa.

**Walking out costs ₡ {n}** já está na carta antes de você encostar em nada. **Terminate contract** não quebra nada sozinho — abre um segundo passo que diz o preço primeiro: *Pay ₡ {n}. {team} won't forgive you, and your image with sponsors takes the hit. You lose the seat and there is no going back.* — você paga ₡ {n}, a equipe não perdoa, a sua imagem com os patrocinadores leva o baque, você perde a vaga e não há volta. Só o **Terminate** desse segundo passo executa; **Cancel** desiste. Se a resposta voltar como **That contract was already gone.**, o acordo já tinha acabado sozinho — a temporada fechou, ou você faltou a rodadas demais do contrato — e nada foi cobrado.

Sem nenhum acordo, a aba diz **You are not under contract with anyone.**

## A sua própria vaga também passa pela janela

Na última temporada de um contrato, a vaga em que você está sentado aparece **IN PLAY** como a de qualquer outro. Não há **Apply** nela. Você já está ali.

Ela não é julgada pela lista de candidatos. É julgada pelo **AGREED OBJECTIVE**, o alvo que está na sua carta em **MY CONTRACTS**. Termine naquela posição ou acima e a semana de decisão vira a vaga para **OFFERED** — é a sua renovação, esperando o **Sign**. Termine atrás disso e a vaga vai para **TURNED DOWN**, com **taken by {name}**, o piloto que eles preferiram. Num acordo que diz **No objective agreed**, eles julgam você pela colocação na tabela.

Rodadas do contrato em que você faltou também pesam contra aqui, além de onde você terminou. Um alvo atingido faltando a metade do calendário não é uma temporada que se renova.

## A semana de decisão

Na semana em que o selo fica dourado, a tela se divide em duas.

**ON THE TABLE** é o que você pode assinar, cada linha com a equipe, a categoria, o dinheiro por corrida e um botão **Sign** que vira **SIGNED**. Acima: **You may sign more than one — your calendar, your money and exclusivity are the limits.** Não é escolha única, e assinar uma não remove as outras.

**GONE** é o que escapou, cada linha com **taken by {name}** — o piloto que ficou com ela. Se alguma das colunas estiver vazia, ela diz: **Nothing offered to you this time.** e **Nothing slipped away.**

Se o **Sign** recusar, o motivo aparece em vermelho embaixo daquela linha, e cada um se resolve de um jeito:

- **You already race in that series.** — essa é a sua própria vaga, e você já está assinado ali para aquela temporada.
- **Your current team demands exclusivity.** — o acordo que você tem bloqueia um segundo para aquela temporada.
- **You cannot cover the buy-in.** — créditos insuficientes.
- **That seat is not on the table.** — ela não está mais na coluna das oferecidas.
- **Could not sign.** — todo o resto. Os três casos comuns: a oferta perdeu o prazo; a categoria exige uma superlicença que você não conquistou; ou uma equipe diferente, numa categoria em que o seu contrato atual já cobre aquela temporada, está oferecendo uma vaga a você. Esse último caso significaria rasgar o acordo que você tem, e este botão não faz isso pelas suas costas. Use **Terminate contract** em **MY CONTRACTS** primeiro e depois assine.

Uma vaga oferecida não espera para sempre. Ela dura quatro semanas a partir do início da semana de decisão e nunca sobrevive ao seu período de transferências, o que vier primeiro. Deixe uma sem assinar além disso e ela vai para o piloto que estava atrás de você naquela lista de candidatos, que assume a vaga de verdade.

## Quando a janela fecha sem nada

A tela diz isso no topo, em vez de mostrar uma aba vazia: **NO SEAT FOR NEXT SEASON**, e embaixo, *The window closed and nothing came through. You will rent a car and race the season at your own cost — no salary, worse machinery. Finish well and they will be looking again in September.* — a janela fechou e nada saiu; você vai alugar um carro e correr a temporada por conta própria, sem salário e com material pior; termine bem e em setembro eles voltam a olhar.

É um piso, não um fim. Você corre, ninguém paga você, e no setembro seguinte as equipes olham de novo.

Isso só aparece depois que a semana de decisão passou, nada ficou em **OFFERED** para você assinar, e nenhum contrato seu alcança a temporada que vem. Perder cinco vagas com um acordo seu ainda em vigor é uma janela ruim, não uma seca, e o aviso não diz nada.

## Depois de assinar

Assinar tira um piloto de verdade de um carro de verdade, e o AMS2 só lê os grids quando inicia. Se o jogo já estava rodando, aparece um aviso: **The grids on track are out of date** — *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups.* — pilotos trocaram de vaga desde que o AMS2 abriu; o jogo só lê os grids ao iniciar, então reinicie para correr contra as novas formações. O aviso traz o botão **Restart AMS2 now**. Corra antes de reiniciar e você corre contra a formação antiga.

## Se algo parecer errado

- **"Apertei Apply só para ver o que acontecia — assinei alguma coisa?"** - não. O **Apply** de uma linha de vaga coloca você na disputa e nada mais; nenhum dinheiro se move e nenhum contrato existe até você apertar **Sign** na semana de decisão. Os botões que assinam mesmo são o **Sign** e o **APPLY** ou **ACCEPT CONTRACT** no fim de uma oferta em **OPPORTUNITIES**.
- **"A vaga pede mais rating do que eu tenho; por que o Apply continua ali?"** - porque a barra é lida na semana de decisão, não hoje. Candidatar-se abaixo dela é um alvo de temporada. Se você ainda estiver aquém quando a semana chegar, aquela vaga recusa você.
- **"Apertei Apply e a linha não mudou"** - a vaga está mais de um degrau acima do seu nível de carreira, ou a categoria dela exige uma superlicença que você não conquistou. Confira **Tree** e **Profile**.
- **"O canto diz REP e o painel da vaga compara outra coisa"** - ele compara a mesma coisa. O número do canto é o seu Rating, apesar do rótulo **REP**, que está errado e vai ser corrigido. Pontos de reputação são o número pequeno embaixo de **REPUTATION**, na lista de ofertas.
- **"Uma equipe perguntou por mim e depois a vaga foi para outro"** - **THEY ASKED ABOUT YOU** é um convite, não uma candidatura. Uma vaga em que você nunca se candidatou não é julgada para você de forma alguma.
- **"A aba THE PADDOCK parece vazia"** - se ela diz **No seats in play — the window opens later in the year**, é a fase **SEASON** e ainda não há nada em jogo. Já **No seats in play right now.** quer dizer que a janela está aberta mas não abriu nada perto de você neste ano. De um jeito ou de outro, o mundo lá embaixo continua ali para navegar.
- **"A vaga da minha própria equipe está na lista e não tem Apply nela"** - é a sua renovação. Na última temporada do contrato, a sua vaga passa pela janela como qualquer outra, e a semana de decisão a julga pelo seu **AGREED OBJECTIVE** em vez de por uma lista de candidatos.
- **"Uma categoria que eu quero não aparece na janela"** - categorias de época nunca abrem janela; essas você corre como [Memories](PT-Memories). Também não abrem as categorias cujos carros ou pistas você não instalou, nem as muito abaixo de onde você chegou. Veja [DLC e conteúdo que falta](PT-DLC-And-Missing-Content).
- **"A carta do meu contrato mostra um objetivo, mas nem ON TARGET nem AT RISK"** - ainda não há tabela de campeonato daquela categoria neste ano. Corra uma rodada nela e o veredito aparece.
- **"Não tem linha TEAMMATE no meu contrato"** - a sua equipe roda um carro só naquela categoria. Fora das categorias grandes, isso é normal.
- **"Assinei e os pilotos em pista são os antigos"** - reinicie o AMS2. Ele lê os grids só quando inicia.
- **"Nada em ON THE TABLE e nada em GONE"** - você não se candidatou a nada nesta janela. As vagas que você não disputou são preenchidas sem você.

## Veja também

- [O mercado de pilotos](PT-The-Driver-Market)
- [A tela **Market**](PT-Market)
- [As ofertas](PT-Offers)
- [Contratos](PT-Contracts)
- [Negociar](PT-Negotiating)
- [A virada de temporada](PT-Season-Rollover)
- [O relógio e o calendário](PT-The-Clock-And-The-Calendar)
- [A escada e o acesso às séries](PT-The-Ladder-And-Series-Access)
- [Superlicenças](PT-Superlicenses)
- [O mundo vivo](PT-The-Living-World)
- [Profile](PT-Profile)
- [Glossário](PT-Glossary)

---

[English](Paddock) · [Español](ES-Paddock) · **Português** · [Italiano](IT-Paddock) · [Deutsch](DE-Paddock) · [Français](FR-Paddock) · [Русский](RU-Paddock) · [한국어](KO-Paddock)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
