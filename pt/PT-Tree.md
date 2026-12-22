# O Tree

A aba **Árvore** é o mapa das categorias de carro em que a sua carreira roda, organizadas por disciplina e pelo nível em que cada uma fica. É um mapa, não um menu: nada nele pode ser clicado.

## Como ler a grade

As linhas são as disciplinas, sempre na mesma ordem: **Single-seater** (monopostos), **Touring** (turismo), **GT**, **Endurance**, **Entry** e **Offroad**. São os mesmos nomes e as mesmas cores do filtro **Disciplina** em **Corridas**. **Entry** — karts, Caterham, as monomarcas em que se começa — é a quinta linha de cima para baixo, não a primeira, então procure por ela lá embaixo.

As colunas são os sete níveis de uma carreira, de **L1** a **L7**: **Kart e Clube**, **Base**, **Regional**, **Nacional**, **Internacional**, **Profissional** e **Fábrica**. O seu nível aparece destacado na cor de acento no cabeçalho da coluna, e todas as colunas depois dele ficam apagadas.

Há células vazias. **Endurance** começa em **L3** e não tem nada antes disso. **Entry** para em **L6** e **Offroad** para em **L5**, então a ponta direita dessas duas linhas fica pelada.

Cada cartão é uma categoria. Ele traz o nome da categoria e uma etiqueta roxa **DLC** quando aquela categoria é conteúdo pago. Alguns cartões também trazem um número pequeno à direita, a contagem de carros daquela categoria. Essa contagem vem do catálogo de jogo que o app monta quando o AMS2 roda, então numa instalação recém-feita nenhum cartão mostra número. De todo modo, é só informativo.

## O seu nível, e a barra acima da grade

A barra diz **Progresso na escada** à esquerda e, à direita, algo como **Unlocked to L3 · Regional · Next L4** — o seu nível com o nome dele, e o nível seguinte. No **L7** a metade do **Próximo** some, porque não existe nada acima. Embaixo, sete segmentos se enchem até onde você chegou.

O seu nível sobe com XP, e nada o faz descer. Correr no seu nível ou acima dele paga o XP que move a barra; espremer uma categoria muito abaixo de você quase não paga nada. O Tree só desenha o resultado — não há nenhum controle nesta tela que mude coisa alguma.

Cartão apagado é todo o significado de "trancado" aqui: ele está num nível acima do seu. Um cartão não carrega nenhum outro requisito, e nenhum cartão diz o que quer.

## Desbloqueado não é a mesma coisa que acessível

Um cartão aceso não é a promessa de que você pode ir correr ali. É em **Corridas** que aparecem as travas de verdade. Três delas podem barrar uma categoria que o seu nível já abriu:

- **Por convite**, em cinza e não clicável. Passar o mouse diz que uma equipe precisa te contratar. Alugar ou comprar o carro não te faz entrar, e **PRÓXIMA DISPONÍVEL** nunca te deixa numa dessas etapas até você ter um contrato naquele campeonato.
- **Requer superlicença**. O campeonato precisa de uma permissão que você não conquistou. Esse selo é clicável e te leva ao **TESTE DE SUPERLICENÇA** que o abre.
- **Requer DLC**, com o nome do pacote depois. Você não tem o conteúdo em que a etapa roda.

As categorias de herança funcionam ao contrário. Um campeonato anterior a 2000 ignora o seu nível por completo e pede, no lugar, que você seja dono de um dos carros dele — a compra se faz em [Memories](PT-Memories).

Vale separar a trava de DLC da etiqueta no cartão. A etiqueta **DLC** num cartão do Tree quer dizer *esta categoria é conteúdo pago*. Ela nunca confere se você o possui, então continua ali de qualquer jeito. Para saber o que você realmente tem, abra **Ajustes** → **Conteúdo e DLC** → **Gerenciar**: cada pacote aparece como **Detectado** ou **Não detectado**.

## Por que Race e o Tree discordam sobre as disciplinas

Porque eles estão etiquetando duas coisas diferentes.

Um cartão no Tree é uma **categoria de carro** — o agrupamento de carros do próprio jogo. Uma linha em **Corridas** é um **campeonato** — um nome, um calendário, um regulamento e um grid que o mod monta em cima de uma dessas categorias. Uma categoria pode carregar vários campeonatos, e a disciplina é decidida separadamente de cada lado: por categoria no Tree, por campeonato em **Corridas**.

A maioria bate. Estes são os casos que não batem:

| Cartão no Tree | A linha dele aqui | Os campeonatos que ele roda | A disciplina deles em **Corridas** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Touring |
| **GTE** | GT | **WEC LMGTE Pro 2019** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Touring |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Touring |
| **Copa Uno** | Entry | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Touring |

A consequência prática está no filtro **Disciplina** de **Corridas**: marque **GT** e as etapas de caminhão não estão lá, porque **Corridas** as arquiva em **Touring**. Quando os dois discordam, quem decide o que você pode disputar e como aquilo é filtrado é **Corridas**. A linha do Tree é uma decisão de arquivamento sobre o carro, e não muda mais nada.

Os nomes são diferentes pelo mesmo motivo. Um cartão diz **Stock USA Gen 3**; **Corridas** e **Campeonatos** chamam os mesmos carros de **NASCAR NextGen**. Um cartão diz **Formula Hybrid Gen 2**; o campeonato é **F1 2021 (Hybrid Gen2)**. Se um campeonato que você disputa não aparece em lugar nenhum do Tree, procure o carro em vez do título.

## Os dois selos do canto

O **LEGACY**, com a linha *Relive your bloodline*, é um espaço reservado. Não há nada por trás dele e ele não responde a cliques.

Ao lado fica um selo com o rótulo **RATING TIER**, um ponto colorido e um de seis nomes: **Desconhecido**, **Promessa**, **Conhecido**, **Consolidado**, **Estrela**, **Lenda**. Esses seis nomes são os níveis de reputação — os mesmos do selo ★ no **Início**. Então o selo acompanha os seus pontos de reputação, diga o rótulo o que disser.

A barra superior mostra um número diferente: **RATING** seguido de quatro dígitos é o seu nível esportivo, que começa em 1250. Reputação é o prestígio público, contado em pontos a partir de 0, e é o que este selo acompanha. [Glossário](PT-Glossary) separa os dois.

## Se alguma coisa parecer errada

- **"Corridas diz que esta série é Turismo e a Árvore a arquivou em GT"** - é a divisão categorias-contra-campeonatos acima. **Corridas** decide o que você entra e como o filtro **Disciplina** se comporta; a fileira da Árvore não.
- **"Um cartão está cinza e nada diz por quê"** - está num nível acima do seu. É a única coisa que esmaece um cartão aqui. Veja na barra **Unlocked to L{n}** e suba com XP.
- **"Um cartão está aceso mas Corridas não me deixa começar"** - leia o selo na etapa: **Por convite** precisa de um contrato assinado com uma equipe, **Requer superlicença** precisa da permissão, **Requer DLC** precisa do pacote.
- **"O balão do tutorial diz que os travados mostram o que exigem"** - não mostram. Um cartão esmaecido não leva texto de requisito, e o requisito é sempre o mesmo, o seu nível.
- **"O balão sobre a barra diz que as superlicenças abrem o próximo degrau"** - não abrem. Uma superlicença abre um campeonato, não um nível. XP é a única coisa que move o seu nível.
- **"Não acho na grade o campeonato que corro"** - os cartões levam o nome da categoria de carro, não do campeonato. Ache o carro.
- **"Os cartões não mostram número de carros"** - o app ainda não tem o catálogo do jogo. Abra o AMS2 uma vez com o mod acoplado. Nada nesta tela depende desse número.
- **"Clicar num cartão não faz nada"** - certo, não é um link. Entre em corridas por **Corridas** e leia o calendário, as regras e os pontos em **Campeonatos**.
- **"As últimas colunas saem cortadas à direita"** - a grade tem largura mínima. Role de lado, ou segure Ctrl e aperte a tecla de menos para encolher o app até L7 caber. Ctrl e 0 volta a escala a 100%.
- **"No ladder data yet."** - a tela não tem carreira para ler. Carregue ou crie um perfil de piloto e volte.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
