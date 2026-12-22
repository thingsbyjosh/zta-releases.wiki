# Perguntas frequentes

Respostas curtas para o que mais perguntam, cada uma apontando para a página que trata do assunto a fundo.

## Rating e REP são dois números

Embaixo do seu nome, no canto superior direito de todas as telas, o app imprime **RATING** e um número de quatro dígitos. Esse é o seu nível esportivo, aquele pelo qual uma equipe te mede.

Os seus pontos de reputação são outro número. Começam em 0, ficam em dois ou três dígitos por muito tempo e aparecem em **Resultados** como o cartão **REP**, ao lado do cartão **ELO**, cada um com o próprio antes, depois e variação.

Saber qual é qual decide como você lê uma exigência. Uma exigência de quatro dígitos está pedindo Rating. Uma vaga travada com **Requires Title reputation (REP 400)** está pedindo pontos de reputação.

Nenhum dos dois abre categorias. O seu nível de carreira faz isso, o XP o sobe, e cada nível também pede uma licença de corrida. [Glossário](PT-Glossary) os separa e diz o que move cada um.

## Do que a versão 0.8.3 precisa?

Automobilista 2 **1.7.0** (builds 1.7.0.24 e 1.7.0.25). Em builds mais antigas o app responde **Versão do AMS2 não suportada**. Se você fica no branch `previousbuild` da Steam, mantenha o Zero to Apex 0.8.2. Faça backup de `%LocalAppData%\ZeroToApex\saves` antes de instalar, não abra de novo com a 0.8.2 uma carreira atualizada, e depois vá em **Ajustes** → **Assets do jogo** → **Regenerar**. [Versões e atualizações](PT-Versions-And-Updates)

## Licenças de piloto

A partir da 0.8.3 você ganha licenças correndo, desde a licença National até as superlicenças, e os pilotos da IA também precisam delas. **Perfil** → **Licenças de piloto** mostra o que você tem, o que vem a seguir e o que está para expirar. Uma equipe que não pode te contratar diz qual licença falta. Carreiras que você já tem recebem as licenças que os resultados delas renderam. Os campeonatos Formula anteriores a 2015 não precisam de nenhuma: compre o carro e pague a corrida. [Glossário](PT-Glossary) tem os requisitos.

## Níveis do Patreon

Apoiadores em níveis superiores são reconhecidos a partir da 0.8.3. Saia do Patreon no app (**Desconectar**) e conecte de novo para atualizar o seu nível.

## Antes de instalar

Você precisa de Windows 10 ou 11 em 64 bits e do Automobilista 2 comprado pela Steam e aberto ao menos uma vez, para que o jogo já tenha criado a pasta de usuário dele. Linux, Proton e Steam Deck não têm suporte e não são testados. A página [Requisitos e compatibilidade](PT-Requirements-And-Compatibility) explica por que essa resposta é mais firme do que "é só um app de Windows".

Você não precisa de todos os DLC. Em **Árvore**, as categorias que precisam de conteúdo pago têm uma etiqueta roxa **DLC**; o resto roda com o conteúdo que o jogo já te deu. Um circuito que falta não cancela a etapa, ele a muda de lugar, e o cartão em **Corridas** diz isso com **⇄ swapped**; uma categoria sem nenhum carro utilizável é travada, com **Requer DLC** e o nome do pacote. [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)

Triple screen tem suporte. O que trava um rig de três telas quase sempre é o modo de exibição por trás dele, porque essas configurações costumam ficar em tela cheia e o passo **Requisito de tela** do assistente de primeira execução não fica verde enquanto não ler janela sem bordas. O **Corrigir para mim** ajusta com o jogo fechado.

Antivírus às vezes reagem ao app, porque te dar um modo carreira significa acoplar uma camada ao jogo enquanto ele roda. O download é assinado e cada versão publica uma lista de hashes SHA-256, para você conferir o arquivo antes de rodar. Se decidir criar uma exceção, três pastas cobrem o que o app toca: a pasta onde você instalou, `%LOCALAPPDATA%\ZeroToApex` e a pasta do jogo Automobilista 2. [Instalação](PT-Installing) tem a ordem completa a seguir, quarentena primeiro. O antivírus tem uma tela própria, **Ponte do AMS2 não iniciada**, então ele nunca é a causa de um timeout de largada.

Tudo o que a carreira faz é para um jogador só. Sua corrida é escrita no Custom Race do próprio Automobilista 2 e o resultado é lido de volta de lá, então nada disso encosta em lobbies online, e não há cooperativo nem carreira compartilhada planejados. [Limitações conhecidas](PT-Known-Limitations)

## Quem tem que abrir o jogo é o app

Aperte **Jogar**. O app coloca o arquivo de ponte na sua pasta do Automobilista 2, abre o jogo pela Steam e fica conversando com ele. Abrir o AMS2 por conta própria, pela Steam ou por um atalho, dá o AMS2 puro, sem mod: o Windows só lê aquele arquivo quando o jogo inicia, então um jogo já aberto não pode ser alcançado depois. Não existe ajuste que mude isso, e o botão oferece **Reiniciar o AMS2** no lugar. [Conectar com o AMS2](PT-Linking-With-AMS2)

Dois ajustes dentro do jogo precisam estar certos. A **Shared Memory** tem que estar em **Project CARS 2** nas opções de sistema do jogo, com um reinício depois — sem isso o mod nunca vê a sua corrida começar nem terminar, então nada é pontuado. E o AMS2 tem que rodar em janela sem bordas, porque o app cobre a janela do jogo enquanto você cuida da carreira e devolve a tela quando você vai dirigir. O assistente de primeira execução confere os dois. [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)

**O AMS2 não iniciou a tempo.** não é o fim da tentativa. O app espera uns dois minutos, e as causas de sempre são do lado da Steam: uma atualização, uma construção de shaders depois de um patch do jogo, um disco frio, ou o seletor de inicialização da própria Steam aberto esperando uma resposta que ninguém deu. Deixe o app aberto — ele se conecta quando o jogo finalmente responder.

**Conectando…** por um tempo não significa nada sozinho, porque o AMS2 demora muito mais que alguns segundos para chegar ao menu principal dele, e em VR demora mais ainda. Só trate como problema real depois que o jogo já estiver parado no menu principal faz um tempo. A única causa que vale conhecer é que uma única cópia do jogo pode segurar a conexão: com dois AMS2 abertos, nenhum dos dois conecta. [Resolvendo problemas](PT-Troubleshooting)

## Preparando a corrida

Enquanto o mod escreve a sua corrida, não encoste no mouse, no teclado nem no volante até a cobertura sair. Um clique seu cai no mesmo menu e desfaz tudo. Depois, leia a etiqueta em vez de olhar de relance.

| Etiqueta | O que fazer |
|---|---|
| **ALL SET** | Largue. Vários valores só aparecem na tela do Custom Race quando a corrida carrega, então não "corrija" nada. |
| **CHECK THE SETUP** | Parte não entrou, e a linha embaixo nomeia os grupos. **Carro** ou **Circuito** ali quer dizer que a corrida não é a que o seu calendário diz. Saia fora e comece de novo. |
| **SHARED MEMORY OFF** | Esta corrida não vai contar de jeito nenhum. Ajuste no AMS2 e reinicie o jogo antes de dirigir. |

Três coisas fazem uma preparação entrar pela metade: um preset deixado ativo no jogo, que filtra a lista de pistas e escreve as regras dele na mesma tela em que o mod escreve; um carro ou circuito que você mudou na mão nos menus do jogo entre uma abertura e outra; e, em VR, uma janela de desktop minimizada ou escondida enquanto o mod a conduz. Num fim de semana multiclasse, é esperado que **Rivais** volte diferente — o jogo assume como os carros são divididos entre as classes.

O número que importa para saber quanto tempo você vai ficar na pista é o grandão embaixo de **Duração**, não o cabeçalho da etapa: uma etapa de seis horas a 25% ainda é uma hora e meia. Encurtar uma corrida de calendário não custa nada, porque a bolsa é a da etapa, qualquer que seja a distância. Os eventos especiais são a exceção e avisam isso embaixo dos botões. Se o seletor estiver apagado, procure o selo dourado de cadeado no cabeçalho: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** e uma vaga de substituto aceita fixam a distância, enquanto **SET BY CONTRACT** e **Pintura do campeonato** não fixam. [Clima e formato de corrida](PT-Weather-And-Race-Format) · [A tela de pré-corrida](PT-Pre-Race)

## Resultados que não chegam, e resultados que parecem errados

Cruzar a linha e sair da corrida são dois passos diferentes, e o app espera o segundo. Leia o título na tela de espera: **Corrida lançada** quer dizer que a corrida ainda não foi pontuada; **Corrida registrada** quer dizer que o seu resultado existe e ele está esperando você encerrar a sessão e voltar ao menu principal do jogo.

Uma corrida que não contou de jeito nenhum quase sempre é a **Shared Memory**. Antes da largada, a etiqueta no jogo teria dito **SHARED MEMORY OFF**. A outra causa é uma corrida que não é a que o app preparou — mude a pista ou a classe nos menus do próprio jogo depois de o mod ter escrito a sua corrida e o resultado é jogado fora. Isso vale para a corrida de calibração também, que é por que ela pode continuar sendo pedida depois de você já tê-la feito.

Voltar para a garagem é abandono, então você recebe **DNF** em vez da posição em que estava. Se terminou cedo, use o **Simulate to end** do próprio jogo antes de sair da sessão. As punições não são lidas: o mod observa contato, voltas invalidadas, bandeiras pretas e danos, então uma punição por excesso de velocidade nos boxes chega até você só pela posição em que você termina, e uma punição de tempo que o jogo aplica depois da bandeirada chega tarde demais para ser vista. [Como ler os seus resultados](PT-Reading-Your-Results) · [Limitações conhecidas](PT-Known-Limitations)

**P0** e zero pontos num campeonato em que você entrou não é temporada apagada. **MY CHAMPIONSHIPS** mostra a sua posição na tabela da série, e você não está nessa tabela até uma etapa dela ser apurada. Em **Tempos**, um traço em **GAP** quer dizer "aqui não há diferença confiável" e nunca "voltado", e o registro guarda as suas últimas 80 corridas. [Championships](PT-Championships) · [Race Times](PT-Times)

## Dinheiro

Você começa com 20.000 créditos. Ficar quebrado não encerra uma carreira: o saldo não fica negativo, o botão de largar vira **Need · Cr N** e simplesmente não faz nada, e o prêmio de seguro da temporada é pulado em vez de cobrado, e depois cobrado quando você puder pagar.

Você pode vender os carros que tem, na **Garagem**. Um carro é vendido por uma fração do preço que cai com a distância que você correu nele, e paga de acordo com o que você pagou. Não dá para vender um carro inscrito numa corrida ainda não encerrada, o único carro que cobre um contrato ativo, ou um presente. Carros comprados antes da 0.8.3 continuam sendo revendidos do jeito antigo.

A loja de patrocinadores não é uma aba. É um passo depois de **Resultados** e só abre quando você termina no top 3 da sua classe. Uma que você deixou para trás espera: **Patrocinadores** mostra **Loja pendente da sua última corrida — Abrir** até você usá-la. [A loja de patrocínio](PT-Card-Shop) · [Cartas de patrocinador](PT-Sponsor-Cards)

Duas contas se confundem. A **Deductible** em **Resultados** é a sua franquia sobre os consertos daquele fim de semana, e cresce com a força da batida no carro. O **Insurance premium** no **Season end** é a conta anual, cobrada pelos seus contratos na virada do ano.

Uma série que parece não pagar nada geralmente tem um problema de carro, não de prêmio. As categorias de época e os protótipos de ponta correm com prêmios magros de propósito: alugar ali pode custar mais do que vencer paga, e a mesma série dá lucro num carro que é seu. Vale fazer a mesma conta antes de um evento especial. [Dinheiro](PT-Money) · [Eventos especiais](PT-Special-Events)

## Contratos, ofertas e calendário

Não há aba Market nem mesa de negociação. Tudo sobre vagas mora no **Paddock**, em quatro abas: **Ofertas** (o que uma equipe propõe, você assina ou recusa), **Procura-se piloto** (vagas abertas às quais você se candidata contra outros), **Meus contratos** e **O paddock**.

Candidatar-se te põe numa lista curta e a equipe decide depois de duas das suas corridas ou três semanas, o que vier primeiro. Se ela pedir um teste, vencê-lo te dá a vaga. Uma recusa diz o motivo, inclusive uma licença que falta.

Cada campeonato abre a própria janela de transferências quando faltam três etapas e a fecha duas semanas depois da etapa final. A sua primeira temporada começa com ofertas depois da corrida de calibração.

O relógio só anda quando você o move, e nunca volta. Entrar numa etapa que está a semanas de distância avança o tempo dia a dia, depois de uma confirmação que diz quais etapas você vai perder e quais ofertas vencem no caminho. **Avançar o tempo** também tem **+1 dia** e **+1 semana**.

Pular uma etapa de uma série contratada conta como ausência, até três: o aviso mostra quantas você tem, e no limite a equipe encerra o contrato, cobra a multa rescisória e tira reputação sua. Entrar no meio da temporada fecha as etapas anteriores sem contá-las. Duas etapas no mesmo dia entram em conflito. Sob contrato o carro e a pintura são da equipe, marcados **SET BY CONTRACT** na tela de pré-corrida. [Contratos](PT-Contracts) · [The Driver Market](PT-The-Driver-Market) · [O relógio e o calendário](PT-The-Clock-And-The-Calendar)

## A IA e o pelotão ao seu redor

O **Ritmo da carreira**, a escolha Fácil / Normal / Difícil feita ao criar a carreira, escala o dinheiro, a REP e o XP que você ganha em um quarto para mais ou para menos. Não mexe na IA. Você pode mudá-lo depois em **Ajustes**, e ele vale a partir do próximo resultado.

O nível da IA é um bloco separado nos **Ajustes**, na escala de 70 a 120 do próprio AMS2. O **Média** nunca desce de 80, porque 80 é o piso da faixa dele; o **Fácil** é o preset que roda abaixo disso, e **Adaptive** e **Fixed** chegam aos 70. Num preset, o número vem do nível da série em que você entra, então uma série de nível baixo continua tranquila por mais alta que a faixa esteja — o **Fixed** é o modo que roda exatamente o número que você digitar, em todo lugar. Nada na virada do ano levanta nada disso.

No **Adaptive**, o número grande do cartão é o seu nível — a média entre as suas categorias mais o seu **Manual trim** —, enquanto uma corrida roda no número da própria categoria, que é por que o app e o jogo podem discordar. Passe o cursor sobre o número e leia o **POR CATEGORIA**.

Agressividade em **Baixa** não desarma o pelotão. Ela reduz o quanto todo mundo ataca e defende; o rival escrito como agressivo continua sendo o carro mais agressivo lá fora, e acima de **Média** o jogo achata todos os pilotos no mesmo valor. Uma corrida ignora o ajuste por completo: um **TESTE DE SUPERLICENÇA** sempre roda no máximo. [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)

Quando os grids de pilotos mudam, o app os recarrega no jogo em execução, também depois de você sair de uma corrida antes do fim. Ele só pede para reiniciar se isso falhar, com **Os grids na pista estão desatualizados** e um botão **Reiniciar o AMS2 agora**. Se você não reconhece nenhum nome, o grid foi descartado em vez de ficar desatualizado, e um pacote de pinturas que renomeou as pinturas para as quais o grid aponta é a causa usual. Os seus próprios arquivos de Custom AI nunca são destruídos: na primeira vez que o mod toca numa classe, ele separa e guarda o seu arquivo, e **Restaurar originais** devolve todos. Essa restauração vale até a próxima abertura, porque **Jogar** escreve os grids de novo. [Rivais e grids](PT-Rivals-And-Grids)

## Conteúdo, skins e eventos

Um carro que some da **Garagem** na primeira vez que você conecta não foi apagado. Antes de o AMS2 ter rodado uma vez ao lado do app, nada é filtrado; a primeira leitura da sua instalação retira o que você não pode usar. **Ajustes** → **Conteúdo e DLC** → **Gerenciar** nomeia o pacote e diz qual dos três motivos se aplica — **Não detectado**, **Não está na sua conta Steam**, ou uma linha que você mesmo colocou em **Desligado**. [Garage](PT-Garage) · [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)

Um pacote de skins que não mostra **INSTALADO** está sendo julgado pelas pinturas que ele encontra no seu jogo, não pelo arquivo que você largou na pasta. Reinicie o AMS2 primeiro, porque o jogo só lê pinturas na abertura. Ter o 7-Zip instalado importa apenas para descompactar o arquivo, e o app diz isso com todas as letras quando ele falta. [Skins](PT-Skins) · [Pinturas e pacotes de skins](PT-Skins-And-Liveries)

Os eventos especiais rodam no relógio do mundo real, não na data da sua carreira, então adiantar o relógio não abre nem fecha nenhum. Só um cartão **LIVE** é clicável; **NEEDS {PRODUCT}** quer dizer que o evento roda em conteúdo que você não tem e abre sozinho quando você tiver; um véu hachurado **CONTEÚDO SUPPORTER** leva você ao Patreon em vez de à corrida. Os créditos são a única recompensa anunciada de antemão — a bolsa de REP aparece em **Resultados**, e o XP é pequeno de propósito, porque um evento é pontuado como uma corrida de nível de entrada. [Eventos especiais](PT-Special-Events)

## Dentro do headset

Dois botões vivem sendo confundidos. O **Modo de lançamento** é o que abre o jogo em VR — **Tela plana** ou **VR**, com a escolha de runtime ao lado como **SteamVR**, **Oculus VR** ou **Escolher no Steam**. O **Painel overlay em VR** é outra coisa: o painel flutuante que mostra o app dentro do headset. Desligar o painel não impede você de jogar em VR, e ligá-lo não é o que faz o VR funcionar.

O painel começa quando você aperta **Jogar**, não quando abre o app, então a ordem que funciona é apertar **Jogar** e colocar o headset enquanto o jogo carrega. Ele aparece nos menus e se recolhe enquanto você dirige, e nada o traz de volta enquanto você está na pista. O **Escolher no Steam** é o caminho de que a compensação de motion rig precisa, e ele não prepara nada dentro do headset, porque o app não tem como saber em qual opção você clicou no seletor da própria Steam. [Jogando em VR](PT-Playing-In-VR) · [Navegando sem mouse](PT-Navigating-Without-A-Mouse) · [Resolvendo problemas em VR](PT-VR-Troubleshooting)

## O seu save, atualizações e ajuda

Sua carreira mora em `%LOCALAPPDATA%\ZeroToApex`, não dentro do save do AMS2, e as atualizações nunca encostam nela. Você pode ter três carreiras ao mesmo tempo, uma por slot, cada uma com o próprio dinheiro, contratos e dificuldade por categoria. Faça backup fechando o jogo e copiando a pasta dela para fora da pasta de saves. [Onde fica o seu save](PT-Where-Your-Save-Lives)

O app procura uma versão nova toda vez que abre. O **Mais tarde** esconde aquele painel até a próxima vez que você abrir o app, em vez de recusar para sempre, e o **Instalar agora** baixa, instala e reinicia o app para você. Reinicie o AMS2 depois também, para o jogo reler os grids. [Versões e atualizações](PT-Versions-And-Updates)

Desinstalar deixa as suas carreiras em paz, a menos que você marque **Delete the application data** na página de confirmação do desinstalador. Ele devolve os seus arquivos originais de IA e remove o arquivo pelo qual ele carrega; no que ele deliberadamente não encosta é na pasta de pinturas do jogo, porque aquelas pinturas são conteúdo do jogo e pacotes de outras pessoas moram ali. [Atualizar e desinstalar](PT-Updating-And-Uninstalling)

O app está disponível em treze idiomas: inglês, espanhol, alemão, francês, italiano, português (Portugal e Brasil), russo, coreano, chinês simplificado, turco, polonês e húngaro. Escolha o seu pela bandeira na barra superior. [Ajudando com o seu idioma](PT-Helping-With-Your-Language) explica como consertar uma tradução ou acrescentar outra.

Quando você for reportar algo, os arquivos a anexar são os que estão atrás de **Ajustes** → **Suporte** → **Ver registro**, e a versão a citar está em **Ajustes** → **Atualizações**, na linha **Current version:**. Cada tentativa de abertura, cada cobrança, cada mudança de dificuldade e cada conexão perdida é escrita naquela pasta. [Reportando um bug](PT-Reporting-A-Bug)

## Se algo parecer errado

- **"Ganho todas as corridas sem pilotar e os resultados parecem falsos"** - **Simulação de corrida (debug)** está ligada. Procure o selo âmbar **SIM** na barra superior; a chave fica em **Ajustes** → **Preferências do app**, com uma cópia na tela **Jogar**.
- **"Minhas abas sumiram"** - elas se escondem enquanto uma corrida é lançada. **Voltar** te devolve ao **Início**, e elas voltam quando o resultado entra.
- **"Estou preso na tela sem as mãos"** - ela nunca bloqueia: conta regressivamente e dispara a corrida sozinha, e **Continuar** a pula. O que está parado fica atrás dela, no jogo.
- **"Levei um DNF de uma corrida em que nunca entrei"** - você estava inscrito nela. Um contrato te inscreve na temporada para a qual você assina.
- **"Duas corridas com dias de diferença e o app chama de conflito"** - uma etapa ocupa o fim de semana dela, não só a data, e quanto maior a categoria, mais do fim de semana ela toma.
- **"Não consigo mais escolher a minha pintura"** - um contrato fixa o carro e a pintura. O cabeçalho do pré-corrida diz **SET BY CONTRACT**.
- **"A classificação me conta duas vezes"** - as tabelas são arquivadas sob o nome que o jogo informa, não o do seu cartão de piloto. Depois de renomear, o mod junta as suas linhas; veja [Limitações conhecidas](PT-Known-Limitations).
- **"Tenho a superlicença e as etapas continuam travadas"** - aquele campeonato também é um grid fechado. A licença o abre; a vaga continua vindo de um contrato. [Superlicenças](PT-Superlicenses)
- **"Uma etapa do calendário recusa o clique"** - procure **Por convite**, **Requer superlicença**, **Requer DLC** ou **Uma corrida por dia** no cartão.
- **"P4 aparece abaixo de P3"** - está certo. As classes de protótipo contam para trás, então P4 é a de entrada. Leia o nível pela coluna em **Árvore**.
- **"Todos os carros no app parecem iguais"** - as fotos dos carros são geradas a partir da sua própria cópia do jogo e você pulou essa etapa. **Ajustes** → **Assets do jogo** → **Regenerar**.
- **"Há safety car em toda corrida"** - **Safety car / Full Course Yellow** vem em **Sim** por padrão e força a regra em todo o calendário. **Não** a remove.
- **"Meus pneus nunca gastam"** - **Desgaste de pneus** em **Herdado** significa que o que está rodando é a sua própria configuração do Automobilista 2. Com **Sim**, o mod escala o desgaste para corridas mais curtas.
- **"Nada aparece dentro do jogo: sem capa, sem pílula"** - algo está envolvendo o renderizador do jogo, sendo o Smooth Motion da NVIDIA o caso conhecido. O registro de suporte o nomeia.
- **"O app está cobrindo a janela do meu jogo"** - é o modo de gestão, e é por isso que o AMS2 precisa rodar sem bordas. Ele sai da frente sozinho quando uma corrida é lançada.
- **"O app fecha sozinho sem nenhuma caixa de erro"** - rode a versão atual uma vez, deixe fechar e envie o log de panic da pasta de logs junto com o seu relato.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
