# Skins

A aba que lista pacotes de pinturas para o Automobilista 2, diz quais deles o seu jogo já tem e instala um a partir de um arquivo que você solta na janela.

## O que é esta tela

**Skins** fica na barra de abas, depois de **Garagem**. A legenda acima do título ainda diz **AJUSTES · CONTEÚDO**, sobra de quando isso ficava dentro de **Ajustes**; agora é uma aba própria.

O título é **Pinturas recomendadas**, e a linha embaixo dele — **instalar abre a página no overtake.gg — o download automático chega depois** — é o resumo honesto da tela: instalar abre a página do pacote no overtake.gg, e o download automático vem depois. Ela faz duas coisas: aponta para pacotes que valem a pena e descompacta no seu jogo um que você já baixou. A grade é uma lista curada que mantemos, não uma busca em tudo o que já foi publicado.

Nada aqui custa créditos. Enquanto a lista está sendo lida, aparece **Carregando…** no meio da tela.

## Lendo uma carta

Cada carta é um pacote.

A imagem é um carro daquele pacote, e nem sempre o principal. Ela é escolhida entre os carros que o pacote cobre, com preferência por um que tenha foto no seu PC; carros de segurança, de ritmo e médicos são pulados desde que qualquer outro sirva, que é por que um pacote que traz um deles não se anuncia com ele. No canto superior esquerdo fica a classe em maiúsculas — **GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1** — com um **+1** ao lado quando o pacote cobre uma segunda classe.

Sob a imagem: o título, e depois quantas pinturas ele traz e quem o fez, como **36 liveries · by {author}**. Um recurso que é uma pintura avulsa em vez de um pacote diz **pintura avulsa** no lugar da contagem.

Abaixo disso, uma fileira de selos. Um pacote que cobre mais de uma classe ganha um selo por classe. Depois vem a temporada, em geral um ano e às vezes um intervalo como **1997-1998**; um conjunto que não está preso a uma temporada, ou que não está preso à realidade, traz uma palavra ali no lugar.

A faixa inferior da carta:

| O que você vê | O que quer dizer |
|---|---|
| **INSTALAR ↗** | O seu jogo não tem o pacote. O botão abre a página dele no overtake.gg, onde você mesmo baixa o arquivo. |
| **ABERTO ✓** | Você já clicou naquele botão nesta visita. É um lembrete, não um estado — saia da aba e ele volta a ser **INSTALAR ↗**. |
| **28/28** e **INSTALADO** | O seu jogo tem este pacote. A cifra verde é quantas pinturas dele foram encontradas, contra quantas ele traz. |
| **SEM PRÉVIA** sobre um losango | Não existe foto daquele carro no seu PC. O pacote está bem; a imagem é que falta. |

## Encontrando um pacote

A caixa de busca, **Buscar pinturas, equipes, séries…**, casa com o título do pacote, o autor e a classe. Digite `gt3` e todos os pacotes de GT3 respondem.

Os botões ao lado dela filtram por classe: **Todas** e depois um botão por classe presente na lista. À direita, **{shown} of {total}** conta o que está na tela contra o que os filtros deixaram passar. **Nenhum resultado** substitui a grade quando nada casa, e um botão **Carregar mais** aparece sob a grade quando a lista filtrada passa de uma página.

Os pacotes que o seu jogo já tem são ordenados no topo; o resto vem por título.

## Conseguindo o arquivo

O app ainda não baixa nada para você. O **INSTALAR ↗** abre a página do pacote no overtake.gg no seu navegador, e você busca o arquivo compactado ali, na mão.

## Instalando

A faixa sob o título diz **Arraste um pacote de skins (.zip / .rar / .7z) até aqui para instalar** — arraste um pacote de pinturas até aqui para instalá-lo — e embaixo dela, **Você pode soltar o arquivo em qualquer parte desta janela**. Essa segunda linha é literal: enquanto você está nesta aba, qualquer ponto da janela serve. Arraste o arquivo até ali e a faixa acende e muda para **Solte para instalar**. Solte um arquivo por vez — se você arrastar vários de uma vez, só o primeiro é lido, e enquanto uma instalação está rodando um novo arquivo solto é ignorado.

Um painel toma a tela, com o título **Instalar pacote de skins**:

1. **Analisando o pacote…** enquanto o arquivo é descompactado numa pasta temporária. Nada foi escrito no seu jogo ainda.
2. **{n} cars in this pack**, e então uma linha por carro com **{n} liveries** ao lado. As linhas usam os nomes que o próprio jogo dá aos carros, como `bmw_m4_gt3`, que é como você confere se o pacote cobre o carro que você queria.
3. Se o arquivo também trouxer pilotos de IA: **Este pacote também traz pilotos de IA — só as skins são instaladas; sua carreira gerencia os pilotos.** — o pacote também traz pilotos de IA, mas só as pinturas são instaladas; quem gerencia os pilotos é a sua carreira.
4. **Instalar** grava. **Cancelar**, ou um clique fora do painel, descarta — mas não enquanto ele está trabalhando.
5. **Installing {n} cars…**, e depois **Instalado · reinicie o AMS2 para ver** em verde, na ponta direita da faixa.

O que é copiado são as pastas de carro sob a árvore `Overrides` do arquivo, para dentro da pasta `Vehicles\Textures\CustomLiveries\Overrides` da sua instalação do AMS2, uma pasta por carro. Tudo o que o arquivo guarda fora dessa árvore fica no arquivo — leiame, capturas de tela e, acima de tudo, os arquivos de pilotos de IA do próprio pacote, que brigariam com os grids que a sua carreira escreve. Cada instalação é anotada no log de atividade, então ela aparece num relatório de bug: **Ajustes** → **Suporte** → **Registro de atividade** → **Ver registro**.

O **Instalar** só aparece quando o arquivo tem cara de pacote de pinturas. Quando não tem, o painel diz isso e a sua única saída é o **Cancelar**.

Descompactar precisa do 7-Zip. O app vem com uma cópia e, na falta dela, recorre a uma que já esteja no seu PC. Quando não há nenhuma das duas, você recebe **Para descompactar o arquivo é preciso o 7-Zip, e ele não foi encontrado neste PC. Instale-o e solte o pacote de novo.** — descompactar precisa do 7-Zip, que não foi encontrado neste PC; instale-o e solte o pacote de novo — com um botão **Baixar 7-Zip** que abre a página de download no navegador. Nada foi escrito; solte o pacote de novo depois de instalar.

## Reinicie o jogo e olhe outra vez

O Automobilista 2 lê as pinturas quando inicia, e o mod também. Instale um pacote no meio da sessão e o jogo em que você está não o viu. É só isso o que o **Instalado · reinicie o AMS2 para ver** quer dizer.

Abra o jogo de novo e três coisas chegam juntas: os carros usam a pintura nova na pista, o cartão aqui vira **INSTALADO** com o contador e as fotos reais começam a substituir as de fábrica. Essas fotos são geradas em segundo plano a partir das imagens de prévia do pacote quando o app se reconecta ao jogo, e as telas trocam sozinhas — o cartão aqui, a **Garagem**, o seletor de **pintura** do pré-corrida, **Memórias**. Os cartões de vaga no **Paddock** continuam desenhando a pintura de fábrica; só a imagem está defasada ali, o carro e a vaga por trás são os certos.

Uma pintura cujo override não declara imagem de pré-visualização não dá ao app nada para desenhar, então ela mantém a foto de fábrica enquanto o carro em pista veste a sua.

## O que um pacote muda, e o que não muda

Ele muda a aparência dos carros. É só isso.

Na pista, o grid assume os nomes reais que as pinturas carregam, e cada piloto acaba no carro que leva o nome dele — chega de achar um piloto com as cores de uma equipe rival porque o slot de fábrica por acaso estava ali. Os pilotos que a sua carreira já moveu são a exceção: quando uma transferência põe alguém numa vaga, ele mantém o carro dela, porque essa transferência é o que você deve ver.

Não renomeia equipes, não muda quem alinha ao seu lado, não adiciona nem remove carros ou pinturas e não mexe nos seus créditos, no Rating nem nos pontos de reputação. Esses dois últimos são o par que o app facilita confundir: o número de quatro dígitos ao lado de **RATING** no canto superior direito é o seu **Rating**, e os pontos de reputação são mostrados como **REP** — [Glossário](PT-Glossary) põe os dois lado a lado.

Pacotes que você instalou na mão, fora desta tela, contam exatamente igual. O mod lê a pasta de pinturas do jogo, não este catálogo, então qualquer coisa que esteja lá aparece nas fotos e nos nomes do grid. O que ela não vai fazer é acender uma carta aqui, porque pode não existir carta para ela. [Pinturas e pacotes de skins](PT-Skins-And-Liveries) cobre as suas próprias pinturas, e o que é uma pintura dentro da sua carreira.

## O que o selo INSTALLED está realmente conferindo

Ele é rigoroso de propósito. Um pacote conta como presente só quando as pinturas do seu jogo carregam exatamente os nomes que aquele pacote entrega, exatamente nas posições em que ele os entrega. É por isso que a contagem pode dizer **19/28**: dezenove pinturas dele estão no lugar e nove não, em geral porque um pacote posterior para o mesmo carro sobrescreveu parte dele.

Dois pacotes para o mesmo carro costumam compartilhar alguns nomes — o mesmo piloto, o mesmo número, duas temporadas de distância. Um nome compartilhado é creditado àquele dos dois que casa com mais pinturas realmente presentes no seu jogo, que é o que você instalou; o outro fica sem nada a reivindicar e continua sem selo. É por isso que instalar um pacote de 2025 não acende o de 2024.

Leia a contagem, não o selo. **19/28** diz exatamente até onde o pacote chegou.

## Removendo um pacote

Pacotes que você instalou à mão aparecem em **Skins**, em **Pacotes instalados**, com um botão para removê-los. Remover um não traz de volta os arquivos que o pacote substituiu. Você também pode apagar a pasta do carro em `Vehicles\Textures\CustomLiveries\Overrides` na instalação do AMS2 e reiniciar o jogo.

O **Restaurar originais**, no canto inferior esquerdo da tela onde fica o botão **Jogar**, é outra coisa. Ele devolve os seus próprios arquivos de grid de IA e remove os que o mod escreve. Ele não encosta nas pinturas instaladas.

## Se algo parecer errado

- **"Instalei um pacote e os carros parecem iguais"** - o Automobilista 2 lê pinturas na inicialização. Feche o jogo e abra de novo por **Jogar**.
- **"Reiniciei e o cartão ainda não diz INSTALADO"** - as pinturas no seu jogo não têm os nomes que aquele pacote traz. Veja se soltou o arquivo certo, e se um segundo pacote do mesmo carro não entrou por cima.
- **"Diz 12/31 em vez de 31/31"** - só parte das pinturas daquele pacote está no lugar. A causa usual é outro pacote do mesmo carro instalado depois.
- **"Tenho dois pacotes para um carro e só um diz INSTALADO"** - o selo vai para o que casa com mais pinturas suas. É o que o jogo está usando.
- **"Diz que o arquivo não parece um pacote de skin do AMS2"** - não há árvore `Overrides` dentro. Alguns downloads são um leia-me ou manual, e outros embrulham um segundo arquivo; descompacte você mesmo e solte o de dentro.
- **"Descompactar o arquivo precisa do 7-Zip"** - aperte **Baixar 7-Zip**, instale e arraste o pacote de novo. Nada foi escrito no jogo.
- **"Couldn't install: game install path not configured"** - o app não sabe onde o AMS2 está. Essa pasta é escolhida uma vez, no assistente de primeira execução. Veja [Conectar com o AMS2](PT-Linking-With-AMS2).
- **"Soltei o arquivo e nada aconteceu"** - precisa ser **.zip**, **.rar** ou **.7z**, e você precisa estar na aba **Skins**. As outras abas não escutam.
- **"O cartão diz NO PREVIEW"** - não existe foto desse carro no seu PC. **Ajustes** → **Assets do jogo** → **Regenerar** gera as que faltam a partir da sua instalação do AMS2. Se o carro é um DLC que você não tem, não há de onde gerar: veja [DLC e conteúdo que falta](PT-DLC-And-Missing-Content).
- **"O cartão mostra um carro que não está no título"** - a foto é um carro do pacote, escolhido por ter imagem. Abra a entrada do pacote para ver o conjunto.
- **"O selo de ano diz varios ou ficticio"** - o pacote não está preso a uma temporada: vários anos, ou pinturas fictícias. O catálogo leva essas duas palavras sem tradução.
- **"O grid inteiro diz No results e não digitei nada"** - o catálogo não carregou. Aperte **TODAS** para limpar o filtro de classe; se continuar vazio, relate com o log de **Ajustes** → **Suporte**.
- **"O balão do tutorial diz que posso comprar pinturas aqui"** - o balão **Catálogo** está errado; nada nesta tela é comprado. Escolher a pintura do carro é grátis, na tela de pré-corrida. O que custa créditos ali é o carro. Veja [A tela de pré-corrida](PT-Pre-Race).
- **"A legenda diz AJUSTES · CONTEÚDO mas não estou em Ajustes"** - rótulo antigo. Essa tela ficava lá.
- **"Meus rivais saíram com nomes genéricos depois de instalar um pacote"** - o pacote renomeou slots com que o grid contava, e o jogo descartou a entrada de grid daquele carro sem avisar. [Rivais e grids](PT-Rivals-And-Grids) diz o que fazer.

## Veja também

- [Pinturas e pacotes de skins](PT-Skins-And-Liveries)
- [Garage](PT-Garage)
- [A tela de pré-corrida](PT-Pre-Race)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Glossário](PT-Glossary)
- [Settings](PT-Settings)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)

---

[English](Skins) · [Español](ES-Skins) · **Português** · [Italiano](IT-Skins) · [Deutsch](DE-Skins) · [Français](FR-Skins) · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
