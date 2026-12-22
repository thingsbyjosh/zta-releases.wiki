# Garage

A prateleira: todos os carros que você tem, na pintura em que os comprou, onde você também pode vendê-los, mais os termos do contrato sob o qual você corre.

## O cabeçalho

**Garagem**, e embaixo uma contagem — **{n} owned · {m} classes**. Dois exemplares do mesmo modelo em pinturas diferentes contam como dois.

À direita ficam duas coisas. A sua faixa de reputação, uma entre **Desconhecido**, **Promessa**, **Conhecido**, **Consolidado**, **Estrela** e **Lenda**, com um ponto colorido. E o seu saldo numa pílula, o mesmo número que a barra do topo carrega em todas as telas.

Acima de tudo isso, no canto do app, está o seu nome com o rótulo **RATING** e um número. Esse é o seu Rating, não os seus pontos de reputação, que são de onde sai o selo de nível desta tela. [Glossário](PT-Glossary) separa os dois direito.

Enquanto a tela está buscando os dados, ela diz **Carregando…**. Se não conseguir carregar de jeito nenhum, ou se você ainda não tiver nada, aparece **You need a car in this class** — numa garagem vazia essa mensagem é só o jeito de o app dizer que a prateleira está limpa.

## Uma carta de carro

Cada carta é a foto daquele carro exato naquela pintura exata, com o nome da classe e a cor dela no alto à esquerda e um **◈ OWNED** verde no alto à direita.

Se você tiver um pacote de pinturas instalado para aquela pintura, a foto é a pintura instalada em vez da de fábrica. Onde o app não tem imagem nenhuma, o painel mostra a sigla da classe no lugar do carro. Nem uma coisa nem outra muda o que você dirige.

Sob a foto: o nome do carro, o ano, a classe e **◆ Collectible**. Depois a ficha técnica, os mesmos números que a tela de pré-corrida mostra — **Potência**, **Torque**, **Peso**, **Balanço (d/t)** e **Disposição**, lidos dos próprios dados de veículo do jogo. Um carro sem dados por trás recebe três barras no lugar: **Potência**, **GRIP** e **Saldo**.

Cada cartão também mostra a distância corrida, o **Vende por** e um botão **Vender**.

## Como um carro chega à prateleira

Só comprando. O **BUY** da tela de pré-corrida é a única via de entrada, e ele funciona igual em todo lugar: numa rodada do calendário, numa rodada de época em **Memórias** ou num evento especial. Vale ficar de olho nos eventos, porque neles todo carro é comprável independentemente do que diz o seu contrato, e muitas vezes com desconto enquanto o evento dura.

Duas coisas que parecem posse e não são:

- **Alugar.** Um aluguel dura uma corrida e não deixa nada para trás.
- **O carro da equipe.** Sob contrato, a equipe empresta a máquina a você. Ela nunca aparece aqui; o que aparece é o selo **Car fixed by team** na faixa do contrato.

Um carro chega de graça: um F1 de 1967, o presente de abertura de [Memories](PT-Memories).

Cada par de carro e pintura é uma coisa distinta que você tem, então comprar o mesmo modelo numa segunda pintura dá a você uma segunda carta com o mesmo nome e outra foto. Isso não é duplicata. É também por isso que um carro que você tem certeza de ter pode pedir para ser comprado de novo na tela de pré-corrida: a pintura que está na tela não é a que está na sua prateleira. [Pinturas e pacotes de skins](PT-Skins-And-Liveries) cobre esse pareamento por inteiro.

## Vender um carro

Aperte **Vender** no cartão de um carro e confirme **Vender este carro?**. Um carro devolve 40% do que você pagou, menos o que a distância corrida nele tira, até chegar a 20% aos 10.000 km; um carro que não correu é vendido pelos 40% cheios. Carros comprados antes da 0.8.3 são vendidos do jeito antigo, pelo preço de novo.

O cartão diz quando não dá para vender: ele está inscrito numa corrida ainda não encerrada, é o único carro que você tem para um contrato ativo, foi um presente, não tem valor de revenda ou já não está na sua garagem.

Manter um carro não custa nada. Carros na prateleira não são cobrados, nem taxados, nem desgastados por ficarem parados. Você paga pelo que corre, na corrida em que o corre.

## A faixa do contrato ativo

Sob o cabeçalho, quando você está sob contrato, fica um painel chamado **Active contract**, com o nome da categoria à direita e quatro células:

| Célula | O que ela diz |
|---|---|
| **Duração** | **Season {n} / {m}** — em que temporada do acordo você está, do total. |
| **Money flow** | **+₡ {n}/race** se a vaga paga, **Self-funded** se não. |
| **Função** | **Lead driver** (primeiro piloto) ou **Team driver** (piloto de equipe). |
| **Objetivo** | **Top {n}**, a posição de chegada que a equipe espera nesta temporada — ou **{x}/{y} met** num acordo mais antigo, que contava objetivos corrida a corrida. |

Abaixo das células, **Tipo** nomeia o acordo — um entre **Self-funded**, **Pay-per-event**, **Co-pay**, **Covered / semi-pro**, **Paid pro** e **Factory / works** — e então o dinheiro é dividido em duas linhas. **Team covers** lista o que a equipe paga, entre **vaga**, **consumíveis**, **reparos** e **viagens**, ou diz **everything**. **VOCÊ PAGA** lista o resto, ou diz **everything**. Esse par é o resumo honesto de um contrato: leia antes de uma corrida, não depois.

Dois selos podem vir em seguida. **◈ Car fixed by team** quer dizer que a máquina não é escolha sua, e nomeia o carro. **✉ Renewal on the table** quer dizer que a equipe já pôs uma extensão na sua **Caixa de entrada** — vá ler, porque ela não se assina sozinha.

A faixa mostra um contrato, o primeiro dos seus. Se você tem vários, **Paddock** → **Meus contratos** é a lista completa e aquela em que confiar para saber o que você corre em seguida. Sem contrato nenhum a faixa simplesmente não é desenhada: você é um privado, escolhe carro e pintura nesta prateleira e paga por tudo. [Contratos](PT-Contracts) percorre os seis tipos.

Um e-mail em **Caixa de entrada** avisando você sobre as suas finanças traz um botão **Ver garagem**, que deixa você aqui.

## Quando falta um carro na prateleira

Antes de o Automobilista 2 ter rodado uma vez ao lado do app, o app não sabe nada da sua instalação e não filtra nada, então tudo aparece. Na primeira vez que ele lê a sua instalação, tudo o que ele decidir que você não pode usar cai fora das listas de carros — esta prateleira inclusive, e a contagem **{n} owned · {m} classes** junto. O momento habitual disso é a primeira conexão, que é por que parece que conectar apagou um carro.

Não apagou. A posse vive no save da sua carreira e não é tocada. Nada é vendido, reembolsado ou esquecido, e quando o conteúdo volta o carro está de novo na prateleira, na mesma pintura.

**Ajustes** → **Conteúdo e DLC** → **Gerenciar** é a tela que diz por quê. Há três respostas: o pacote aparece como **Não detectado**, ou seja, o jogo não está listando aquele conteúdo; a linha traz **Não está na sua conta Steam**, ou seja, os arquivos estão no seu disco mas a compra não está na sua conta; ou você mesmo deixou aquele pacote em **Desligado**. [DLC e conteúdo que falta](PT-DLC-And-Missing-Content) percorre os três casos.

O mesmo filtro vale na tela de pré-corrida, então um carro que falta aqui também falta em **YOUR GARAGE** lá. Um carro que está nesta prateleira mas não naquela lista é outra história: a lista de pré-corrida só mostra carros da classe para a qual a rodada é disputada.

## Se algo parecer errado

- **"Um carro sumiu quando me conectei ao AMS2"** - o app filtrou pela sua instalação pela primeira vez. O carro continua no seu save. **Ajustes** → **Conteúdo e DLC** → **Gerenciar** nomeia o pacote e por que ele está de fora.
- **"Por que não consigo vender este carro?"** - o cartão nomeia o motivo: uma corrida não encerrada, o único carro para um contrato ativo ou um presente.
- **"Tenho dois cartões do mesmo carro"** - são duas pinturas dele. Cada par de carro e pintura é uma unidade própria e ganha o próprio cartão.
- **"O carro que a minha equipe me deu não está na Garagem"** - um carro de equipe é emprestado, não é seu. O selo **◈ Car fixed by team** na faixa de contrato é onde ele aparece.
- **"O selo Car fixed by team não nomeia um carro"** - o nome não é guardado quando o app reinicia, então o selo volta vazio. O carro continua fixo, e a tela de pré-corrida mostra qual.
- **"Não há faixa de contrato"** - você não tem contrato. O **Início** confirma: o bloco **Contratos** diz **Privado**.
- **"A faixa mostra uma série diferente da que estou correndo"** - ela só mostra um acordo, o primeiro dos seus. Leia **Paddock** → **Meus contratos** para o resto.
- **"O cartão mostra um traço em vez de uma classe"** - o app não tem nome de exibição para essa classe. O carro, a foto e as especificações não são afetados.
- **"Diz You need a car in this class e eu tenho carros"** - essa mensagem também é o estado vazio. Se ela aparece com carros que você sabe que tem, eles foram filtrados pela checagem de conteúdo acima.
- **"A foto não é a pintura que comprei"** - quando o app não tem imagem da pintura exata, mostra o mesmo carro em outra. O que vai para a pista continua sendo a pintura que você tem.
- **"Um carro na prateleira me custa alguma coisa?"** - não. Um carro é cobrado nas corridas para as quais você o leva e em nenhum outro lugar. Se está saindo dinheiro entre corridas, não é daqui — veja [Dinheiro](PT-Money).

## Veja também

- [A tela de pré-corrida](PT-Pre-Race)
- [Dinheiro](PT-Money)
- [Contratos](PT-Contracts)
- [Pinturas e pacotes de skins](PT-Skins-And-Liveries)
- [Skins](PT-Skins)
- [Memories](PT-Memories)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Cartas de patrocinador](PT-Sponsor-Cards)
- [Paddock](PT-Paddock)
- [Glossário](PT-Glossary)

---

[English](Garage) · [Español](ES-Garage) · **Português** · [Italiano](IT-Garage) · [Deutsch](DE-Garage) · [Français](FR-Garage) · [Русский](RU-Garage) · [한국어](KO-Garage)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
