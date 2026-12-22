# Clima e formato de corrida

Toda corrida que você lança é escrita no Automobilista 2 por você: a duração, o clima, as regras de boxes, as sessões e a hora do dia. Esta página é o que fica escrito, e qual parte disso é sua para mudar.

## Onde ficam os controles

**Ajustes**, depois a linha **Configuração da corrida**, depois **Abrir**. Você também pode mudar desgaste de pneus, consumo de combustível e clima na tela de pré-corrida, com os três botões ao lado da duração. O clima que você escolhe ali é o que a corrida usa; num evento especial ele só pode ser mudado quando o evento não o define. Três blocos moram nos Ajustes:

| Bloco | O que ele decide |
|---|---|
| **Auto ou Herdado** | Se a carreira escreve um campo ou deixa a sua própria configuração de Custom Race em paz |
| **Multiplicadores automáticos** | Desgaste de pneu e consumo de combustível escalados conforme a duração real da corrida. A chave **Safety car / Full Course Yellow** fica na última linha deste bloco |
| **Clima** | De onde vem o clima e que tipos podem aparecer |

A linha embaixo do primeiro bloco desenha a fronteira dele: vale para as corridas de calendário, porque a corrida de calibração, os testes de contrato e os eventos especiais usam sempre a configuração própria deles. Esses três levam o formato deles porque neles o formato é o ponto — veja [A corrida de calibração](PT-The-Calibration-Race), [Testes de avaliação](PT-Tryouts) e [Eventos especiais](PT-Special-Events). O bloco de clima tem a própria fronteira, um pouco mais abaixo. Os multiplicadores e o safety car não têm fronteira nenhuma: valem para toda corrida que o mod lança para você.

## Auto or Inherited

Seis campos, dois botões cada. **Auto** quer dizer que a carreira escreve o valor. **Herdado** quer dizer que ela não escreve nada, então roda o que aquele campo tiver sido configurado por último na Custom Race.

| Campo | O que o **Auto** escreve |
|---|---|
| **Horário de início** | A hora em que a etapa realmente começa |
| **Progressão do tempo** | Aceleração do relógio combinada com a duração que você escolheu |
| **Tipo de largada** | **Parada** ou **Lançada**, conforme a série real |
| **Regras de boxes** | Parada obrigatória, reabastecimento, mínimo de pneus, limite de velocidade nos boxes |
| **Dificuldade da IA** | Habilidade, agressividade e erros vindos dos seus ajustes de **Dificuldade** |
| **Treino e quali** | Duração das sessões, e classificação em todas as corridas |

Duas coisas que a linha não cobre. Um **TESTE DE SUPERLICENÇA** roda com a IA no máximo, seja o que for que você pôs aqui. Treino e classificação também rodam em tempo real quando a corrida usa tempo acelerado, então nunca herdam o multiplicador de uma corrida anterior. E o clima está de propósito ausente: antes havia uma linha aqui *e* um modo próprio abaixo, e a linha vencia calada, então escolher um modo de clima não fazia nada. O modo agora é o único controle de clima.

## Duração da corrida

A tela de pré-corrida tem uma linha **Duração** com seis botões: 5%, 10%, 25%, 50%, 75%, 100%. Embaixo deles, em letra grande, está a duração que você vai realmente dirigir — voltas, ou minutos e horas — com a porcentagem pequena logo abaixo. Leia o número grande, não a porcentagem: é ele que avisa que uma etapa de seis horas a 25% ainda é uma hora e meia.

Uma porcentagem que deixaria a corrida com menos de três voltas ou oito minutos fica apagada e diz o motivo quando você passa o mouse: *< 3 laps*, *< 8 min*. O 100% nunca fica apagado. O app lembra da sua última escolha e a oferece de novo na corrida seguinte, caindo para a duração mais curta disponível se a sua de costume estiver abaixo do mínimo daquela vez.

Encurtar não custa nada numa etapa de calendário. O prêmio do cartão é o prêmio da etapa, dirija a duração que dirigir; a porcentagem é um ajuste de conforto, que comprime o seu tempo real de jogo. Os eventos especiais são a exceção, e eles avisam isso embaixo dos botões: **Menos duração → recompensa proporcionalmente menor**, ou seja, duração menor, recompensa proporcionalmente menor. Num evento, o resumo ao lado de **Duração** também abre a conta: a duração que você vai dirigir, depois **recompensa** e a mesma porcentagem.

Com **Progressão do tempo** em **Auto**, o relógio da corrida acelera conforme você encurta, então uma corrida que deveria terminar no escuro continua terminando no escuro.

### Quando o seletor está travado

O seletor apagado sempre vem acompanhado de uma etiqueta dourada de cadeado no cabeçalho da pré-corrida. Três delas congelam a duração:

- **ASSESSMENT: ALL FIXED** — a corrida de calibração. Carro, pintura e distância são todos fixos para a medição significar algo.
- **TRYOUT: TEAM CAR** — um teste gratuito, no carro da equipe, na distância própria do teste.
- Uma substituição aceita na sua **Caixa de entrada**: a equipe te entrega o carro por uma etapa, na distância daquela etapa.

Um contrato de fábrica **não** é uma delas, e um evento especial também não. **SET BY CONTRACT** fixa o seu carro e a sua pintura. **Pintura do campeonato** não fixa nada: marca o carro e as cores com que você já correu naquela série nesta temporada, e você ainda pode escolher outros; só que isso custa, e o botão diz quanto. Nenhuma das duas etiquetas mexe na duração. Se você lembra de ter assinado numa série e de ter perdido o seletor na temporada seguinte, isso era um bug e já está corrigido — o seletor de distância é seu em qualquer assento.

### Sprint, Feature, Endurance

Cada cartão do calendário nomeia o formato ao lado do circuito: **Sprint**, **Principal** ou **Resistência**. Não é enfeite, é o que edita as regras. Uma etapa de endurance ganha parada obrigatória e reabastecimento mesmo onde o regulamento da própria categoria proibia reabastecer, porque uma corrida de seis horas sem parada não é uma corrida. Uma etapa de sprint tira a parada obrigatória mesmo numa categoria que normalmente tem uma. Uma etapa feature roda as regras da categoria sem tocar em nada. Alguns cartões também trazem **(metade dos pontos)**, que é a outra consequência do formato — veja [Championships](PT-Championships).

## Desgaste de pneu e combustível

**Multiplicadores automáticos** tem duas chaves, **Desgaste de pneus** e **Consumo de combustível**, cada uma **Sim** ou **Herdado**. Com uma em **Sim**, o mod sobe aquele ajuste em corridas mais curtas para a estratégia ainda importar, e devolve o seu ajuste do jogo quando a corrida acaba.

A escala está amarrada à distância cheia da própria corrida, não a uma régua fixa: distância cheia e três quartos rodam no valor autêntico, metade da distância dobra, um quarto quadruplica, e os dois multiplicadores param em x5, o degrau mais alto que os menus do próprio Automobilista 2 oferecem. Como a escala está ancorada na corrida que você está fazendo, o que você queima nunca pode passar de um tanque. As corridas muito curtas são a troca honesta: a 5% ou 10% o multiplicador já não compensa por completo a distância cheia, mas tudo o que é escrito é um valor que o jogo realmente consegue aplicar.

A linha cinza sob os botões de **Duração** antecipa os dois eixos para a duração selecionada, antes de lançar, para você planejar um setup e uma parada. Ela diz `x2`, `x4` e assim por diante onde escala, **Herdado** onde você pôs aquela linha em **Herdado** e **Your setting** em durações que não precisam de escala — esse último rótulo é sobra de um comportamento antigo, e o que roda ali é o desgaste autêntico do jogo. Em 5% e 10% o número de pneus nessa linha exagera e diz `x7`; a corrida roda em x5.

O rótulo **Your setting** é o que pega as pessoas. Com uma chave em **Sim**, a escala de distância é toda a verdade: o seu ajuste de gameplay do Automobilista 2 só manda enquanto a linha está em **Herdado**. Se você tinha o desgaste de pneus desligado no jogo e corria corridas inteiras com pneus verdes, pôr a linha em **Herdado** é o que você quer; deixar ligada vai te dar desgaste autêntico.

## Clima

O bloco **Clima** tem um controle só, o **Origem do clima**, com três posições.

| **Origem do clima** | O que acontece |
|---|---|
| **Aleatório** | O jogo sorteia cada trecho de clima por conta própria, de forma independente. É o padrão. |
| **Herdado** | Nada é escrito. Roda o clima da sua Custom Race. |
| **Suas escolhas** | O mod monta o clima da sessão usando só os tipos que você marcou. |

O **Suas escolhas** abre uma grade de catorze quadros com as próprias fotos de clima do Automobilista 2, para você reconhecer cada um pela imagem: **Limpar** (céu limpo), **Poucas nuvens**, **Parcialmente nublado** (nuvens médias), **Muito nublado** (muitas nuvens), **Encoberto**, **Garoa**, **Chuva**, **Tempestade** (temporal), **Temporal** (tempestade com raios), **Neblina** (névoa), **Enevoado** (bruma), **Neblina com chuva** (névoa com chuva), **Nevoeiro denso** (neblina densa) e **Nevoeiro denso com chuva** (neblina densa com chuva). Um quadro marcado mostra a foto acesa com um quadradinho preenchido; um desmarcado apaga e fica vazado. Não dá para desmarcar todos.

Só o **Suas escolhas** entrega um arco. O mod primeiro desenha um formato para a sessão — piora, melhora, fica estável ou tem um pico e cede — e depois caminha por ele em passos pequenos, de modo que a sessão se mexe como o clima de verdade se mexe, em vez de alternar entre sol e tempestade. A neblina é tratada como família própria, e não como uma nuvem mais pesada, então uma sessão de neblina continua com neblina e pode engrossar até virar chuva; e de vez em quando uma frente chega do nada. Estável é de longe o formato mais comum, e a chuva aparece sem ser regra.

Marcar uma seleção mais estreita estreita os passos, não só o sorteio: com apenas dois tipos marcados, esses dois são vizinhos de porta e a sessão vai e volta entre eles. O arco pertence à etapa e à temporada, não ao momento em que você lança: a mesma etapa sempre sorteia o mesmo formato no mesmo ano, e outro no ano seguinte.

Quantas mudanças cabem depende da sessão. Uma classificação curta recebe uma ou duas; uma corrida de uma hora, até três; qualquer coisa acima de duas horas recebe sempre quatro — e treino, classificação e corrida têm cada um a contagem deles.

### O que passa por cima da sua escolha

Uma etapa do calendário inteiro tem o clima escrito à mão, e ela ganha dos três modos: a etapa do Grupo C em Silverstone, em maio, roda com **Temporal**. Os eventos especiais também mantêm o clima que o autor deles definiu, e o mostram no cartão do evento e na linha **Clima** do evento antes de você entrar.

### A chuva e a IA

A chuva não freia o pelotão por um handicap geral: o Wet AI Skill do jogo fica em 100%, e a diferença entre pilotos no molhado vem da habilidade de cada um na chuva. Há um número de dificuldade por categoria, chuva incluída; na chuva forte, TSI Cup e kart levam em conta o quanto a IA pilota diferente ali. [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI) cobre o número de dificuldade em si.

## O safety car

O **Safety car / Full Course Yellow** tem três posições, e o padrão de uma carreira nova é **Sim**.

- **Sim** força a regra ligada em todas as corridas: uma bandeira amarela de pista inteira pode ser acionada depois de um incidente.
- **Não** força a regra desligada.
- **Herdado** nunca toca nela, então roda o que a sua própria Custom Race tiver configurado.

Se estão aparecendo safety cars em corridas em que você não esperava, isso é o **Sim** fazendo o trabalho dele no calendário inteiro, não uma regra por etapa. Ponha em **Não** para se livrar deles, ou em **Herdado** para decidir você mesmo dentro do jogo. As amarelas de pista inteira programadas — aquelas que o jogo pode acionar por cronômetro, independentemente de incidentes — estão sempre desligadas.

A chave já teve duas posições, e o "No" dela se comportava mais como "não mexe" do que como um não de verdade. Se você já tinha feito as pazes com a versão antiga, a sua escolha foi levada adiante como o **Ligado** ou o **Desligado** explícito que você tinha.

## Regras de boxes e largadas

Cada campeonato tem as regras dele, e o mod as escreve a cada corrida: largada parada ou lançada, com parada obrigatória ou sem, quantos pneus é preciso trocar nessa parada, se o reabastecimento é permitido e o limite de velocidade nos boxes. Elas seguem o regulamento real da época, então não há parada obrigatória na Fórmula 1 de época, uma janela de GT obriga a parar mas não a trocar borracha, e os limites de boxes vão de 40 a 100 km/h conforme o campeonato — com o limite do próprio circuito ganhando onde ele existe, e é por isso que uma etapa de rua pode rodar a 60 enquanto os mesmos carros rodam a 80 em todo o resto.

O reabastecimento é o item para ficar de olho. Ele só é proibido onde foi proibido de verdade — na Fórmula 1 de 1984 a 1993 e de 2010 em diante — e a proibição amarra a IA também. Numa corrida longa sob proibição você pode mesmo ver um rival parado sem combustível, e isso é a regra funcionando, não um defeito. Em todo o resto o reabastecimento é permitido, o que não custa nada em realismo, já que ninguém para nos boxes quando nenhuma parada é exigida.

A classificação acontece antes de todas as corridas. A duração dela segue a categoria: dez minutos para kart e carros de clube, quinze para turismo e monomarcas, vinte para GT e monopostos, vinte e cinco para a Stock Car e trinta — uma sessão do tamanho de uma superpole — para protótipos e endurance. O treino recebe uma duração da etapa, mas o mod nunca liga o treino: ele só roda se você o tiver habilitado na configuração do seu fim de semana, e é por isso que o resumo pode mostrar uma duração seguida de **se ativada**, ou seja, se estiver habilitado.

## O que dá para ler antes da luz verde

Quando a corrida foi escrita, o mod coloca um painel **ALL SET** na tela do jogo, avisando que a corrida está configurada, que parte disso não vai aparecer ali até a corrida carregar e que, portanto, não é para se preocupar se algo parecer errado: é para deixar como está e apertar Start. Leve isso ao pé da letra e não mexa nos ajustes que ele preparou.

Ao lado, a capa de carregamento lista o que foi escrito, linha por linha: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**. O **Clima** soletra a sequência em palavras, com setas entre os estados, então é ali que você descobre o que vem pela frente — a tela de pré-corrida do app não conta. Um campo que você deixou em **Herdado** mostra **Your setup** no lugar de um valor.

Se alguma coisa não pôde ser aplicada, o painel vira **CHECK THE SETUP** — não foi possível aplicar tudo, confira isto antes de apertar Start — e nomeia os grupos que falharam. A maioria reaproveita as etiquetas da capa; **Carro** e **Circuito** aparecem só aqui, porque o carro e o circuito são conferidos depois de entrarem, em vez de listados de antemão. Essa é a sua deixa para sair e lançar de novo, em vez de começar a corrida.

## Se alguma coisa parecer errada

- **"Mist e Haze pareciam trocados"** — era um bug (nome e imagem estavam invertidos) e está corrigido na 0.8.3.
- **"Marquei só clima seco e choveu"** — veja se a fonte está em **Suas escolhas** e não em **Aleatório** ou **Herdado**, e veja a etapa: a etapa do Grupo C em Silverstone é escrita como **Temporal** e sobrepõe todos os modos, assim como o clima próprio de um evento especial.
- **"O clima continua pulando de sol para tempestade e de volta"** — você está em **Aleatório**, que é o padrão e entrega cada slot ao jogo separadamente. **Suas escolhas** é o modo que monta um arco.
- **"Escolhi dois tipos de clima e a sessão nunca mudou"** — era um bug real e está corrigido. A sessão agora alterna entre os tipos que você marcou em vez de percorrer a escala inteira e ficar presa do outro lado de uma lacuna.
- **"Não consigo mais mudar a distância da corrida"** — procure o selo dourado de cadeado no cabeçalho do **Pré-corrida**. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** e uma substituição aceita fixam a duração; **SET BY CONTRACT** e **Pintura do campeonato** não. Se uma vaga de fábrica deixa o seletor cinza, você está numa build anterior à correção.
- **"Algumas porcentagens estão cinzas"** — produziriam uma corrida com menos de três voltas ou oito minutos. Passe o mouse numa e ela diz qual.
- **"Toda corrida é maior que o tanque"** — era um bug real: o multiplicador media contra uma régua fixa em vez da corrida que você corria, então uma corrida de catorze voltas pedia combustível de vinte e uma. Agora está amarrado à sua escolha de distância, e o que você queima nunca passa de um tanque. Se mesmo assim não chega, leia a linha cinza sob **Duração** antes de lançar, ou ponha **Consumo de combustível** em **Herdado**.
- **"A IA ficou sem combustível"** — na Formula One de 1984 a 1993 e de 2010 em diante, o reabastecimento é proibido para todos, IA incluída. É o regulamento real. Nos demais, veja a mesma linha de desgaste.
- **"Meus pneus nunca gastam"** — com **Desgaste de pneus** em **Sim** manda a escala de distância e uma corrida inteira roda desgaste autêntico. Se os pneus ficam verdes a corrida toda, a linha está em **Herdado** e é o seu desgaste do Automobilista 2 que está rodando.
- **"A linha de desgaste diz x7 mas o jogo mostra x5"** — a prévia de pneus exagera em 5% e 10%. **x5** é o teto da escala do próprio jogo, e é x5 que a corrida roda.
- **"A nota de desgaste diz Your setting mas o jogo mostra Authentic"** — o texto da nota é uma sobra; em durações que não precisam de escala o mod escreve desgaste autêntico. Ponha a linha em **Herdado** se quer o seu próprio ajuste de volta.
- **"Há safety car em toda corrida"** — **Safety car / Full Course Yellow** vem em **Sim** por padrão e força a regra em todo o calendário. **Não** a remove, **Herdado** devolve a decisão ao seu Custom Race.
- **"O treino nunca aparece"** — o mod define a duração do treino mas nunca o liga. Ative o treino na configuração do seu fim de semana. A capa diz **se ativada** exatamente por isso.
- **"A corrida foi três vezes mais longa do que eu esperava"** — o número grande sob **Duração** é a duração que você vai pilotar; a duração total da série não é mais mostrada. Qualquer coisa acima de uma hora aparece em horas e minutos.
- **"CHECK THE SETUP nomeou WEATHER"** — um ou mais valores de clima não entraram na sessão do jogo. Volte da corrida e lance de novo em vez de começar.
- **"O painel de carregamento nunca some"** — é um problema de Shared Memory, não de formato. O painel diz **SHARED MEMORY OFF** nesse caso, e [Conectar com o AMS2](PT-Linking-With-AMS2) tem a solução.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
