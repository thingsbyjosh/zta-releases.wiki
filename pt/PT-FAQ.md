# Perguntas frequentes

Respostas curtas para o que mais perguntam, cada uma apontando para a página que trata do assunto a fundo.

## O REP do canto é o seu Rating

Embaixo do seu nome, no canto superior direito de toda tela, o app escreve **REP** e um número de quatro dígitos. Esse número é o seu Rating: o seu nível esportivo, aquele com que uma equipe mede você. Não são os seus pontos de reputação. O rótulo está no lugar errado. Vai ser corrigido, e até lá você deve ler aquele canto como o seu Rating.

Seus pontos de reputação são outro número. Eles começam em 0, ficam com dois ou três dígitos por muito tempo e moram em **Paddock** (o paddock, onde você vê as vagas e quem as ocupa) → **OPPORTUNITIES**, embaixo do título **REPUTATION**. Depois de uma corrida, a tela **Results** põe os dois na sua frente ao mesmo tempo, como um cartão **ELO** e um cartão **REP**, cada um com o antes, o depois e a variação. Esse par é a prova mais rápida de que são duas coisas.

Saber qual é qual decide como você lê um requisito. Uma oferta que mostra **REPUTATION REQUIRED** com um número de quatro dígitos está pedindo Rating, então compare com o canto. Uma vaga travada com **Requires Title reputation (REP 400)** está pedindo pontos de reputação, então compare com o painel **REPUTATION**. Uma oferta querendo 1400 enquanto o painel diz que você tem 85 não está quebrada — são duas escalas diferentes.

Nenhum dos dois números abre categorias. Quem faz isso é o seu nível de carreira, e o XP é a única coisa que o levanta. A página [Glossário](PT-Glossary) separa os quatro e diz o que move cada um.

## Antes de instalar

Você precisa de Windows 10 ou 11 em 64 bits e do Automobilista 2 comprado pela Steam e aberto ao menos uma vez, para que o jogo já tenha criado a pasta de usuário dele. Linux, Proton e Steam Deck não têm suporte e não são testados. A página [Requisitos e compatibilidade](PT-Requirements-And-Compatibility) explica por que essa resposta é mais firme do que "é só um app de Windows".

Você não precisa de todos os DLCs. Na aba **Tree** (a árvore), 27 dos 102 cartões trazem a etiqueta roxa **DLC** e as outras 75 categorias rodam com o conteúdo que o jogo já te deu. Um circuito que falta não cancela uma etapa, ele a muda de lugar, e o cartão em **Race** (as corridas) avisa com **⇄ swapped**; uma categoria sem nenhum carro que você possa usar trava, com **Requires DLC** e o nome do pacote. [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)

Triple screen tem suporte. O que trava um rig de três telas quase sempre é o modo de exibição por trás dele, porque essas configurações costumam ficar em tela cheia e o passo **Display requirement** do assistente de primeira execução não fica verde enquanto não ler janela sem bordas. O **Fix it for me** ajusta com o jogo fechado.

Os antivírus às vezes reagem ao app, porque entregar um modo carreira significa acoplar uma camada ao jogo enquanto ele roda. O download é assinado e toda versão publica uma lista de hashes SHA-256, então dá para conferir o arquivo que você tem antes de rodar. Se você decidir abrir uma exceção, duas pastas cobrem tudo o que é do app: a pasta onde você instalou e `%LOCALAPPDATA%\ZeroToApex`. A página [Instalação](PT-Installing) tem a ordem completa a seguir, começando pela quarentena. O antivírus tem uma tela própria, **AMS2 bridge could not start**, então ele nunca é a causa de um tempo esgotado na abertura.

Tudo o que a carreira faz é para um jogador só. Sua corrida é escrita no Custom Race do próprio Automobilista 2 e o resultado é lido de volta de lá, então nada disso encosta em lobbies online, e não há cooperativo nem carreira compartilhada planejados. [Limitações conhecidas](PT-Known-Limitations)

## Quem tem que abrir o jogo é o app

Aperte **Play**. O app coloca o arquivo de ponte na sua pasta do Automobilista 2, abre o jogo pela Steam e fica conversando com ele. Abrir o AMS2 por conta própria, pela Steam ou por um atalho, dá o AMS2 puro, sem mod: o Windows só lê aquele arquivo quando o jogo inicia, então um jogo já aberto não pode ser alcançado depois. Não existe ajuste que mude isso, e o botão oferece **Restart AMS2** no lugar. [Conectar com o AMS2](PT-Linking-With-AMS2)

Dois ajustes dentro do jogo precisam estar certos. A **Shared Memory** tem que estar em **Project CARS 2** nas opções de sistema do jogo, com um reinício depois — sem isso o mod nunca vê a sua corrida começar nem terminar, então nada é pontuado. E o AMS2 tem que rodar em janela sem bordas, porque o app cobre a janela do jogo enquanto você cuida da carreira e devolve a tela quando você vai dirigir. O assistente de primeira execução confere os dois. [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)

**AMS2 didn't start in time.** não é o fim da tentativa. O app espera uns dois minutos, e as causas de sempre são do lado da Steam: uma atualização, uma construção de shaders depois de um patch do jogo, um disco frio, ou o seletor de inicialização da própria Steam aberto esperando uma resposta que ninguém deu. Deixe o app aberto — ele se conecta quando o jogo finalmente responder.

**Connecting…** por um tempo não significa nada sozinho, porque o AMS2 demora muito mais que alguns segundos para chegar ao menu principal dele, e em VR demora mais ainda. Só trate como problema real depois que o jogo já estiver parado no menu principal faz um tempo. A única causa que vale conhecer é que uma única cópia do jogo pode segurar a conexão: com dois AMS2 abertos, nenhum dos dois conecta. [Resolvendo problemas](PT-Troubleshooting)

## Preparando a corrida

Enquanto o mod escreve a sua corrida, não encoste no mouse, no teclado nem no volante até a cobertura sair. Um clique seu cai no mesmo menu e desfaz tudo. Depois, leia a etiqueta em vez de olhar de relance.

| Etiqueta | O que fazer |
|---|---|
| **ALL SET** | Largue. Vários valores só aparecem na tela do Custom Race quando a corrida carrega, então não "corrija" nada. |
| **CHECK THE SETUP** | Parte não entrou, e a linha embaixo nomeia os grupos. **CAR** ou **TRACK** ali quer dizer que a corrida não é a que o seu calendário diz. Saia fora e comece de novo. |
| **SHARED MEMORY OFF** | Esta corrida não vai contar de jeito nenhum. Ajuste no AMS2 e reinicie o jogo antes de dirigir. |

Três coisas fazem uma preparação entrar pela metade: um preset deixado ativo no jogo, que filtra a lista de pistas e escreve as regras dele na mesma tela em que o mod escreve; um carro ou circuito que você mudou na mão nos menus do jogo entre uma abertura e outra; e, em VR, uma janela de desktop minimizada ou escondida enquanto o mod a conduz. Num fim de semana multiclasse, é esperado que **RIVALS** volte diferente — o jogo assume como os carros são divididos entre as classes.

O número que importa para saber quanto tempo você vai ficar na pista é o grandão embaixo de **RACE LENGTH**, não o cabeçalho da etapa: uma etapa de seis horas a 25% ainda é uma hora e meia. Encurtar uma corrida de calendário não custa nada, porque a bolsa é a da etapa, qualquer que seja a distância. Os eventos especiais são a exceção e avisam isso embaixo dos botões. Se o seletor estiver apagado, procure o selo dourado de cadeado no cabeçalho: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** e uma vaga de substituto aceita fixam a distância, enquanto **SET BY CONTRACT** e **CHAMPIONSHIP LIVERY** não fixam. [Clima e formato de corrida](PT-Weather-And-Race-Format) · [A tela de pré-corrida](PT-Pre-Race)

## Resultados que não chegam, e resultados que parecem errados

Cruzar a linha e sair da corrida são dois passos diferentes, e o app espera o segundo. Leia o título na tela de espera: **Race launched** quer dizer que a corrida ainda não foi pontuada; **Race scored** quer dizer que o seu resultado existe e ele está esperando você encerrar a sessão e voltar ao menu principal do jogo.

Uma corrida que não contou de jeito nenhum quase sempre é a **Shared Memory**. Antes da largada, a etiqueta no jogo teria dito **SHARED MEMORY OFF**. A outra causa é uma corrida que não é a que o app preparou — mude a pista ou a classe nos menus do próprio jogo depois de o mod ter escrito a sua corrida e o resultado é jogado fora. Isso vale para a corrida de calibração também, que é por que ela pode continuar sendo pedida depois de você já tê-la feito.

Voltar para a garagem é abandono, então você recebe **DNF** em vez da posição em que estava. Se terminou cedo, use o **Simulate to end** do próprio jogo antes de sair da sessão. As punições não são lidas: o mod observa contato, voltas invalidadas, bandeiras pretas e danos, então uma punição por excesso de velocidade nos boxes chega até você só pela posição em que você termina, e uma punição de tempo que o jogo aplica depois da bandeirada chega tarde demais para ser vista. [Como ler os seus resultados](PT-Reading-Your-Results) · [Limitações conhecidas](PT-Known-Limitations)

**P0** e zero pontos num campeonato em que você entrou não é temporada apagada. **MY CHAMPIONSHIPS** mostra a sua posição na tabela da série, e você não está nessa tabela até uma etapa dela ser apurada. Em **Times** (os tempos), um traço em **GAP** quer dizer "aqui não há diferença confiável" e nunca "voltado", e o registro guarda as suas últimas 80 corridas. [Championships](PT-Championships) · [Race Times](PT-Times)

## Dinheiro

Você começa com 20.000 créditos. Ficar quebrado não encerra uma carreira: o saldo não fica negativo, o botão de largar vira **Need · Cr N** e simplesmente não faz nada, e o prêmio de seguro da temporada é pulado em vez de cobrado, e depois cobrado quando você puder pagar.

Não dá para vender um carro. A aba **Garage** (a garagem) marca tudo o que você tem como **◆ Collectible** e não existe ação de venda em lugar nenhum. As cartas de patrocinador são a única coisa que você consegue transformar de volta em créditos, a 40% do que você colocou nelas — e entregar uma a uma equipe durante uma negociação destrói a carta em troca de nada, então venda em vez de dar de presente quando o que você precisa é caixa.

A loja de patrocinadores não é uma aba. Ela é um passo depois de **Results**, e só abre quando você termina entre os três primeiros da sua classe. Uma que você deixou para trás fica esperando: a aba **Sponsors** carrega **Shop pending from your last race — Open** até você usar. [A loja de patrocínio](PT-Card-Shop) · [Cartas de patrocinador](PT-Sponsor-Cards)

Duas contas costumam ser confundidas. A **Deductible** em **Results** é a sua franquia sobre os reparos daquele fim de semana, e ela cresce conforme a pancada que o carro levou. O **Insurance premium** no **Season end** é o anual, cobrado uma vez por cada contrato que você tem quando o ano vira — incluindo uma vaga assinada na janela de transferências que ainda não correu nenhuma etapa, que é por que um dano pode parecer cobrado num carro que você nunca dirigiu.

Uma série que parece não pagar nada normalmente tem um problema de carro, não de bolsa. As categorias de época e os protótipos de ponta rodam com bolsas magras de propósito: alugar ali pode custar mais do que vencer paga, e a mesma série vira lucrativa num carro seu. Vale fazer a mesma conta antes de um evento especial, onde a bolsa encolhe na mesma proporção da distância de corrida que você escolher e o aluguel não encolhe. [Dinheiro](PT-Money) · [Eventos especiais](PT-Special-Events)

## Contratos, ofertas e calendário

Não existe uma aba Market. As ofertas estão em **Paddock** → **OPPORTUNITIES**, e todo botão de "vá ver as ofertas" no app leva para lá.

Dois botões dizem candidatar-se e fazem coisas opostas. O **Apply** numa vaga em **THE PADDOCK** inscreve você na disputa por ela: não custa nada, não assina nada e é resolvido em dezembro, que é por que você pode se candidatar a uma vaga cujo requisito você não cumpre. O **APPLY** de dentro de uma oferta assina o contrato na hora, e é o mesmo botão que aparece como **ACCEPT CONTRACT** quando foi a equipe que veio até você. Uma recusa é sempre nomeada na tela — **The signing window is closed**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first** e as demais. [As ofertas](PT-Offers) · [Negociar](PT-Negotiating)

As equipes só assinam entre 1º de setembro e a semana de decisão, em 15 de dezembro, e dentro dessa janela elas estão contratando para a temporada seguinte. Assine em outubro e você termina o ano corrente na vaga que já tem. O seu primeiro ano de carreira é a exceção: ele começa na pré-temporada com a janela já aberta, e a semana de decisão dele cai em 15 de fevereiro. Fora da janela, **OPPORTUNITIES** fica vazia de propósito e avisa isso.

O relógio só anda quando você o move, e ele nunca anda para trás. Correr uma etapa leva a data até aquela etapa; todo o resto passa por um salto que nomeia o que você vai perder antes de mover qualquer coisa. Uma etapa perdida em que você estava inscrito é um DNF na classificação e, sob contrato, custa Rating e pesa contra você no fim do ano.

Rescindir um contrato encerra o acordo, não a inscrição. Aquelas etapas continuam no seu calendário até o ano virar, e faltar a elas continua escrevendo um DNF. Cada contrato tem o próprio botão **Terminate contract** em **MY CONTRACTS**; não existe um botão único que encerre todos. Duas etapas no mesmo dia em circuitos diferentes se chocam, e uma delas vira DNF qualquer que seja a que você correr — a caixa **Schedule conflict** avisa isso antes de você largar. Sob qualquer contrato assinado, o carro e a pintura são da equipe, marcados como **SET BY CONTRACT** na tela de pré-corrida. [Contratos](PT-Contracts) · [O mercado de pilotos](PT-The-Driver-Market) · [O relógio e o calendário](PT-The-Clock-And-The-Calendar)

## A IA e o pelotão ao seu redor

O **Career pace** (o ritmo da carreira), a escolha entre Easy / Normal / Hard que você faz ao criar a carreira, escala em um quarto para mais ou para menos o dinheiro, o REP e o XP que você ganha. Ele não mexe na IA. É fixo pela vida daquela carreira, e as **Settings** mostram só para leitura.

O nível da IA é um bloco separado nas **Settings**, na escala de 70 a 120 do próprio AMS2. O **Medium** nunca desce de 80, porque 80 é o piso da faixa dele; o **Easy** é o preset que roda abaixo disso, e **Adaptive** e **Fixed** chegam aos 70. Num preset, o número vem do nível da série em que você entra, então uma série de nível baixo continua tranquila por mais alta que a faixa esteja — o **Fixed** é o modo que roda exatamente o número que você digitar, em todo lugar. Nada na virada do ano levanta nada disso.

No **Adaptive**, o número grande do cartão é o seu nível — a média entre as suas categorias mais o seu **Manual trim** —, enquanto uma corrida roda no número da própria categoria, que é por que o app e o jogo podem discordar. Passe o cursor sobre o número e leia o **BY CATEGORY**.

Agressividade em **Low** não desarma o pelotão. Ela reduz o quanto todo mundo ataca e defende; o rival escrito como agressivo continua sendo o carro mais agressivo lá fora, e acima de **Medium** o jogo achata todos os pilotos no mesmo valor. Uma corrida ignora o ajuste por completo: um **Superlicense Test** (o teste de superlicença) sempre roda no máximo. [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)

Os pilotos na pista são os que o jogo leu quando iniciou. Quando uma assinatura ou uma aposentadoria os deixa desatualizados, o app avisa com **The grids on track are out of date** e um botão **Restart AMS2 now**. Se você não reconhece nenhum dos nomes, o grid foi descartado em vez de ficar velho, e um pacote de pinturas que renomeou as pinturas para as quais o grid aponta é o motivo de sempre. Seus arquivos próprios de IA nunca são destruídos: na primeira vez que o mod encosta numa classe, ele guarda o seu arquivo de lado, e o **Restore originals** devolve todos. Essa restauração vale até a próxima abertura, porque o **Play** escreve os grids de novo. [Rivais e grids](PT-Rivals-And-Grids)

## Conteúdo, skins e eventos

Um carro que some da **Garage** na primeira vez que você conecta não foi apagado. Antes de o AMS2 ter rodado uma vez ao lado do app, nada é filtrado; a primeira leitura da sua instalação retira o que você não pode usar. **Settings** → **Content & DLC** → **Manage** nomeia o pacote e diz qual dos três motivos se aplica — **Not detected**, **Not in your Steam account**, ou uma linha que você mesmo colocou em **Off**. [Garage](PT-Garage) · [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)

Um pacote de skins que não mostra **INSTALLED** está sendo julgado pelas pinturas que ele encontra no seu jogo, não pelo arquivo que você largou na pasta. Reinicie o AMS2 primeiro, porque o jogo só lê pinturas na abertura. Ter o 7-Zip instalado importa apenas para descompactar o arquivo, e o app diz isso com todas as letras quando ele falta. [Skins](PT-Skins) · [Pinturas e pacotes de skins](PT-Skins-And-Liveries)

Os eventos especiais rodam no relógio do mundo real, não na data da sua carreira, então adiantar o relógio não abre nem fecha nenhum. Só um cartão **LIVE** é clicável; **NEEDS {PRODUCT}** quer dizer que o evento roda em conteúdo que você não tem e abre sozinho quando você tiver; um véu hachurado **SUPPORTER CONTENT** leva você ao Patreon em vez de à corrida. Os créditos são a única recompensa anunciada de antemão — a bolsa de REP aparece em **Results**, e o XP é pequeno de propósito, porque um evento é pontuado como uma corrida de nível de entrada. [Eventos especiais](PT-Special-Events)

## Dentro do headset

Dois botões vivem sendo confundidos. O **Game launch mode** é o que abre o jogo em VR — **Flat** ou **VR**, com a escolha de runtime ao lado como **SteamVR**, **Oculus VR** ou **Choose in Steam**. O **VR overlay panel** é outra coisa: o painel flutuante que mostra o app dentro do headset. Desligar o painel não impede você de jogar em VR, e ligá-lo não é o que faz o VR funcionar.

O painel começa quando você aperta **Play**, não quando abre o app, então a ordem que funciona é apertar **Play** e colocar o headset enquanto o jogo carrega. Ele aparece nos menus e se recolhe enquanto você dirige, e nada o traz de volta enquanto você está na pista. O **Choose in Steam** é o caminho de que a compensação de motion rig precisa, e ele não prepara nada dentro do headset, porque o app não tem como saber em qual opção você clicou no seletor da própria Steam. [Jogando em VR](PT-Playing-In-VR) · [Navegando sem mouse](PT-Navigating-Without-A-Mouse) · [Resolvendo problemas em VR](PT-VR-Troubleshooting)

## O seu save, atualizações e ajuda

Sua carreira mora em `%LOCALAPPDATA%\ZeroToApex`, não dentro do save do AMS2, e as atualizações nunca encostam nela. Você pode ter três carreiras ao mesmo tempo, uma por slot, cada uma com o próprio dinheiro, contratos e dificuldade por categoria. Faça backup fechando o jogo e copiando a pasta dela para fora da pasta de saves. [Onde fica o seu save](PT-Where-Your-Save-Lives)

O app procura uma versão nova toda vez que abre. O **Later** esconde aquele painel até a próxima vez que você abrir o app, em vez de recusar para sempre, e o **Install now** baixa, instala e reinicia o app para você. Reinicie o AMS2 depois também, para o jogo reler os grids. [Versões e atualizações](PT-Versions-And-Updates)

Desinstalar deixa as suas carreiras em paz, a menos que você marque **Delete the application data** na página de confirmação do desinstalador. Ele devolve os seus arquivos originais de IA e remove o arquivo pelo qual ele carrega; no que ele deliberadamente não encosta é na pasta de pinturas do jogo, porque aquelas pinturas são conteúdo do jogo e pacotes de outras pessoas moram ali. [Atualizar e desinstalar](PT-Updating-And-Uninstalling)

O app está em inglês e espanhol, alternados pelo botão **EN**/**ES** na barra de cima. A página [Ajudando com o seu idioma](PT-Helping-With-Your-Language) fala sobre acrescentar outro idioma.

Quando você for reportar algo, os arquivos a anexar são os que estão atrás de **Settings** → **Support** → **View log**, e a versão a citar está em **Settings** → **Updates**, na linha **Current version:**. Cada tentativa de abertura, cada cobrança, cada mudança de dificuldade e cada conexão perdida é escrita naquela pasta. [Reportando um bug](PT-Reporting-A-Bug)

## Se algo parecer errado

- **"Ganho toda corrida sem dirigir e os resultados parecem falsos"** - o **Race simulation (debug)** está ligado. Procure o selo âmbar **SIM** na barra de cima; o botão está em **Settings** → **App preferences**, com uma cópia na tela **Play**.
- **"Minhas abas sumiram"** - elas se escondem enquanto uma corrida está no ar. O **Back** leva você de volta ao **Hub** (o início), e elas voltam quando o resultado chega.
- **"Estou travado na tela de tirar as mãos"** - ela nunca bloqueia: conta o tempo e dispara a corrida sozinha, e o **Continue** pula. O que travou está atrás dela, no jogo.
- **"Levei um DNF numa corrida em que eu nunca entrei"** - você estava inscrito nela. Um contrato inscreve você na temporada inteira ao assinar, e a inscrição sobrevive ao contrato.
- **"Duas corridas com dias de diferença e o app diz que se chocam"** - uma etapa ocupa o fim de semana dela, não só a data, e quanto maior a categoria, mais do fim de semana ela toma.
- **"Assinei duas vagas na mesma janela e elas se chocam o ano todo"** - o selo de conflito numa oferta só compara com temporadas em que você já está inscrito, e um acordo assinado dentro da janela não gera inscrição até o ano virar. Leia os avisos em **Race** e **Championships**.
- **"Não consigo mais escolher a minha pintura"** - um contrato fixa o carro e a pintura. O cabeçalho de pré-corrida diz **SET BY CONTRACT**.
- **"A classificação me conta duas vezes"** - as tabelas são arquivadas sob o nome que o jogo reporta, não o da sua ficha de piloto, então uma troca de nome divide as tabelas até o próximo fim de semana de corrida juntá-las de volta.
- **"Tenho a superlicença e as etapas continuam trancadas"** - aquele campeonato também é um grid fechado. A licença abre as ofertas dele; a vaga ainda vem de um contrato. [Superlicenças](PT-Superlicenses)
- **"Uma etapa do calendário recusa o clique"** - procure por **By invitation**, **Requires superlicense**, **Requires DLC** ou **One race per day** no cartão.
- **"P4 está arquivado abaixo de P3"** - correto. As classes de protótipo contam de trás para frente, então P4 é a de entrada. Leia o nível na coluna, em **Tree**.
- **"Todo carro no app parece igual"** - as fotos dos carros são feitas a partir da sua própria cópia do jogo e você pulou aquele passo. **Settings** → **Game assets** → **Regenerate**.
- **"Tem safety car em toda corrida"** - o **Safety car / Full Course Yellow** vem em **On** e força a regra no calendário inteiro. **Off** tira.
- **"Meus pneus nunca desgastam"** - o **Tyre wear** está em **Off**, então quem está valendo é o seu próprio ajuste do Automobilista 2. Com ele em **On**, uma corrida de distância cheia roda desgaste autêntico.
- **"Não aparece nada dentro do jogo: sem cobertura, sem etiqueta"** - alguma coisa está envolvendo o renderizador do jogo, e o Smooth Motion da NVIDIA é o caso conhecido. O log de suporte nomeia.
- **"O app está cobrindo a janela do meu jogo"** - isso é o modo de gestão, e é por isso que o AMS2 tem que rodar em janela sem bordas. Ele sai de cena sozinho quando uma corrida começa.
- **"O app se fecha sozinho sem caixa de erro"** - rode a versão atual uma vez, deixe fechar e mande o log de pânico da pasta de logs junto com o seu relato.

## Veja também

- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)
- [Sua primeira corrida, do início ao fim](PT-Your-First-Race-Start-To-Finish)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Como ler os seus resultados](PT-Reading-Your-Results)
- [Dinheiro](PT-Money)
- [Contratos](PT-Contracts)
- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Reportando um bug](PT-Reporting-A-Bug)

---

[English](FAQ) · [Español](ES-FAQ) · **Português** · [Italiano](IT-FAQ) · [Deutsch](DE-FAQ) · [Français](FR-FAQ) · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
