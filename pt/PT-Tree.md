# O Tree

A aba **Tree** é o mapa das categorias de carro em que a sua carreira roda, organizadas por disciplina e pelo nível em que cada uma fica. É um mapa, não um menu: nada nele pode ser clicado.

## Como ler a grade

As linhas são as disciplinas, sempre na mesma ordem: **Single-seater** (monopostos), **Touring** (turismo), **GT**, **Endurance**, **Entry** (a base) e **Offroad**. São os mesmos nomes e as mesmas cores do filtro **Discipline** em **Race** (o calendário). **Entry** — karts, Caterham, as monomarcas em que se começa — é a quinta linha de cima para baixo, não a primeira, então procure por ela lá embaixo.

As colunas são os sete níveis de uma carreira, de **L1** a **L7**: **Karting & Club**, **Grassroots**, **Regional**, **National**, **International**, **Professional** e **Works**. O seu nível aparece destacado na cor de acento no cabeçalho da coluna, e todas as colunas depois dele ficam apagadas.

Há células vazias. **Endurance** começa em **L3** e não tem nada antes disso. **Entry** para em **L6** e **Offroad** para em **L5**, então a ponta direita dessas duas linhas fica pelada.

Cada cartão é uma categoria. Ele traz o nome da categoria e uma etiqueta roxa **DLC** quando aquela categoria é conteúdo pago. Alguns cartões também trazem um número pequeno à direita, a contagem de carros daquela categoria. Essa contagem vem do catálogo de jogo que o app monta quando o AMS2 roda, então numa instalação recém-feita nenhum cartão mostra número. De todo modo, é só informativo.

## O seu nível, e a barra acima da grade

A barra diz **Ladder progress** à esquerda e, à direita, algo como **Unlocked to L3 · Regional · Next L4** — o seu nível com o nome dele, e o nível seguinte. No **L7** a metade do **Next** some, porque não existe nada acima. Embaixo, sete segmentos se enchem até onde você chegou.

O seu nível sobe com XP, e nada o faz descer. Correr no seu nível ou acima dele paga o XP que move a barra; espremer uma categoria muito abaixo de você quase não paga nada. O Tree só desenha o resultado — não há nenhum controle nesta tela que mude coisa alguma.

Cartão apagado é todo o significado de "trancado" aqui: ele está num nível acima do seu. Um cartão não carrega nenhum outro requisito, e nenhum cartão diz o que quer.

## Desbloqueado não é a mesma coisa que acessível

Um cartão aceso não é a promessa de que você pode ir correr ali. É em **Race** que aparecem as travas de verdade. Três delas podem barrar uma categoria que o seu nível já abriu:

- **By invitation**, apagado e sem clique. Passando o mouse, você lê que o grid é fechado e que as equipes contratam pelo mercado, então é preciso assinar um contrato para correr ali. Alugar ou comprar o carro por conta própria não faz você entrar, e o **NEXT AVAILABLE** nunca vai levar você a uma dessas etapas enquanto você não tiver contrato naquele campeonato.
- **Requires superlicense**. O campeonato precisa de uma permissão que você ainda não conquistou. Esse selo é clicável e leva você ao **SUPERLICENSE TEST** que a abre.
- **Requires DLC**, com o nome do pacote depois. Você não tem o conteúdo em que aquela etapa roda.

As categorias de herança funcionam ao contrário. Um campeonato anterior a 2000 ignora o seu nível por completo e pede, no lugar, que você seja dono de um dos carros dele — a compra se faz em [Memories](PT-Memories).

Vale separar a trava de DLC da etiqueta no cartão. A etiqueta **DLC** num cartão do Tree quer dizer *esta categoria é conteúdo pago*. Ela nunca confere se você o possui, então continua ali de qualquer jeito. Para saber o que você realmente tem, abra **Settings** → **Content & DLC** → **Manage**: cada pacote aparece como **Detected** (detectado) ou **Not detected** (não detectado).

## Por que Race e o Tree discordam sobre as disciplinas

Porque eles estão etiquetando duas coisas diferentes.

Um cartão no Tree é uma **categoria de carro** — o agrupamento de carros do próprio jogo. Uma linha em **Race** é um **campeonato** — um nome, um calendário, um regulamento e um grid que o mod monta em cima de uma dessas categorias. Uma categoria pode carregar vários campeonatos, e a disciplina é decidida separadamente de cada lado: por categoria no Tree, por campeonato em **Race**.

A maioria bate. Estes são os casos que não batem:

| Cartão no Tree | A linha dele aqui | Os campeonatos que ele roda | A disciplina deles em **Race** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Touring |
| **GTE** | GT | **WEC LMGTE Pro** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Touring |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Touring |
| **Copa Uno** | Entry | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Touring |

A consequência prática está no filtro **Discipline** de **Race**: marque **GT** e as etapas de caminhão não estão lá, porque **Race** as arquiva em **Touring**. Quando os dois discordam, quem decide o que você pode disputar e como aquilo é filtrado é **Race**. A linha do Tree é uma decisão de arquivamento sobre o carro, e não muda mais nada.

Os nomes são diferentes pelo mesmo motivo. Um cartão diz **Stock USA Gen 3**; **Race** e **Championships** chamam os mesmos carros de **NASCAR NextGen**. Um cartão diz **Formula Hybrid Gen 2**; o campeonato é **F1 2019 (Hybrid Gen2)**. Se um campeonato que você disputa não aparece em lugar nenhum do Tree, procure o carro em vez do título.

## Os dois selos do canto

O **LEGACY**, com a linha *Relive your bloodline*, é um espaço reservado. Não há nada por trás dele e ele não responde a cliques.

Ao lado fica um selo chamado **RATING TIER**, com um ponto colorido e um de seis nomes: **Unknown**, **Prospect**, **Known**, **Established**, **Star** e **Legend**. Esses seis nomes são os níveis de reputação — os mesmos da etiqueta ★ no **Hub** e do nome grande de nível em **Market**. Ou seja, o selo acompanha os seus pontos de reputação, diga o que disser a etiqueta.

A barra superior traz a imagem espelhada do mesmo erro. Embaixo do seu nome, o app escreve **REP** e um número de quatro dígitos, e **esse número é o seu Rating, não os seus pontos de reputação**. O Rating é o seu nível esportivo e começa em 1250; a reputação é a sua posição pública, contada em pontos, e começa em 0. Eles se movem por motivos diferentes e não são intercambiáveis. As duas etiquetas estão sobre o número errado, e a do **REP** vai ser corrigida. Até lá, leia o canto como o seu Rating e este selo como o seu nível de reputação. O [Glossário](PT-Glossary) separa os dois números por inteiro.

## Se alguma coisa parecer errada

- **“Race diz que esta série é Touring e o Tree a arquivou em GT”** - essa é a diferença entre categorias e campeonatos, explicada acima. **Race** decide onde você entra e como o filtro **Discipline** se comporta; a linha do Tree não decide nada disso.
- **“Um cartão está apagado e nada me diz por quê”** - ele está num nível acima do seu. É a única coisa que apaga um cartão aqui. Confira a barra em **Unlocked to L{n}** e suba com XP.
- **“Um cartão está aceso mas Race não me deixa começar”** - leia o selo da etapa: **By invitation** exige um contrato assinado com uma equipe, **Requires superlicense** exige a permissão e **Requires DLC** exige o pacote.
- **“O balão do tutorial diz que os cartões trancados mostram o que exigem”** - não mostram. Um cartão apagado não traz texto de requisito, e o requisito é sempre o mesmo, o seu nível.
- **“O balão do tutorial sobre a barra diz que as superlicenças desbloqueiam o próximo degrau”** - não desbloqueiam. Uma superlicença abre um campeonato, não um nível. XP é a única coisa que move o seu nível.
- **“Não encontro em lugar nenhum da grade o campeonato que eu disputo”** - os cartões levam o nome da categoria de carro, não do campeonato. Procure o carro.
- **“Os cartões não mostram os números de carros”** - o app ainda não tem um catálogo de jogo. Abra o AMS2 uma vez com o mod acoplado. Nada nesta tela depende desse número.
- **“Clicar num cartão não faz nada”** - correto, ele não é um link. Entre nas corridas por **Race**, e leia o calendário, as regras e a pontuação de um campeonato em **Championships**.
- **“As últimas colunas estão cortadas à direita”** - a grade tem uma largura mínima. Role para o lado, ou segure Ctrl e aperte a tecla de menos para encolher o app até o **L7** caber. Ctrl e 0 devolve a escala a 100%.
- **“No ladder data yet.”** - a tela não tem uma carreira para ler. Carregue ou crie um perfil de piloto e volte aqui.

## Veja também

- [A escada e o acesso às séries](PT-The-Ladder-And-Series-Access)
- [Race](PT-Race)
- [Championships](PT-Championships)
- [Superlicenças](PT-Superlicenses)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Memories](PT-Memories)
- [Glossário](PT-Glossary)

---

[English](Tree) · [Español](ES-Tree) · **Português** · [Italiano](IT-Tree) · [Deutsch](DE-Tree) · [Français](FR-Tree) · [Русский](RU-Tree) · [한국어](KO-Tree)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
