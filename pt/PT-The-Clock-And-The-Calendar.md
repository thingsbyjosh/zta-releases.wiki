# O relógio e o calendário

A sua carreira corre num calendário com datas reais, e a data só anda quando você a faz andar.

## Onde fica a data

**Race** (a aba do calendário) é o calendário. O cabeçalho dela diz **Real series · Calendar** com a linha **Continuous clock · manage your schedule**, e a etiqueta à direita mostra o dia de hoje: dia da semana, data e ano. Clique nessa etiqueta e a lista rola de volta para hoje; a barra de destaque com o rótulo **TODAY** marca o mesmo ponto na lista. O **Hub** (a aba inicial) repete a data ao lado de **Next races**.

As datas são datas reais. Anos bissextos existem, cada etapa cai num dia da semana real, e, quando a temporada vira, cada etapa mantém o seu lugar no mês em vez do número do dia: uma corrida no terceiro domingo de junho continua no terceiro domingo de junho no ano seguinte, mesmo que isso seja outra data.

A lista é agrupada por dia, da mais antiga para a mais recente, com o número do dia e o mês na coluna da esquerda. Os dias passados ficam acima de **TODAY**, apagados. Lá embaixo, depois de um divisor **SEASON {{year}}**, você vê uma prévia das primeiras etapas do ano seguinte, cada uma marcada com **NEXT SEASON**; elas ficam apagadas e não dá para clicar nelas.

## Nada move o relógio além de você

O tempo real não toca na data da sua carreira. Deixe o aplicativo aberto por uma semana e continua sendo o mesmo dia quando você voltar. Duas coisas movem a data: correr e saltar.

Terminar uma etapa move a data para o dia daquela etapa. Se a etapa que você corre está semanas à frente de onde você estava, o relógio pula essas semanas com você, e tudo o que está abaixo sobre corridas perdidas se aplica.

Todo o resto passa pela mesma caixa de diálogo, **Jump forward in time**, acessível por:

| Controle | Onde | Onde para |
|---|---|---|
| **NEXT AVAILABLE** | cabeçalho de **Race**, e **Hub** enquanto você estiver inscrito em algo | A próxima corrida em que você realmente poderia entrar — ou o primeiro dia da semana de decisão, quando esse vem antes |
| **NEXT ENROLLED** | cabeçalho de **Race** | A próxima etapa de uma série em que você já está |
| **GO TO DATE** | cabeçalho de **Race**, depois dos seletores de dia / mês / ano | A primeira corrida na data escolhida ou depois dela |
| **Jump to year {{year}}** | **Race**, quando você rola até perto do fim da lista | A primeira etapa daquela temporada |
| **GO TO NEXT EVENT** | um cartão **SEASON RESULT** | A próxima etapa daquele campeonato |
| **Go to next event of this championship** | **Season end** | A mesma |

O relógio nunca anda para trás. Não existe controle que leve você a ontem, o seletor de ano começa no ano atual e vai até oito anos à frente, e as listas de mês e dia encolhem para você não poder escolher um dia que já passou. Se mesmo assim você conseguir definir um, **GO TO DATE** fica desativado e avisa: *Pick a date in the future, not one that already passed.*

Dois detalhes do **GO TO DATE** fáceis de deixar passar. Escolher uma data, por si só, não faz nada — só o botão abre a caixa de diálogo, então você pode mudar de ideia nos seletores quantas vezes quiser. E a data escolhida é um piso, não um destino: se não houver corrida naquele dia, você para na primeira corrida disponível depois dele. A caixa de diálogo sempre informa o dia em que você vai parar de fato, então leia essa linha em vez de supor.

Onde você para é o começo do fim de semana de corrida, não o dia da prova. Uma etapa de **Karting & Club** deixa você no dia da corrida; um fim de semana **Professional** ou **Works** deixa você dois dias antes. Isso é proposital — você chega a tempo de se inscrever, não na manhã de uma corrida que já perdeu. Um salto sempre move o relógio ao menos um dia e nunca passa do dia da corrida, então um fim de semana que já começou ainda deixa você dentro dele.

## A caixa de diálogo do salto, linha por linha

Ela exige dois cliques de propósito. A primeira tela diz o que o salto custa, e só a segunda move alguma coisa.

A primeira linha é sempre **You'll land on {{weekday}}, {{date}} {{year}}.** Abaixo dela, quando se aplicam:

- **That crosses into a new season.** A troca de ano e tudo o que ela acerta acontece dentro deste salto. Veja [A virada de temporada](PT-Season-Rollover).
- **You will jump over the decision week of {{date}}, when the seats up for grabs are settled. It gets decided without you.** A semana se resolve na data marcada assim mesmo; você simplesmente lê o resultado quando chegar.
- **Races you'll miss**, um bloco vermelho listando cada etapa que você perderia, agrupada por classe, cada uma com a sua série, o seu circuito e a sua data.

Se você não perdesse nada, aparece **Between now and then you're not enrolled in anything. Nothing lost by jumping there.**

**Continue** leva você a **Jump to {{weekday}}, {{date}} {{year}}? This can't be undone.**, e **Confirm jump** é o clique que move o relógio. **Back** volta à primeira tela.

Duas coisas ela pode dizer no lugar disso. **There's no race ahead to jump to right now.** significa que nada foi resolvido — no **NEXT ENROLLED** isso normalmente quer dizer que você não está inscrito em nada, e no **NEXT AVAILABLE**, que não sobrou nem corrida nem semana de decisão à frente. Já **The jump didn't go through. Try again.** é um comando que falhou, não uma regra; aperte o botão de novo.

## Quanto custa uma corrida perdida

O aviso é claro: *These races will count as a no-show. Each one means a DNF in the standings, a hit to your reputation and a contract penalty. Miss enough and you risk losing your seat before the season ends.*

O que acontece por baixo é que a etapa corre sem você. Os pilotos da IA a disputam, a tabela do campeonato recebe os pontos, e você é registrado em último sem pontos, marcado como **DNF**. Aquela etapa se foi; não há como voltar a ela.

O resto depende de haver ou não um contrato por trás daquela vaga. Uma etapa que você tem por contrato também derruba o seu Rating e conta contra a sua temporada com a equipe, e, depois de acumular algumas, o contrato se rasga sozinho — o que custa pontos de reputação e uma multa de rescisão por cima. Uma etapa em que você entrou com dinheiro próprio custa a classificação e nada mais.

Uma palavra desse aviso merece correção, porque é a mesma confusão que o aplicativo faz no canto superior direito. O número que uma ausência move corrida a corrida é o seu **Rating**, o de quatro dígitos. O canto do aplicativo mostra esse número de quatro dígitos sob o rótulo **REP**, e esse rótulo está errado: é o seu Rating, não os seus pontos de reputação. Isso será corrigido. Os seus pontos de reputação são o número pequeno em **Market** (a aba do mercado), sob **REPUTATION**, e a única coisa aqui que os afeta é a quebra de um contrato. O [Glossário](PT-Glossary) traz a separação completa.

## Uma corrida por dia, e o que "dia" significa

Quando um dia tem mais de um cartão, a coluna do dia diz **One race per day**. É exatamente isso, e tem dentes: corra uma e a outra vira **DNF**.

Mas uma etapa não ocupa só o dia da corrida. Ela ocupa o fim de semana dela, e quanto do fim de semana ela toma depende de quão alto a série está na escada — não do tipo de carro. O **Paddock** (a aba do paddock) imprime **TIER {{n}}** em cada série e o **Tree** (a aba da árvore) nomeia os mesmos sete degraus, então é ali que você confere em qual linha um campeonato cai.

| Onde a série está | Dias que ela ocupa |
|---|---|
| **Karting & Club** | Só o dia da corrida |
| De **Grassroots** a **International** | A véspera e o dia da corrida |
| **Professional** e **Works** | O dia da corrida e os dois anteriores |
| Qualquer etapa disputada ao longo de 24 horas | Quase a semana inteira em volta dela, seja qual for o nível |

Então duas corridas em dias diferentes ainda podem colidir, e esse é o motivo mais comum de um conflito aparecer onde você não esperava. A única exceção no sentido contrário: duas etapas no mesmo circuito e no mesmo dia continuam ambas abertas se os horários de largada estiverem suficientemente afastados para você fazer as duas. Circuitos diferentes no mesmo dia nunca funcionam, por mais distantes que sejam os horários — você não pode estar em dois lugares.

Você vê tudo isso de três formas. As etapas que colidem trazem a etiqueta âmbar **Clash**, o cabeçalho as conta em **YOUR COMMITMENTS** como **{{enrolled}} enrolled · {{clashes}} clashes**, e clicar numa etapa em conflito para você com **Schedule conflict**: *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* As suas opções são **Race anyway** ou **Cancel**. Nada se perde até você escolher.

Depois que você corre, as demais etapas daquele dia em outros circuitos passam a **Elsewhere** pelo resto do dia. Elas não voltam: mova o relógio e elas simplesmente ficam para trás. Uma segunda etapa no **mesmo** circuito continua acessível se o horário de largada dela deixar espaço depois daquela que você correu.

As etapas históricas ficam fora de tudo isso. Elas trazem **Free time · no clock**: não movem a data, nunca colidem com nada e nada colide com elas, então uma etapa histórica pode ficar no mesmo fim de semana de uma real sem custar nada a você. Veja [Memories](PT-Memories).

## Contratos e o seu calendário

Assinar inscreve você na temporada inteira daquela série, com a taxa de inscrição coberta pela equipe. Toda etapa dela aparece no seu calendário marcada como **Enrolled**, e cada uma delas passa a ser uma corrida em que esperam a sua presença.

Qual temporada, porém, é a parte que pega as pessoas. O **Paddock** diz isso no cabeçalho: **Signing for {{year}}**. Assine durante a janela de transferências e esse ano é o seguinte, então nada cai no seu calendário no dia da assinatura — as etapas chegam quando o relógio cruza 31 de dezembro. Só um acordo para a temporada em que você já está inscreve você na hora.

Uma oferta cuja temporada se sobrepõe a uma temporada em que você já está traz a etiqueta ⚠ **Calendar conflict**, e passar o mouse por ela lista quais: **Clashes with: {{list}}**. Ela lê a temporada inteira, e não só a próxima etapa, então uma colisão que só acontece em agosto já é sinalizada em fevereiro. Ela é desenhada em **Market**, não numa ficha de vaga no **Paddock**, e só fica oculta em ofertas que você já recusou — uma oferta em cortejo ou travada por Rating continua mostrando a etiqueta, apenas apagada junto com o resto do cartão.

A etiqueta tem um ponto cego, e é justamente o que importa. Ela pesa a oferta contra as etapas que **restam neste ano**. Assine em setembro e a maior parte da temporada já ficou para trás; assine na semana de decisão e quase não sobra nada com que colidir, e o acordo é para o ano seguinte de qualquer forma. Então uma oferta assinada na janela pode vir limpa e ainda assim entregar a você uma agenda cheia de conflitos em março. Antes de assinar na janela, abra cada série em **Championships** (a aba de campeonatos) e compare as datas das etapas listadas em **THE SEASON**.

Nada limita quantos contratos você tem, a não ser que um deles seja exclusivo. Quatro contratos são quatro calendários completos sobrepostos, e nenhuma caixa de diálogo vai impedir você de montá-los um a um — cada assinatura só confere as temporadas que você já tinha. Se a agenda ficar impossível depois do quarto, essa é a agenda que você montou; a saída é uma temporada de abandonos ou rasgar alguma coisa.

E rasgar alguma coisa não limpa a agenda. Quebrar um contrato tira a vaga, o salário e a equipe, e cobra a multa de rescisão e o dano de reputação — mas a inscrição fica. Aquelas etapas continuam aparecendo como **Enrolled** pelo resto da temporada, e faltar a elas continua gravando um **DNF** na classificação daquele campeonato. O que elas deixam de fazer é prejudicar o seu Rating ou custar uma vaga que você já não tem.

Quem limpa isso é a troca de ano. Na virada, só as séries contratadas com temporada ainda por correr voltam inscritas, com a inscrição coberta. Tudo o que você corria com dinheiro próprio começa o ano fora do seu calendário, e você entra de novo entrando numa corrida.

## Pré-temporada e as datas do mercado

A régua de dias carrega as datas próprias do mercado, porque são dias em que você pode precisar estar presente mesmo sem corrida neles.

1º de setembro ganha uma linha única marcada **Paddock open**: a janela de transferências está aberta a partir daquele dia. A janela em si não é desenhada dia a dia — três meses e meio de linhas vazias enterrariam o calendário —, então aquela linha é tudo o que você tem sobre ela.

A semana de decisão é desenhada dia a dia, porque são os dias que definem a sua próxima temporada. Ela começa em 15 de dezembro, e todos os dias dali até o fim do ano trazem **Teams are deciding**. Lê-la como "uma semana" é o que confunde: ela não para depois de sete dias, vai até 31 de dezembro.

A sua primeira temporada roda um ciclo comprimido próprio antes disso. A janela está aberta desde o primeiro dia, então 1º de janeiro traz **Paddock open**, e uma semana de decisão de sete dias corre a partir de 15 de fevereiro. Essa, sim, fecha depois de sete dias, e as marcas normais de 1º de setembro e 15 de dezembro continuam lá, mais tarde no mesmo ano.

O **NEXT AVAILABLE** trata o primeiro dia de uma semana de decisão como destino por direito próprio, então, se ele vier antes da próxima corrida em que você pode entrar, é ali que o salto para. Sem uma vaga, essa é a única data do ano em que vale a pena estar presente, e é isso que impede o salto de passar voando por cima dela até janeiro.

As ofertas envelhecem enquanto o relógio anda, e um salto envelhece todas de uma vez. Um cartão de oferta diz **Expires in {{n}} wk** e a correspondência dela diz **{{n}} weeks to reply**; passado isso, ela vira **Offer expired**, com o motivo explicitado — *The time to reply ran out, so this seat is no longer yours to take*, ou *This offer belongs to a transfer window that has already closed*. Saltar quatro meses à frente para alcançar uma corrida também é saltar por cima de todas as ofertas abertas na sua mesa. Veja [O mercado de pilotos](PT-The-Driver-Market) e [Paddock](PT-Paddock).

Cruzar 31 de dezembro sempre executa a virada de temporada, na hora, uma vez por ano cruzado. Não há como avançar além dela e acertar as contas depois. Veja [A virada de temporada](PT-Season-Rollover).

## Eventos especiais correm em outro relógio

O relógio da carreira é seu. Os **Special events** correm no tempo do mundo real, vindo dos nossos servidores, e é por isso que os cartões deles contam em dias reais — **STARTS IN {{count}} DAYS**, **LIVE · {{count}} DAYS**, **FINISHED** — e por isso que avançar a sua carreira em seis meses não abre nem fecha nenhum deles. Como a janela vem do servidor e não da sua máquina, um relógio de PC errado também não abre um evento cedo nem o fecha tarde, e a contagem segue correta enquanto você joga offline. Veja [Eventos especiais](PT-Special-Events).

## Se algo parecer errado

- **"Cancelei meu contrato e as corridas continuam no meu calendário"** - é assim que funciona. Quebrar um contrato remove a vaga, não a inscrição; aquelas etapas ficam como **Enrolled** até o ano virar. Faltar a elas ainda coloca um **DNF** na classificação, embora já não toque no seu Rating.
- **"O mercado nunca me avisou que meu calendário ia colidir"** - a etiqueta ⚠ **Calendar conflict** pesa a oferta contra as corridas que restam neste ano, e um acordo assinado na janela de transferências é para o ano seguinte. Em setembro e dezembro quase não sobra nada com que colidir, então a etiqueta fica calada e os conflitos aparecem em março. Compare as datas das etapas em **THE SEASON**, dentro de **Championships**, antes de assinar.
- **"Levei um DNF numa corrida em que nunca entrei"** - você estava inscrito nela. Um contrato inscreve você na temporada inteira daquela série, e a inscrição sobrevive ao contrato.
- **"Assinei e nada apareceu no meu calendário"** - confira o **Signing for {{year}}** no cabeçalho do **Paddock**. Um acordo feito na janela é para a próxima temporada; as etapas dele chegam quando o relógio cruza 31 de dezembro.
- **"Duas corridas no mesmo dia e uma virou DNF"** - uma corrida por dia, e uma etapa ocupa o fim de semana inteiro, não só a data dela. A caixa **Schedule conflict** nomeou a corrida que você estava abrindo mão antes de você confirmar.
- **"Essas duas estão a dias de distância e o aplicativo ainda chama de conflito"** - quanto mais alto a série está na escada, mais do fim de semana ela toma. Uma etapa **Professional** ou **Works** ocupa o dia da corrida e os dois anteriores, e uma etapa disputada ao longo de 24 horas ocupa quase a semana toda.
- **"Assinei quatro acordos e agora todo fim de semana é conflito"** - nada limita quantos contratos você tem, a não ser que um seja exclusivo, e cada assinatura só confere as temporadas que você já tinha. Compare os calendários por conta própria antes de assinar o próximo.
- **"A semana de decisão continua rolando e já é quase janeiro"** - a de dezembro vai de 15 de dezembro até o fim do ano, não sete dias. Só a semana de 15 de fevereiro da sua primeira temporada fecha depois de sete.
- **"Saltei para a próxima corrida e voltei sem vaga"** - a lista **Races you'll miss** na primeira tela do salto é o que aquele salto custa. Etapas contratadas perdidas em número suficiente encerram o contrato sozinhas.
- **"Escolhi uma data e não aconteceu nada"** - os seletores não saltam. Quem salta é o **GO TO DATE**, e ele fica desativado até a data estar completa e no futuro.
- **"O GO TO DATE me colocou em outro lugar"** - a data é um piso. Sem corrida nela, você para na primeira corrida depois dela, e a caixa de diálogo nomeia esse dia antes de você confirmar.
- **"O NEXT ENROLLED diz que não há corrida à frente"** - você não tem nenhuma inscrição com etapa por vir. Use o **NEXT AVAILABLE**, que olha tudo em que você poderia entrar.
- **"Meu campeonato desapareceu em 1º de janeiro"** - só séries contratadas com temporada restante atravessam a virada. Uma série em que você entrava com dinheiro próprio começa o ano fora do seu calendário; entre numa corrida dela e você está de volta.
- **"O evento diz três dias restantes mas minha carreira está em agosto"** - os eventos especiais correm em tempo real, não em tempo de carreira. A data da sua carreira não tem efeito sobre as janelas deles.

## Veja também

- [Race](PT-Race)
- [O Hub](PT-Hub)
- [Contratos](PT-Contracts)
- [O mercado de pilotos](PT-The-Driver-Market)
- [Paddock](PT-Paddock)
- [A virada de temporada](PT-Season-Rollover)
- [Championships](PT-Championships)
- [Memories](PT-Memories)
- [Eventos especiais](PT-Special-Events)
- [Glossário](PT-Glossary)

---

[English](The-Clock-And-The-Calendar) · [Español](ES-The-Clock-And-The-Calendar) · **Português** · [Italiano](IT-The-Clock-And-The-Calendar) · [Deutsch](DE-The-Clock-And-The-Calendar) · [Français](FR-The-Clock-And-The-Calendar) · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
