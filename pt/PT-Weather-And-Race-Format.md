# Clima e formato de corrida

Toda corrida que você lança é escrita no Automobilista 2 por você: a duração, o clima, as regras de boxes, as sessões e a hora do dia. Esta página é o que fica escrito, e qual parte disso é sua para mudar.

## Onde ficam os controles

**Settings** (os ajustes), depois a linha **Race setup** (a configuração de corrida), depois **Open**. Ali moram três blocos:

| Bloco | O que ele decide |
|---|---|
| **Auto or Inherited** | Se a carreira escreve um campo ou deixa a sua própria configuração de Custom Race em paz |
| **Auto race multipliers** | Desgaste de pneu e consumo de combustível escalados conforme a duração real da corrida. A chave **Safety car / Full Course Yellow** fica na última linha deste bloco |
| **Weather** | De onde vem o clima e que tipos podem aparecer |

A linha embaixo do primeiro bloco desenha a fronteira dele: vale para as corridas de calendário, porque a corrida de calibração, os testes de contrato e os eventos especiais usam sempre a configuração própria deles. Esses três levam o formato deles porque neles o formato é o ponto — veja [A corrida de calibração](PT-The-Calibration-Race), [Testes de avaliação](PT-Tryouts) e [Eventos especiais](PT-Special-Events). O bloco de clima tem a própria fronteira, um pouco mais abaixo. Os multiplicadores e o safety car não têm fronteira nenhuma: valem para toda corrida que o mod lança para você.

## Auto or Inherited

Seis campos, dois botões cada. **Auto** quer dizer que a carreira escreve o valor. **Inherited** quer dizer que ela não escreve nada, então roda o que aquele campo tiver sido configurado por último na Custom Race.

| Campo | O que o **Auto** escreve |
|---|---|
| **Start time** | A hora em que a etapa realmente começa |
| **Time progression** | Aceleração do relógio combinada com a duração que você escolheu |
| **Start type** | **Standing** (parada) ou **Rolling** (lançada), conforme a série real |
| **Pit rules** | Parada obrigatória, reabastecimento, mínimo de pneus, limite de velocidade nos boxes |
| **AI difficulty** | Habilidade, agressividade e erros vindos dos seus ajustes de **Difficulty** |
| **Practice & qualifying** | Duração das sessões, e classificação em todas as corridas |

Duas coisas que essa linha não cobre. Um **Superlicense Test** (a prova que concede a superlicença) roda com a IA no máximo, ajuste o que ajustar aqui. E o clima está deliberadamente de fora: ele já teve uma linha aqui *e* o modo próprio dele mais abaixo, e a linha vencia em silêncio, de modo que escolher um modo de clima não fazia nada. Hoje o modo é o único controle de clima.

## Duração da corrida

A tela de pré-corrida tem uma linha **RACE LENGTH** com seis botões: 5%, 10%, 25%, 50%, 75%, 100%. Embaixo deles, em letra grande, está a duração que você vai realmente dirigir — voltas, ou minutos e horas — com a porcentagem pequena logo abaixo. Leia o número grande, não a porcentagem: é ele que avisa que uma etapa de seis horas a 25% ainda é uma hora e meia.

Uma porcentagem que deixaria a corrida com menos de três voltas ou oito minutos fica apagada e diz o motivo quando você passa o mouse: *< 3 laps*, *< 8 min*. O 100% nunca fica apagado. O app lembra da sua última escolha e a oferece de novo na corrida seguinte, caindo para a duração mais curta disponível se a sua de costume estiver abaixo do mínimo daquela vez.

Encurtar não custa nada numa etapa de calendário. O prêmio do cartão é o prêmio da etapa, dirija a duração que dirigir; a porcentagem é um ajuste de conforto, que comprime o seu tempo real de jogo. Os eventos especiais são a exceção, e eles avisam isso embaixo dos botões: **Shorter duration → proportionally smaller reward**, ou seja, duração menor, recompensa proporcionalmente menor. Num evento, o resumo ao lado de **RACE LENGTH** também abre a conta: a duração que você vai dirigir, depois **reward** e a mesma porcentagem.

Com **Time progression** em **Auto**, o relógio da corrida acelera conforme você encurta, então uma corrida que deveria terminar no escuro continua terminando no escuro.

### Quando o seletor está travado

O seletor apagado sempre vem acompanhado de uma etiqueta dourada de cadeado no cabeçalho da pré-corrida. Três delas congelam a duração:

- **ASSESSMENT: ALL FIXED** — a corrida de calibração. Carro, pintura e distância são todos fixos para que a medição signifique alguma coisa.
- **TRYOUT: TEAM CAR** — um teste de contrato, feito com o carro da equipe e na distância do próprio teste.
- Uma substituição aceita a partir do seu **Inbox** (a caixa de mensagens): a equipe entrega o carro dela para você por uma etapa, na distância daquela etapa.

Um contrato de fábrica **não** é uma delas, e um evento especial também não. **SET BY CONTRACT** fixa o seu carro e a sua pintura. **CHAMPIONSHIP LIVERY** não fixa nada: marca o carro e as cores com que você já correu naquela série nesta temporada, e você ainda pode escolher outros; só que isso custa, e o botão diz quanto. Nenhuma das duas etiquetas mexe na duração. Se você lembra de ter assinado numa série e de ter perdido o seletor na temporada seguinte, isso era um bug e já está corrigido — o seletor de distância é seu em qualquer assento.

### Sprint, Feature, Endurance

Cada cartão do calendário nomeia o formato ao lado do circuito: **Sprint**, **Feature** ou **Endurance**. Não é enfeite, é o que edita as regras. Uma etapa de endurance ganha parada obrigatória e reabastecimento mesmo onde o regulamento da própria categoria proibia reabastecer, porque uma corrida de seis horas sem parada não é uma corrida. Uma etapa de sprint tira a parada obrigatória mesmo numa categoria que normalmente tem uma. Uma etapa feature roda as regras da categoria sem tocar em nada. Alguns cartões também trazem **(1/2 points)**, que é a outra consequência do formato — veja [Championships](PT-Championships).

## Desgaste de pneu e combustível

O **Auto race multipliers** tem duas chaves, **Tyre wear** (desgaste de pneu) e **Fuel usage** (consumo de combustível), cada uma em **On** ou **Off**. Com uma delas em **On**, o mod sobe aquele ajuste nas corridas mais curtas para que a estratégia continue importando, e devolve o ajuste do seu jogo quando a corrida acaba.

A escala está amarrada à distância cheia da própria corrida, não a uma régua fixa: distância cheia e três quartos rodam no valor autêntico, metade da distância dobra, um quarto quadruplica, e os dois multiplicadores param em x5, o degrau mais alto que os menus do próprio Automobilista 2 oferecem. Como a escala está ancorada na corrida que você está fazendo, o que você queima nunca pode passar de um tanque. As corridas muito curtas são a troca honesta: a 5% ou 10% o multiplicador já não compensa por completo a distância cheia, mas tudo o que é escrito é um valor que o jogo realmente consegue aplicar.

A linha cinza embaixo dos botões de **RACE LENGTH** mostra os dois eixos para a duração que você selecionou, antes de lançar, para você planejar acerto e parada. Ela mostra `x2`, `x4` e assim por diante onde há escala, **Scaling off** onde você desligou aquela chave, e **Your setting** nas durações que não precisam de escala — essa última etiqueta é herança de um comportamento antigo, e o que roda ali é o desgaste autêntico do jogo. A 5% e a 10% o número do pneu nessa linha passa do ponto e mostra `x7`; a corrida roda a x5.

A etiqueta **Your setting** é a que confunde as pessoas. Com a chave em **On**, quem manda é a escala pela distância, ponto final: o ajuste de gameplay do seu próprio Automobilista 2 só vale enquanto a chave estiver em **Off**. Se você tinha o desgaste de pneu desligado no jogo e rodava corridas de distância cheia com os pneus sempre novos, desligar a chave é o que você quer; deixá-la ligada vai lhe dar desgaste autêntico.

## Clima

O bloco **Weather** tem um controle só, o **Weather source**, com três posições.

| **Weather source** | O que acontece |
|---|---|
| **Random** | O jogo sorteia cada trecho de clima por conta própria, de forma independente. É o padrão. |
| **Inherited** | Nada é escrito. Roda o clima da sua Custom Race. |
| **Your picks** | O mod monta o clima da sessão usando só os tipos que você marcou. |

O **Your picks** abre uma grade de catorze quadros com as próprias fotos de clima do Automobilista 2, para você reconhecer cada um pela imagem: **Clear** (céu limpo), **Partly cloudy** (poucas nuvens), **Medium cloud** (nuvens médias), **Mostly cloudy** (muitas nuvens), **Overcast** (encoberto), **Drizzle** (garoa), **Rain** (chuva), **Storm** (temporal), **Thunderstorm** (tempestade com raios), **Mist** (névoa), **Hazy** (bruma), **Misty with rain** (névoa com chuva), **Dense fog** (neblina densa) e **Dense fog with rain** (neblina densa com chuva). Um quadro marcado mostra a foto acesa com um quadradinho preenchido; um desmarcado apaga e fica vazado. Não dá para desmarcar todos.

Só o **Your picks** entrega um arco. O mod primeiro desenha um formato para a sessão — piora, melhora, fica estável ou tem um pico e cede — e depois caminha por ele em passos pequenos, de modo que a sessão se mexe como o clima de verdade se mexe, em vez de alternar entre sol e tempestade. A neblina é tratada como família própria, e não como uma nuvem mais pesada, então uma sessão de neblina continua com neblina e pode engrossar até virar chuva; e de vez em quando uma frente chega do nada. Estável é de longe o formato mais comum, e a chuva aparece sem ser regra.

Marcar uma seleção mais estreita estreita os passos, não só o sorteio: com apenas dois tipos marcados, esses dois são vizinhos de porta e a sessão vai e volta entre eles. O arco pertence à etapa e à temporada, não ao momento em que você lança: a mesma etapa sempre sorteia o mesmo formato no mesmo ano, e outro no ano seguinte.

Quantas mudanças cabem depende da sessão. Uma classificação curta recebe uma ou duas; uma corrida de uma hora, até três; qualquer coisa acima de duas horas recebe sempre quatro — e treino, classificação e corrida têm cada um a contagem deles.

### O que passa por cima da sua escolha

Uma etapa do calendário inteiro tem o clima escrito à mão, e ela ganha dos três modos: a etapa do Grupo C em Silverstone, em maio, roda com **Thunderstorm**. Os eventos especiais também mantêm o clima que o autor deles definiu, e o mostram no cartão do evento e na linha **Weather** do evento antes de você entrar.

### A chuva e a IA

Quando há chuva no cartão, a IA carrega uma desvantagem de pista molhada que cresce conforme a chuva aperta, de pequena na **Drizzle** a grande na **Thunderstorm**. É isso que impede o pelotão de rodar na chuva como se a pista estivesse seca.

Há um efeito colateral que vale conhecer. No **Random** o mod não tem como saber o que vai cair, então prepara o pelotão para a chuva de todo jeito. Se você quer a IA no ritmo cheio de pista seca, use o **Your picks** com climas secos marcados. O **Inherited** corta para o outro lado: o mod não escreve clima nenhum, então também não aplica desvantagem de chuva — coloque um dilúvio na sua Custom Race e o pelotão vai dirigir nele como se a pista estivesse seca. O número da dificuldade em si está em [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI).

## O safety car

O **Safety car / Full Course Yellow** tem três posições, e o padrão de uma carreira nova é **On**.

- **On** força a regra ligada em todas as corridas: uma bandeira amarela de pista inteira pode ser acionada depois de um incidente.
- **Off** força a regra desligada.
- **Inherited** nunca toca nela, então roda o que a sua própria Custom Race tiver configurado.

Se estão aparecendo safety cars em corridas em que você não esperava, isso é o **On** fazendo o trabalho dele no calendário inteiro, não uma regra por etapa. Ponha em **Off** para se livrar deles, ou em **Inherited** para decidir você mesmo dentro do jogo. As amarelas de pista inteira programadas — aquelas que o jogo pode acionar por cronômetro, independentemente de incidentes — estão sempre desligadas.

A chave já teve duas posições, e o "No" dela se comportava mais como "não mexe" do que como um não de verdade. Se você já tinha feito as pazes com a versão antiga, a sua escolha foi levada adiante como o **On** ou o **Off** explícito que você tinha.

## Regras de boxes e largadas

Cada campeonato tem as regras dele, e o mod as escreve a cada corrida: largada parada ou lançada, com parada obrigatória ou sem, quantos pneus é preciso trocar nessa parada, se o reabastecimento é permitido e o limite de velocidade nos boxes. Elas seguem o regulamento real da época, então não há parada obrigatória na Fórmula 1 de época, uma janela de GT obriga a parar mas não a trocar borracha, e os limites de boxes vão de 40 a 100 km/h conforme o campeonato — com o limite do próprio circuito ganhando onde ele existe, e é por isso que uma etapa de rua pode rodar a 60 enquanto os mesmos carros rodam a 80 em todo o resto.

O reabastecimento é o item para ficar de olho. Ele só é proibido onde foi proibido de verdade — na Fórmula 1 de 1984 a 1993 e de 2010 em diante — e a proibição amarra a IA também. Numa corrida longa sob proibição você pode mesmo ver um rival parado sem combustível, e isso é a regra funcionando, não um defeito. Em todo o resto o reabastecimento é permitido, o que não custa nada em realismo, já que ninguém para nos boxes quando nenhuma parada é exigida.

A classificação acontece antes de todas as corridas. A duração dela segue a categoria: dez minutos para kart e carros de clube, quinze para turismo e monomarcas, vinte para GT e monopostos, vinte e cinco para a Stock Car e trinta — uma sessão do tamanho de uma superpole — para protótipos e endurance. O treino recebe uma duração da etapa, mas o mod nunca liga o treino: ele só roda se você o tiver habilitado na configuração do seu fim de semana, e é por isso que o resumo pode mostrar uma duração seguida de **if enabled**, ou seja, se estiver habilitado.

## O que dá para ler antes da luz verde

Quando a corrida foi escrita, o mod coloca um painel **ALL SET** na tela do jogo, avisando que a corrida está configurada, que parte disso não vai aparecer ali até a corrida carregar e que, portanto, não é para se preocupar se algo parecer errado: é para deixar como está e apertar Start. Leve isso ao pé da letra e não mexa nos ajustes que ele preparou.

Ao lado, a capa de carregamento lista o que foi escrito, linha por linha: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**. O **WEATHER** soletra a sequência em palavras, com setas entre os estados, então é ali que você descobre o que vem pela frente — a tela de pré-corrida do app não conta. Um campo que você deixou em **Inherited** mostra **Your setup** no lugar de um valor.

Se alguma coisa não pôde ser aplicada, o painel vira **CHECK THE SETUP** — não foi possível aplicar tudo, confira isto antes de apertar Start — e nomeia os grupos que falharam. A maioria reaproveita as etiquetas da capa; **CAR** e **TRACK** aparecem só aqui, porque o carro e o circuito são conferidos depois de entrarem, em vez de listados de antemão. Essa é a sua deixa para sair e lançar de novo, em vez de começar a corrida.

## Se alguma coisa parecer errada

- **“Marquei só climas secos e choveu”** — confira se a fonte está em **Your picks**, e não em **Random** ou **Inherited**, e confira a etapa: a do Grupo C em Silverstone é escrita como **Thunderstorm** e passa por cima de todos os modos, assim como o clima próprio de um evento especial.
- **“O clima continua pulando de sol para tempestade e de volta”** — você está no **Random**, que é o padrão e entrega cada trecho ao jogo separadamente. O **Your picks** é o modo que monta um arco.
- **“Escolhi dois tipos de clima e a sessão nunca mudou”** — isso era um bug de verdade e está corrigido. Agora a sessão caminha entre os tipos que você marcou, em vez de percorrer a escala inteira e ficar encalhada do outro lado de um vão.
- **“Não consigo mais mudar a distância da corrida”** — procure a etiqueta dourada de cadeado no cabeçalho da pré-corrida. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** e uma substituição aceita fixam a duração; **SET BY CONTRACT** e **CHAMPIONSHIP LIVERY** não fixam. Se um assento de fábrica está apagando o seletor, você está numa versão anterior à correção.
- **“Algumas porcentagens estão apagadas”** — elas produziriam uma corrida com menos de três voltas ou oito minutos. Passe o mouse por uma e ela diz qual dos dois é.
- **“Toda corrida é mais longa que o tanque”** — isso era um bug de verdade: o multiplicador media contra uma régua fixa em vez da corrida que você estava fazendo, então uma corrida de catorze voltas pedia combustível para vinte e uma. Agora ele está amarrado à distância que você escolheu, e o que você queima nunca pode passar de um tanque. Se ainda assim você não fecha a distância, leia a linha cinza embaixo de **RACE LENGTH** antes de lançar, ou ponha o **Fuel usage** em **Off**.
- **“A IA ficou sem combustível”** — na Fórmula 1 de 1984 a 1993 e de 2010 em diante, o reabastecimento é proibido para todo mundo, IA incluída. É o regulamento real. Fora daí, confira a mesma linha de desgaste.
- **“Meus pneus nunca gastam”** — com **Tyre wear** em **On** quem manda é a escala pela distância, e uma corrida de distância cheia roda com desgaste autêntico. Se os pneus ficam novos a corrida inteira, a chave está em **Off** e quem está rodando é o ajuste de desgaste do seu próprio Automobilista 2.
- **“A linha de desgaste diz x7 mas o jogo mostra x5”** — a prévia do pneu passa do ponto a 5% e a 10%. **x5** é o topo da escala do próprio jogo, e é a x5 que a corrida roda.
- **“A observação de desgaste diz Your setting mas o jogo mostra Authentic”** — o texto dessa observação é herança antiga; nas durações que não precisam de escala, o mod escreve desgaste autêntico. Ponha a chave em **Off** se você quiser o seu ajuste de volta.
- **“Tem safety car em todas as corridas”** — o **Safety car / Full Course Yellow** vem em **On** por padrão e força a regra ligada no calendário inteiro. **Off** tira, e **Inherited** devolve a decisão à sua Custom Race.
- **“O treino nunca aparece”** — o mod define a duração do treino, mas nunca o liga. Habilite o treino na configuração do seu fim de semana. A capa diz **if enabled** exatamente por isso.
- **“A corrida foi três vezes mais longa do que eu esperava”** — o número grande embaixo de **RACE LENGTH** é a duração que você vai dirigir; a duração cheia da série não é mais mostrada. Qualquer coisa acima de uma hora aparece em horas e minutos.
- **“O CHECK THE SETUP apontou WEATHER”** — um ou mais valores de clima não entraram na sessão do jogo. Saia da corrida e lance de novo, em vez de começar.
- **“O painel de carregamento nunca some”** — esse é um problema de Shared Memory, não de formato. Nesse caso o painel diz **SHARED MEMORY OFF**, e [Conectar com o AMS2](PT-Linking-With-AMS2) traz a solução.

## Veja também

- [A tela de pré-corrida](PT-Pre-Race)
- [Settings](PT-Settings)
- [Race](PT-Race)
- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [Eventos especiais](PT-Special-Events)
- [Séries e eras](PT-Series-And-Eras)
- [Championships](PT-Championships)
- [A corrida de calibração](PT-The-Calibration-Race)
- [Testes de avaliação](PT-Tryouts)
- [Sua primeira corrida, do início ao fim](PT-Your-First-Race-Start-To-Finish)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Glossário](PT-Glossary)

---

[English](Weather-And-Race-Format) · [Español](ES-Weather-And-Race-Format) · **Português** · [Italiano](IT-Weather-And-Race-Format) · [Deutsch](DE-Weather-And-Race-Format) · [Français](FR-Weather-And-Race-Format) · [Русский](RU-Weather-And-Race-Format) · [한국어](KO-Weather-And-Race-Format)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
