# Rivais e grids

Quem se alinha com você, quantos são, com que velocidade andam e como correm.

## O grid é escrito antes de o jogo abrir

Cada classe que a carreira roda tem o seu próprio pelotão de pilotos com nome e sobrenome. O app escreve esses pelotões em `UserData\CustomAIDrivers`, dentro da sua pasta do Automobilista 2, toda vez que você aperta **Play**, um instante antes de a Steam abrir o jogo.

O Automobilista 2 lê essa pasta uma única vez, enquanto carrega, e nunca mais olha para ela. Quase tudo nesta página decorre desse fato. Uma contratação, uma aposentadoria, um novo limite de carros ou a troca para outro perfil de carreira só chegam à pista no lançamento seguinte, e não na corrida seguinte.

Quando o app percebe que os pelotões que estão na pista ficaram para trás, ele avisa na barra superior: **The grids on track are out of date** — os pilotos trocaram de assento desde que o AMS2 abriu, e como o jogo só lê os grids ao iniciar, é preciso reiniciá-lo para correr contra as formações novas — com um botão **Restart AMS2 now**. Ele nunca oferece isso durante uma corrida que você já lançou.

## Quem está lá fora

Três tipos de piloto dividem o grid com você.

**O pelotão real da série.** As pessoas que correram aquele campeonato de verdade, com o nome delas e a bandeira delas. Nas temporadas que vêm com a formação fixada — históricas e modernas — cada piloto mantém também o próprio número de carro e a própria pintura o ano inteiro, então o carro ao seu lado não muda de cor de uma etapa para a outra. Essas formações estão guardadas na ordem em que a temporada real terminou, então, quando um grid precisa ser cortado, quem fica de fora são os pilotos que ficaram mais atrás naquele ano. Os nomes de equipe são os que o Automobilista 2 usa para aqueles carros, não a marca do mundo real.

**O elenco que cresce junto com você.** Uma geração de pilotos inventados começa no kart no mesmo ano que você e sobe até onde o teto de cada um permitir. Alguns chegam ao topo com você; outros empacam nas copas de base e somem. Quatro deles acompanham você de série em série e escrevem para o seu **Inbox** (a caixa de mensagens): Lucia Vega, Kenji Mori, Thiago Rocha e Amara Diallo. Lucia só corre séries modernas, então uma temporada de época não vai colocá-la na sua frente. O talento deles é inato e não cresce com os anos — o que cresce é o tanto que são conhecidos. Eles envelhecem e se aposentam junto com você.

**Pilotos que o mundo inventa.** Assentos esvaziados por aposentadorias e promoções são preenchidos de baixo para cima por estreantes de dezessete a vinte e dois anos. Os nomes deles são recombinados a partir de nomes e sobrenomes reais da mesma nacionalidade de quem já corre naquela série, então uma série brasileira produz estreantes brasileiros, e não um nome qualquer tirado do saco.

Dá para conhecer o elenco inteiro sem abrir nada. O **Paddock** (a tela das equipes e dos assentos) mostra quem dirige onde e até quando, e quais assentos estão livres. **Times** (a tela de tempos) guarda o grid completo e os tempos de volta de todas as corridas que você fez. **Championships** tem a tabela. O **Profile** (o seu perfil) mostra os seus rivais mais próximos com o confronto direto, e o ranking mundial.

## Nomes, bandeiras e números

Cada piloto entra no jogo com um nome e um código de país. O Automobilista 2 descarta sem dizer nada um código que não reconhece, e aí o piloto corre com a bandeira errada. Por isso todo país é conferido antes de um grid ser escrito, e as grafias alternativas mais comuns de um país são traduzidas para o código que o jogo entende.

O rating ao lado do nome de um rival, no **Profile** e no ranking mundial, está na mesma escala que o seu. Uma etiqueta para não confundir enquanto você lê: o canto superior direito mostra **REP** seguido de um número de quatro dígitos, e esse número é o seu Rating, não os seus pontos de reputação. A etiqueta está no lugar errado e vai ser corrigida. Os seus pontos de reputação são o número pequeno em **Market** (o mercado), embaixo de **REPUTATION** — veja o [Glossário](PT-Glossary).

Se em algum momento o app mostrar um código onde deveria estar um nome, esse é um piloto que o mundo inventou para preencher um assento vazio e cujo nome falhou na montagem. Eles só existem a partir da sua segunda temporada, quando começam as aposentadorias, e é por isso que ninguém vê isso na primeira. Vale reportar: veja [Reportando um bug](PT-Reporting-A-Bug).

## Quantos carros

Cada classe roda com o tamanho do campeonato que ela representa, e um número só decide isso: os assentos que a corrida pede e os pilotos escritos no arquivo do grid são sempre a mesma quantidade. Isso importa mais do que parece. Nomes de menos e o jogo preenche o resto do grid com a IA genérica dele. Nomes demais e o jogo escolhe quais dos nossos dirigem, e escolhe diferente a cada etapa, de modo que o campeonato não seria disputado pelas mesmas pessoas a temporada inteira.

Duas coisas cortam esse número para baixo. Uma classe não pode alinhar mais carros do que tem pinturas — não dá para colocar na pista um carro que ninguém pintou — e não pode alinhar mais do que as pessoas disponíveis para sentar neles, então uma classe cujo campeonato é enorme ainda assim pode correr com um pelotão menor.

A tela de pré-corrida entrega a resposta antes de você ir para a pista: **Grid** e o número, na mesma linha do nome da pista. Cada cartão de corrida em **Race** (o calendário) também traz esse número.

**Settings** → **Performance** → **Most cars on track** é seu, e é um ajuste sobre o seu PC, não sobre corrida: **No limit**, 32, 24, 20 ou 16. Grids maiores são cortados até esse número; os menores ficam como estão, e um fim de semana multiclasse divide o limite entre as classes dele. Vale a partir do próximo lançamento — depois de mudar, a observação fica âmbar e diz isso, e pede que você reinicie o jogo se ele estiver aberto agora.

Um fim de semana multiclasse conta como um evento só, não como vários campeonatos empilhados: o total é do evento, dividido por igual entre as classes presentes, e a classe que consegue alinhar menos carros limita a fatia de todo mundo. Com um punhado de assentos por classe num evento de quatro classes, nem todo titular corre todas as provas. Isso é o endurance.

Um assento do grid é seu. Quando você assina com uma equipe, você fica com um dos carros dela, então o piloto que estava naquele carro para de correr com ele: a sua pintura é trocada por uma livre, o que mantém o pelotão cheio. Se não houver nenhuma livre, fica como estava, porque um espaço vazio é preenchido por um carro de IA genérica, e isso é pior.

## Com que velocidade eles andam

Duas coisas separadas decidem o formato de um pelotão. A classe decide a largura dele; os pilotos decidem a ordem lá dentro.

Toda classe tem o seu próprio espalhamento — o quanto o último carro é mais lento por volta que o primeiro. Uma escola monomarca de iniciantes chega esticada; um pelotão profissional chega colado. O grid é distribuído dentro dessa janela por posição: o ás no topo, o meio do pelotão no ponto médio real da classe, o retardatário no piso da classe. O estado do seu mundo decide quem fica onde, nunca o quanto o pelotão fica lento, então um grid de iniciantes entrega a mesma briga num save de cinco temporadas e no primeiro dia.

O carro também conta, e o carro é da equipe, não do piloto. Os dois carros de uma equipe levam exatamente o mesmo material, então não existe isso de o seu companheiro de equipe ficar com o melhor, e um piloto mediano em material forte termina na frente de um melhor em material fraco. Numa monomarca — Carrera Cup, os Caterham, a ARC Camaro — essa diferença é zero por definição: os carros são idênticos e só o piloto os separa. Numa era de construtores livres o espalhamento é enorme, e carros bons e ruins dividem o mesmo grid. A confiabilidade anda no mesmo eixo, então a frequência com que você vê um abandono depende do que o pelotão está dirigindo.

Por cima de tudo isso está o número da dificuldade, e é ele que move tudo de uma vez: aumente e o pelotão inteiro fica mais rápido e mais junto; diminua e o mesmo grid se abre. Esse número mora em **Settings** → **Difficulty** — veja [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI).

## Como eles correm

Os rivais não são um piloto só copiado grid abaixo. Cada um carrega a própria agressividade, defesa, regularidade, taxa de erros, largada, ritmo na chuva, cuidado com o pneu, meta de combustível e a volta em que troca para pneu de chuva. Esse último par é o que impede o pelotão inteiro de parar na mesma volta e de calçar pneu de chuva na mesma volta.

**Settings** → **AI aggression** — o quanto os rivais atacam e defendem — oferece **Auto**, **Low**, **Medium**, **High** e **Max**, e a própria observação dele diz que o **Auto** acompanha a fase da sua carreira, ou seja, quanto mais alto você sobe, mais duro fica o jogo; que um valor fixo vale para todas as corridas; e que as provas de acesso rodam sempre no máximo.

Vale entender o que esse controle faz, porque ele pega muita gente de surpresa. Ele é a agressividade global do jogo, e o jogo a usa para remapear a agressividade que cada piloto carrega — não para desligar o ataque. Acima de **Medium** o remapeamento achata todo mundo: no **Max** todos os rivais acabam igualmente agressivos e o caráter escrito no grid deixa de existir. O **Medium** é o único ajuste que preserva a faixa inteira, e é por isso que o **Auto** nunca passa dele.

Por baixo disso, nenhum rival é escrito com agressividade zero, e isso é de propósito. Um pelotão que nunca ataca é um cortejo, e ataque tímido combinado com defesa teimosa é exatamente a mistura que torna uma corrida impossível de ultrapassar. Então o **Low** compra um grid mais calmo, não um grid passivo, e alguém ainda vai aparecer por dentro.

Os mergulhos também nascem dos erros, que são um controle à parte e um controle que o app ajusta por você: no máximo nas categorias de base, um degrau abaixo no nível de elite. Isso é deliberado — um rival que nunca trava roda não está correndo. O que você ajusta nos menus do próprio Automobilista 2 não sobrevive, porque a corrida é remontada no lançamento. Se você prefere manter os seus números, ponha a linha **AI difficulty** de **Settings** → **Race setup** → **Auto or Inherited** em **Inherited**: no **Auto**, habilidade, agressividade e erros vêm dos seus ajustes de **Difficulty**; no **Inherited**, vale a força de IA que você definiu no jogo. As provas de acesso continuam forçando a IA no máximo de qualquer jeito.

A bandeira azul acompanha o tipo de carro. Monopostos abrem para um carro que vem tomar uma volta antes do que os carros fechados abrem. Num fim de semana multiclasse a classe mais lenta não abre: ela mantém a linha dela. Com a classe rápida chegando sem parar, uma classe mais lenta que saltasse para o lado a cada vez terminaria sozinha na brita.

## Combustível, pneus e paradas para a IA

A IA vive sob os mesmos multiplicadores de desgaste e consumo que você. **Settings** → **Race setup** tem o **Auto race multipliers** — escalar desgaste de pneu e consumo de combustível conforme a duração de cada corrida. Ele sobe **Tyre wear** e **Fuel usage** nas corridas mais curtas para que a estratégia continue significando alguma coisa, e devolve o seu ajuste global depois de cada corrida.

O reabastecimento só é proibido onde o regulamento real o proibia. O motivo é direto: proibir o reabastecimento é uma regra dura que amarra a IA também, e um rival que fica sem combustível simplesmente para na pista. Em todo o resto ele é permitido, o que não obriga ninguém a parar — um sprint sem parada obrigatória continua sendo um sprint em que ninguém entra nos boxes. Se há parada obrigatória, quantos pneus precisam ser trocados e qual é o limite de velocidade nos boxes vem da série e do formato da etapa: uma etapa de endurance sempre acrescenta a parada e permite reabastecer, e um sprint tira a parada obrigatória. A tela de pré-corrida lista o que vale antes de você ir para a pista — veja [Clima e formato de corrida](PT-Weather-And-Race-Format).

## Os seus próprios arquivos de Custom AI

Se você já tinha arquivos em `UserData\CustomAIDrivers`, o app não os destrói. Na primeira vez que ele mexe em um espaço, ele põe o seu arquivo de lado e o guarda; daí em diante ele só sobrescreve os arquivos dele mesmo. Um espaço que estava vazio é marcado como nosso, então um arquivo que nós escrevemos nunca pode acabar se passando pelo seu original. Se o backup não puder ser feito, nada é escrito para aquela classe — uma classe sem o nosso grid é melhor do que você sem o seu arquivo.

O **Restore originals** desfaz tudo isso. Ele fica no rodapé da tela **Play**, ao lado da chave **Low RAM (experimental)**. Passe o mouse e a dica diz exatamente o que ele faz: o mod de carreira escreve os grids de IA dele em UserData\CustomAIDrivers, guardando qualquer arquivo que você já tivesse; isto devolve os seus originais e remove os arquivos do mod. Feche o AMS2 antes; o mod vai reescrever os grids dele na próxima vez que você jogar.

São dois cliques: o botão e depois o **Confirm restore**. O Automobilista 2 precisa estar fechado. Com o jogo rodando você recebe o aviso de fechar o Automobilista 2 primeiro, porque os arquivos estão em uso enquanto o jogo roda, e nada é tocado; e se o app não conseguir saber se o jogo está aberto, ele recusa do mesmo jeito em vez de chutar. Quando funciona, ele informa quantos arquivos seus voltaram e quantos dos nossos foram removidos.

Duas coisas sobre ele surpreendem as pessoas. A restauração vale até o próximo lançamento: apertar **Play** escreve os grids outra vez, porque é isso que significa montar a sua corrida. E ele só toca nos espaços que levam a nossa marca — um arquivo naquela pasta que nós nunca escrevemos nunca é apagado. Para se livrar dos grids de vez, desinstale: veja [Atualizar e desinstalar](PT-Updating-And-Uninstalling).

Um pacote de pinturas que também traz pilotos de IA é tratado da mesma maneira. Instale-o pelo **Skins** e só as pinturas entram: o pacote também traz pilotos de IA, mas só as pinturas são instaladas, porque quem cuida dos pilotos é a sua carreira.

## Quando o jogo joga o grid fora em silêncio

O Automobilista 2 amarra cada piloto a um carro pelo nome da pintura. Se esse nome não bate com uma pintura de fato instalada, o jogo descarta a entrada inteira daquele carro e coloca um piloto dele lá dentro, com habilidades padrão. Não há erro nem aviso: a corrida roda, e tudo o que você percebe é que a IA está estranha.

Há duas causas, e elas pedem soluções diferentes.

| O que aconteceu | O que fazer |
|---|---|
| Um pacote de pinturas renomeou as pinturas para as quais o grid aponta | Remova ou desative o pacote, lance de novo pelo app e reinicie o Automobilista 2 |
| A pista roda com outro kit aerodinâmico, então a classe tem outro nome | O grid é escrito para todas as variantes aerodinâmicas que conhecemos; se ainda assim acontecer, reporte o nome da classe para que a variante seja acrescentada |

A segunda é a razão de circuitos de baixo downforce como Monza e Le Mans, e os ovais, terem rodado com pelotão genérico no passado: o carro troca de carenagem, o jogo procura o grid com esse outro nome e, não achando nada, cai de volta nos pilotos dele.

O mod confere o grid real contra o que escreveu, na pista, em toda corrida. Ele precisa de pelo menos quatro carros que consiga julgar — o seu e o safety car não contam — e só reclama quando menos da metade deles é nosso, então um grid curto ou um genérico perdido não vai assustar você. Quando ele reclama, escreve no registro de suporte qual das duas causas é, os nomes dos pilotos intrusos e a solução. **Settings** → **Support** → **Activity log** tem o botão **View log**, que abre a pasta dos registros.

## Se alguma coisa parecer errada

- **“O mesmo piloto aparece duas vezes no grid”** - numa classe de carreira cada pessoa aparece uma vez, e num fim de semana multiclasse quem já corre numa classe mais rápida fica de fora da mais lenta. A classificação pontua um piloto uma vez por etapa, pelo melhor resultado dele, por mais vezes que um grid o liste. Uma classe que a carreira nunca roda não tem um pelotão de campeonato por trás: o grid dela repete um elenco curto pelas pinturas e acrescenta um número para manter os nomes únicos, e é daí que vem uma repetição com número no fim.
- **“Os nomes na corrida não são os que o app mostra”** - o jogo está correndo com o grid que leu quando abriu. Reinicie o Automobilista 2 pelo app. Se os nomes na pista forem os pilotos do próprio jogo, e não os nossos, o grid foi descartado: veja a tabela acima.
- **“Um rival aparece como um código em vez de um nome”** - é um piloto que o mundo inventou para preencher um assento que uma aposentadoria deixou aberto, então ele surge a partir da sua segunda temporada. O nome dele falhou na montagem. Reporte com a temporada e a série.
- **“O app anunciou um grid e apareceu outro”** - confira, nesta ordem: se o jogo foi reiniciado desde a sua última contratação, se o **Most cars on track** foi alterado desde o último lançamento, e se a classe é uma daquelas em que o jogo trocou os nossos pilotos pelos dele.
- **“A agressividade está em Low e eles continuam me dando dive bomb”** - o **Low** remapeia o quanto o pelotão ataca; ele não desliga o ataque, e nenhum rival é escrito passivo. Os erros são um controle à parte, e são mais altos nas categorias de base de propósito. Para usar os seus próprios números, ponha a linha **AI difficulty** de **Settings** → **Race setup** → **Auto or Inherited** em **Inherited**.
- **“Todos os rivais atacam do mesmo jeito”** - o **AI aggression** está em **High** ou **Max**. O jogo achata o caráter de cada piloto acima de **Medium**.
- **“O Restore originals não roda”** - o Automobilista 2 precisa estar completamente fechado, e o botão pergunta duas vezes. Se ele disser que o jogo está aberto quando você acha que não está, feche-o pela Steam e tente de novo.
- **“Restaurei os meus arquivos e os grids do mod voltaram”** - apertar **Play** escreve os grids de novo. Essa é a restauração funcionando como foi desenhada; quem remove tudo em definitivo é a desinstalação.
- **“Carros da IA param na pista sem combustível”** - duas coisas fazem isso. Uma proibição de reabastecimento amarra a IA também, e ela só deveria existir em séries em que as regras reais proibiam reabastecer; em qualquer outro lugar, reporte a série. Fora isso, confira o **Fuel Usage** em **Options** → **Gameplay** do próprio Automobilista 2: um multiplicador alto que sobrou de outra sessão esvazia todos os tanques, o seu incluído.
- **“O pelotão inteiro para na mesma volta”** - não deveria. Meta de combustível e troca para pneu de chuva são por piloto. Reporte a classe.

## Veja também

- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [O mundo vivo](PT-The-Living-World)
- [Paddock](PT-Paddock)
- [Race Times](PT-Times)
- [Pinturas e pacotes de skins](PT-Skins-And-Liveries)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [Settings](PT-Settings)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Resolvendo problemas](PT-Troubleshooting)
- [Glossário](PT-Glossary)

---

[English](Rivals-And-Grids) · [Español](ES-Rivals-And-Grids) · **Português** · [Italiano](IT-Rivals-And-Grids) · [Deutsch](DE-Rivals-And-Grids) · [Français](FR-Rivals-And-Grids) · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
