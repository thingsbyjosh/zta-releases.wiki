# Resolvendo problemas

Os problemas que as pessoas realmente reportam, o que cada um é e o que fazer a respeito. Onde outra página cobre o assunto por inteiro, esta aqui nomeia e manda você para lá.

## Comece pelo log

**Settings** (as configurações) → **Support** → **View log** abre `%LOCALAPPDATA%\ZeroToApex\logs`. Dois arquivos moram ali, `zta_support.log` e `zta_engine.log`, e um relato precisa dos dois.

Está tudo neles: cada tentativa de abrir o jogo, cada pasta encontrada ou faltando na inicialização, cada corrida apurada, cada compra, cada mudança de dificuldade e cada comando que o app mandou e o jogo recusou, com o motivo escrito por extenso. Entra uma linha quando você abre a corrida de calibração, a loja de cartas, o pré-corrida de um evento, a criação de piloto, uma negociação, os seus resultados ou a virada de temporada, para que uma falha possa ser situada no fluxo. Erros dentro do app também entram, até trinta por sessão, e passando disso o log avisa que parou de registrá-los. Uma foto que não carrega deixa registrado o caminho exato que falhou.

Leia antes de escrever qualquer coisa. Várias falhas nomeiam a própria solução ali, em texto claro: qual pacote de pinturas jogou o seu grid fora, qual programa está sentado em cima do renderizador do jogo, quais ajustes de corrida não entraram. Metade desta página termina em "leia o log" porque o log conhece causas que a tela não tem como mostrar. A página [Reportando um bug](PT-Reporting-A-Bug) cobre o que mais enviar.

Anote o caminho da pasta. É ele que importa nos dias em que o app nem chega perto de abrir as **Settings**.

## O app em si

**Something went wrong** (algo deu errado) — *o app encontrou um erro inesperado. Ele foi registrado no log de suporte (Settings, seção Support). Reiniciar costuma resolver.* — com um botão **Restart the app**. Essa é uma tela que não conseguiu ser desenhada, capturada para que o app não fique branco e mudo no lugar. Numa falha muito no começo, o texto aparece em inglês mesmo com o app em espanhol.

Um app que **se fecha sozinho, sem nenhuma caixa de erro**, sempre no mesmo ponto, é outro bicho, e a criação de piloto é onde isso costuma ser reportado. Esse caso não está resolvido. O que está resolvido é o silêncio: quando o lado nativo do app morre, ele escreve todo o detalhe técnico em `app_panic.log`, na pasta de logs, e deixa um ponteiro no log de suporte na descida. Se esse é o seu caso, rode a versão atual uma vez, deixe fechar e mande esse arquivo. Ele é a investigação inteira.

A janela reabre onde você deixou, no monitor em que você deixou e do tamanho que você deixou, e cai para um monitor conectado se aquele sumiu. Ou seja: um app que "não abriu" às vezes é um app que abriu numa tela para a qual você não estava olhando.

## Entrando no jogo

A conexão é feita pelo **Play** e por mais nada. A página [Conectar com o AMS2](PT-Linking-With-AMS2) tem a sequência completa. Estas são as cinco formas de dar errado.

**AMS2 didn't start in time.** (o AMS2 não abriu a tempo). O app espera uns dois minutos pelo jogo aparecer. Antivírus não é a causa deste caso — antivírus dá um painel diferente, logo abaixo. As causas são a Steam atualizando, uma reconstrução de shaders depois de um patch do AMS2, um disco frio e lento, ou o seletor de inicialização da própria Steam aberto esperando resposta. A mensagem também não é o fim da tentativa: o app continua escutando, então, se o jogo ainda está carregando, deixe quieto e o app abre sozinho quando o jogo responder.

**Ele fica em Connecting…, ou diz que não está conectado.** A conexão é uma conversa, e ela pode ser lenta, recusada ou já estar ocupada. Lenta é a mais comum. **AMS2 is running but not linked to the app. Press Link to attach.** aparece depois de alguns segundos sem resposta, e o Automobilista 2 demora muito mais que isso para chegar ao menu principal — então ver essa mensagem em cima das telas de carregamento do jogo não significa nada de errado. Em VR o motor pode demorar uns quinze segundos a mais ainda. Deixe: o app vem para a frente no momento em que o jogo responde, e ele reconecta sozinho se a ligação cair depois. Só trate como problema real quando o AMS2 já estiver parado no menu principal dele faz um tempo.

Recusada tem uma causa que vale conhecer: só uma cópia do jogo pode segurar a conexão. Um segundo Automobilista 2 já rodando com o mod ocupa o lugar, e o novo não tem com quem conversar. Feche todas as cópias e aperte **Play** uma vez. Reabrir ou recarregar o app, em contrapartida, é seguro — a conexão nova substitui a antiga em vez de entrar na fila —, e cada conexão é escrita no log de suporte no momento em que é feita.

**AMS2 bridge could not start.** (a ponte com o AMS2 não conseguiu subir). O antivírus levou os arquivos do mod. O painel lista três passos em ordem: **Open Windows Security > Virus & threat protection > Protection history and check whether Zero to Apex was quarantined.**, **Reinstall only from the official GitHub release, then verify the release SHA-256.** e **If it was blocked, submit the file to your security provider as a false positive.** A linha acima deles nomeia o que estava faltando — **The required Zero to Apex DLL is missing.**, **The Zero to Apex DLL is invalid or damaged.**, **Windows denied access while the AMS2 bridge was starting.** e mais uma dezena. Copie essa linha para o seu relato; ela é a diferença entre um arquivo apagado e um problema de permissão. A próxima seção cobre as exclusões.

**AMS2 version not supported.** (versão do AMS2 sem suporte). Seu jogo recebeu um patch e o mod ainda não acompanhou. **Check for a mod update** normalmente é a resposta. **Continue anyway (at your own risk)** joga assim mesmo e, se o mod não conseguir se acoplar àquela build, você cai no app com **Safe mode: this AMS2 build is not supported; game actions are disabled.**

**Nada conecta com três telas.** Triple screen tem suporte. Quando o mod percorre os menus do jogo, ele mede a faixa em que o jogo realmente desenha o menu, então laterais pretas e proporções incomuns são tratadas, e ele guarda o que mediu para a próxima vez. O que pega os rigs de três telas é o ajuste por trás disso: eles costumam ficar em algum modo de tela cheia, e o passo **Display requirement** do assistente não fica verde enquanto não ler janela sem bordas. O **Fix it for me** ajusta com o jogo fechado, guardando antes uma cópia da sua configuração de exibição. Veja [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings).

## Antivírus: é seguro, e o que eu excluo?

Duas coisas neste app convidam uma detecção, e nenhuma das duas é um veredito sobre o que tem dentro dele. Os arquivos são novos em folha a cada versão e quase ninguém os rodou ainda, o que já basta para um scanner que pontua por reputação. E, para entrar no jogo, ele coloca um arquivo chamado `dinput8.dll` na sua pasta do Automobilista 2 antes de abrir — uma pasta de mod escrevendo numa pasta de jogo, que é exatamente o formato que um scanner foi feito para notar. Os vereditos também mudam sem ninguém encostar no código, então uma versão que passou limpa pode ser marcada um mês depois por um motor e por nenhum outro.

Confira antes de excluir. Leia o **Protection History** na Segurança do Windows para ver o que foi levado e com que nome, e depois confira o SHA-256 do instalador contra a lista publicada com aquela versão. Se o hash não bater, apague e baixe de novo pela página oficial de releases — essa é a verificação que diz que ninguém trocou o arquivo no caminho até você. Se bater, reporte a detecção ao seu fornecedor como falso positivo e mande para nós o texto exato e o nome do motor.

Só então vale a pena abrir uma exceção, e três pastas cobrem tudo em que o app encosta:

| Pasta | O que tem nela |
|---|---|
| A pasta onde você instalou o app | O app e os arquivos que vêm com ele |
| `%LOCALAPPDATA%\ZeroToApex` | Suas carreiras, ajustes, imagens geradas e logs |
| Sua pasta do Automobilista 2 | O único arquivo extra que fica ali enquanto você joga, e os grids da IA |

Exclua essas pastas, não um disco inteiro. Restaure qualquer coisa que já esteja na quarentena antes de abrir, porque um arquivo posto em quarentena e depois devolvido pela metade é a causa mais comum do erro de ferramenta de extração danificada logo abaixo. A página [Instalação](PT-Installing) tem o resto.

## O passo das imagens na primeira execução

**Generation failed:** com um motivo em seguida. Três desses motivos são nomeados, e cada um pede a sua própria solução.

| O que aparece | O que fazer |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Instale o .NET Runtime, na versão x64, e aperte **Retry**. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Libere espaço no disco em que o Windows guarda arquivos temporários — normalmente o disco do Windows, não o que tem o jogo. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Reinstale e libere a pasta de instalação no seu antivírus. Uma instalação interrompida ou um arquivo em quarentena causam isso. |

Nada disso é fatal. Você pode pular o passo e jogar com fotos de espaço reservado, e **Settings** → **Game assets** → **Regenerate** faz o serviço mais tarde. Ele mantém o que já existe e cria só o que falta, então repetir não custa outros três a seis minutos.

## Enquanto a corrida está sendo preparada

Apertar **Race** ou **Rent** entrega o jogo ao mod por alguns segundos. O aviso **Hands off for a few seconds** (tire as mãos por alguns segundos) explica: *estamos prestes a percorrer os menus do Automobilista 2 e escrever a sua corrida no Custom Race. O jogo não distingue os nossos cliques dos seus enquanto isso acontece, então nos dê alguns segundos.* Ele também pede as duas coisas que de fato quebram uma preparação: **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.** e **Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.**

Esse aviso tem contagem e um botão **Continue**, e ele dispara a corrida sozinho quando a contagem acaba. **Ele nunca bloqueia.** Então, se você está sentado olhando para ele, a largada já saiu e o que travou está atrás dele, no jogo: confira se o AMS2 está mesmo rodando e leia os dois parágrafos seguintes. **Don't show this again** desliga o aviso de vez e **Settings** → **Pre-race reminder** liga de novo.

**Setting up your race…** é a cobertura que o mod desenha no jogo enquanto escreve. Antes ela conseguia ficar ali por muito tempo — alguns segundos numa máquina folgada, minutos numa apertada de memória —, porque o mod varria a memória inteira do jogo atrás dos contêineres onde os seus ajustes moram, justamente na thread que o jogo precisa para continuar desenhando. Por baixo, tudo seguia: os ajustes eram aplicados e a corrida começava, você só não conseguia ver. Essa varredura acabou; o mod pega esses contêineres do jogo enquanto monta cada corrida. Numa versão mais antiga, o **Low RAM (experimental)** no pé da tela **Play** é o mesmo remédio e vale a partir da próxima abertura: *ligue se o AMS2 congela por muito tempo (e a RAM dele dispara) quando você aperta Race.*

Quando a cobertura sai, a etiqueta acima dela diz como foi. Leia com atenção, não de relance.

| Etiqueta | O que quer dizer |
|---|---|
| **ALL SET** | *Sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.* Leve isso ao pé da letra. Vários valores não aparecem na tela do Custom Race até a corrida carregar, e "corrigi-los" na mão é como uma boa corrida vira uma ruim. |
| **CHECK THE SETUP** | *Não conseguimos aplicar tudo. Confira isto antes de apertar Start:*, seguido dos grupos que não entraram — **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. **CAR** ou **TRACK** nessa linha quer dizer que a corrida não é a que o seu calendário diz, e dessa vale sair fora. |
| **SHARED MEMORY OFF** | *Esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.* Esse passa na frente dos outros dois, porque é o único que torna a corrida inteira inútil. A solução vem junto: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*. |

Três coisas fazem os ajustes entrarem só pela metade, e todas as três parecem o mod se comportando mal.

**Um preset ativo no seu jogo.** Um preset filtra a lista de pistas e escreve as regras dele na mesma tela do Custom Race em que o mod escreve. Com um ligado, a lista de locais fica curta e dois botões extras aparecem embaixo da foto da pista. Desligue o filtro de preset antes de largar pelo app. Essa é a primeira coisa a conferir quando uma corrida aparece com uma regra ou um circuito que você não escolheu, e ela se soma a qualquer campo em **Inherited** nas **Settings** → **Race setup**, que por definição deixa o que o Custom Race tinha por último — sobras de preset incluídas.

**Mudanças feitas na mão dentro do jogo entre uma largada e outra.** Se você escolheu outro carro ou circuito por conta própria, ou abriu o editor de rivais do jogo, a preparação automática seguinte conseguia escrever num lugar que o jogo nunca lê: todas as verificações verdes, a tela ainda mostrando as suas escolhas manuais e a combinação errada carregando. Agora o mod percebe que houve uma mudança manual e faz o caminho longo em vez do atalho. Sair da tela de corrida do jogo e aplicar a mesma corrida de novo também produzia um **CHECK THE SETUP** falso; isso também acabou.

**Uma partida em VR com a janela de desktop fora de vista.** O mod conduz a janela de desktop do jogo. Minimizada, escondida ou nunca desenhada, a escrita entra pela metade. Mantenha o espelho do AMS2 na tela enquanto a preparação corre. A página [Resolvendo problemas em VR](PT-VR-Troubleshooting) tem o resto.

Um aviso não é aviso nenhum: num fim de semana multiclasse, o jogo assume como os rivais são divididos entre as classes, então é esperado que **RIVALS** volte diferente. O log diz isso numa linha calma em vez de soar alarme.

## Engasgos, congelamentos e frames

Uma janela do AMS2 travada enquanto o app trabalha atrás dela é a varredura de memória citada acima. Essa é a grande, e está resolvida.

Micro-engasgo cíclico *enquanto o app está aberto*, que some no instante em que ele não está, teve três causas separadas e as três estão fechadas. O quadro do mercado estava sendo reconstruído do zero toda vez que o app atualizava o estado — mais ou menos a cada segundo e meio, na thread do próprio jogo, por uma corrida inteira — só para contar um selo. A navegação automática dos menus continuava tentando alcançar a tela do Custom Race depois de a corrida já estar rodando. E um gancho que falhava ao instalar era repetido dentro do laço de renderização do jogo, o que podia cortar a sua taxa de quadros pela metade.

Em VR a causa costuma ser o painel do headset. Com o painel recolhido, o app continuava sendo capturado e copiado quadro após quadro para ninguém; no Oculus, uma captura que não conseguia iniciar era repetida a cada segundo na thread de renderização do headset; e uma cópia velha dos dados compartilhados do jogo deixava o painel aberto por uma corrida inteira, enviando uma janela que ninguém podia ver. As três estão resolvidas, e agora o painel segue a verdade: fora quando a sessão começa, de volta quando você retorna ao menu.

Engasgo que aparece junto com **outros utilitários de simulação** é outro problema, e o log é a porta de entrada. Qualquer coisa que envolva o renderizador do jogo — sobreposições de captura e streaming, o Smooth Motion da NVIDIA, ajustes forçados pelo NVIDIA App — compete com o painel do mod dentro do jogo. Quando o mod encontra esse envelopamento na inicialização, ele escreve a solução no log de suporte pelo nome, até o botão exato: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, depois reinicie o jogo*. Esse mesmo envelopamento é o que faz a cobertura de carregamento e a etiqueta não aparecerem de jeito nenhum, então uma corrida que parece se preparar sem cobertura e sem etiqueta é o mesmo achado.

Se a sua máquina simplesmente não dá conta de um grid cheio, isso não é defeito e existe um ajuste: **Settings** → **Performance** → **Most cars on track**, com **No limit**, **32**, **24**, **20** e **16**. *Grids maiores são cortados até esse número. Menores são deixados em paz, e um fim de semana multiclasse divide o limite entre as classes.* Vale a partir da próxima abertura do jogo, e a linha âmbar depois de você mudar diz isso: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.**

## A corrida não contou

Duas regras explicam a maioria desses casos.

**Uma corrida é pontuada pela Shared Memory.** Com ela desligada, o mod nunca vê a sessão começar e nunca vê você cruzar a linha, então não há resultado, nem prêmio, nem XP, nem pontos de campeonato. Você dirigiu, sim; ela só não existe. O app avisa numa faixa laranja, **Shared Memory disabled in AMS2** — *sem ela o mod não consegue ler resultados nem apurar as suas corridas. Ative no AMS2: Options → System → Shared Memory = "Project CARS 2", depois reinicie o jogo.* — e o jogo avisa na etiqueta antes de você apertar Start. Veja [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings).

**Os resultados esperam você sair da corrida.** Cruzar a linha não abre os **Results**; sair da sessão abre. Enquanto você dirige, o app mostra **Race launched** com **Waiting for the race to finish…**. Volte ao menu principal do AMS2 e o app vem para a frente com o seu resultado. Duas coisas pulam essa espera: uma corrida simulada, que não tem sessão para sair, e um jogo que parou de responder, caso em que o app dá alguns segundos e abre o resultado assim mesmo, em vez de pedir para você sair de uma corrida que não existe mais.

**A corrida que termina tem que ser a corrida que largou.** O mod confere o circuito e a classe da sessão que está terminando contra os que ele escreveu. Se você mudou algum dos dois nos menus do próprio jogo depois da preparação, aquilo é outra corrida, e ela deliberadamente não é pontuada — sem resultado, sem etapa consumida, nada escrito na sua carreira. O log nomeia os dois lados da divergência quando isso acontece.

Existe ainda uma falha mais rara que vale nomear, porque foi ela que gerou o relato do tipo "acontece comigo de vez em quando": o jogo reinicia um contador interno quando troca de sessão, e o mod usava esse contador para saber se tinha pego um quadro escrito pela metade. Caindo do lado errado desse reinício, todas as leituras eram recusadas, em silêncio, pelo resto da corrida — uma corrida vencida e nada registrado. Isso está resolvido.

**A corrida de calibração continua sendo pedida.** A trava dela só abre quando a corrida é apurada, então tudo acima se aplica. Além disso, o líder precisa cruzar a linha. A página [A corrida de calibração](PT-The-Calibration-Race) tem o detalhe.

**O resultado saiu errado depois que você voltou para os boxes.** Recolher para a garagem é um abandono: o AMS2 marca você como retirado, o mod registra um **DNF** e você fica sem pontos em vez de ficar com a posição em que estava. Se você terminou cedo e quer a corrida apurada com honestidade, use o **Simulate to end** do próprio jogo antes de sair da sessão — é para isso que serve a dica de carregamento *terminou cedo? Aperte 'Simulate to end' para apurar a corrida*. Se você sair no meio, o mod apura pela foto que estava segurando, e ele atualiza essa foto até o momento em que você sai, então o que fica escrito é a última classificação que ele viu, e não o instante em que você desceu do carro. Uma esquisitice relacionada está resolvida: na linha de chegada o AMS2 vira a câmera para outro carro, e o resultado podia ser lido de quem a câmera pegou — a posição de outro, a melhor volta de outro, um DNF que não era seu. Agora a sua linha é encontrada pelo seu próprio nome. A página [Como ler os seus resultados](PT-Reading-Your-Results) cobre o que a apuração consegue e o que não consegue ver.

**Você vence tudo sem dirigir.** Isso é o **Race simulation (debug)**, fazendo exatamente o que diz: *as corridas não abrem no jogo; o mod gera o resultado (na maioria pódios, pode falhar) para testar a progressão da carreira*. Procure por **Race simulation: ON** na tela **Play** ou pelo selo **SIM**; o mesmo botão está em **Settings**. Desligue e a próxima corrida larga de verdade.

## Números que parecem errados

**O REP no canto superior direito não é a sua reputação.** Embaixo do seu nome, o app escreve **REP** seguido de um número de quatro dígitos, e esse número é o seu **Rating**. O rótulo está no lugar errado. Vai ser corrigido; até lá, leia aquele canto como o seu Rating. Seus pontos de reputação são o número de dois ou três dígitos em **Market** (o mercado), embaixo de **REPUTATION**. O mesmo rótulo trocado está em cada oferta, onde **REPUTATION REQUIRED** é um número na escala do Rating — compare com o canto, não com o painel **REPUTATION**. A página [Glossário](PT-Glossary) põe os dois números lado a lado.

**P0 e 0 pontos num campeonato em que você está inscrito.** Não é temporada apagada. **MY CHAMPIONSHIPS** mostra a sua posição na tabela da série, e você não está nessa tabela até uma etapa dela ser apurada, então uma série em que você entrou mas ainda não correu aparece zerada. Ela se preenche com a sua primeira etapa apurada; se você correu uma e continua zerado, aquela etapa não foi apurada e a seção acima é onde olhar. Todas as tabelas são zeradas na virada do ano por definição — o encerramento da temporada anterior fica arquivado, não perdido.

**Danos cobrados num carro que você nunca correu.** Duas coisas diferentes fazem isso, e a página [Dinheiro](PT-Money) separa as duas. O **Insurance premium** no **Season end** é cobrado por cada contrato que você tem quando o ano vira, incluindo um assinado na janela de transferências para uma temporada que ainda nem começou, então ele pode chegar antes da primeira etapa daquela vaga. Danos de uma tentativa que você reiniciou são outra história e não são mais cobrados: a conta do reparo é medida a partir de uma referência nova tomada em cada largada, então só a corrida que vale é cobrada, e uma corrida final limpa conta como limpa.

**Toda corrida é mais longa que o tanque.** Isso era um defeito de verdade: o multiplicador media contra uma régua fixa em vez de medir contra a corrida que você estava realmente fazendo, então uma corrida de quatorze voltas pedia combustível para vinte e uma. Agora ele segue só a sua escolha de distância e nunca pode pedir mais do que um tanque.

**A corrida de calibração tem combustível para uma volta.** Mesmo defeito, mesma correção. A calibração é uma corrida curta fixa que sempre roda a distância cheia dela, então nada é escalado ali. Se você ainda vir isso, coloque **Fuel usage** em **Off** nas **Settings** → **Race setup** → **Auto race multipliers**.

**Os pneus nunca desgastam.** Com **Tyre wear** em **On**, *a distância cheia fica em x1 e as mais curtas sobem até x5*, então uma corrida de distância cheia roda desgaste autêntico e uma curta é elevada para acompanhar. Pneu verde a corrida inteira quer dizer que o botão está em **Off** e quem está valendo é o seu próprio ajuste do Automobilista 2. De qualquer forma, o seu ajuste global é devolvido depois de cada corrida. A página [Clima e formato de corrida](PT-Weather-And-Race-Format) tem a linha de prévia que mostra os dois eixos antes de você largar.

## O grid na pista

O Automobilista 2 liga cada piloto de IA a um carro pelo nome da pintura. Se esse nome não bate com uma pintura de fato instalada, o jogo joga fora a inscrição inteira daquele carro e põe um piloto dele mesmo, com habilidades padrão — sem erro, sem aviso, e tudo o que você nota é que a IA está estranha e os nomes são de desconhecidos. O mod compara o grid real com o que escreveu, em toda corrida, e escreve a causa e a solução no log de suporte quando poucos demais dos carros que ele consegue julgar são nossos. Ele fica calado num grid curto ou com um único preenchedor genérico, que são situações normais.

| Sintoma | O que é |
|---|---|
| Os nomes na corrida não são os que o app mostra | O jogo está correndo o grid que leu quando iniciou. O AMS2 só lê grids na abertura. A faixa **The grids on track are out of date** oferece **Restart AMS2 now** e faz isso por você. |
| O pelotão inteiro é de pilotos anônimos do jogo | O grid foi descartado. Normalmente é um pacote de pinturas que renomeou as pinturas para as quais o nosso grid aponta. Remova ou desative o pacote, ou regenere os grids em **Settings**, e reinicie o jogo. O log lista os pilotos que ele não reconheceu. |
| Só alguns circuitos fazem isso — Monza, Le Mans, os ovais | Aquelas pistas rodam um kit aerodinâmico diferente e o jogo procura o grid sob outro nome de classe. Esse achado é diferente do de cima e o log diz isso com todas as letras, porque mandar você desinstalar skins que não tinham nada a ver era o erro antigo. O grid é escrito para toda variante que conhecemos; se uma escapar, o log imprime o nome da classe para você reportar. |
| O mesmo piloto aparece duas vezes, com um número depois do nome | Uma classe que a carreira nunca corre não tem um elenco de campeonato por trás, então o grid dela repete um elenco curto entre as pinturas e numera para manter os nomes únicos. Numa classe de carreira cada pessoa aparece uma vez, e a classificação pontua um piloto uma vez por etapa, pelo melhor resultado dele, por mais vezes que um grid o liste. |
| Um rival aparece com um identificador em vez de nome — um prefixo curto e um número longo | Um piloto que o mundo inventou numa virada de temporada e cujo nome não conseguiu ser montado, então ele aparece a partir da sua segunda temporada. Vale reportar, com a temporada e a série. |

A página [Rivais e grids](PT-Rivals-And-Grids) explica de onde vem cada campo e por que o tamanho do grid é fixo.

## Botões que não fazem nada

**O botão de aceitar numa oferta.** Assinar passa por uma bateria de verificações, e uma recusa é nomeada na tela: **You already have a contract with this series for that season**, **Your exclusive contract blocks signing for that season**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first**, **The signing window is closed**, **This offer is no longer available**, **The deal fell through — refresh the market and try again**, **Could not complete the action — refresh and try again**. As duas últimas são as que não têm uma causa única nomeada: volte ao **Market** e abra a oferta de novo. Veja [As ofertas](PT-Offers) e [A tela **Market**](PT-Market).

**Cancelar um contrato entre vários.** Não existe um botão único que encerre todos, e isso é de propósito. Cada cartão de contrato tem o seu **Terminate contract**, em **Paddock** (o paddock, onde você vê as vagas e quem as ocupa) → **MY CONTRACTS**. Se a aba inteira sumiu, o cabeçalho diz **DECISION WEEK** e ela volta quando essa semana acabar. Veja [Contratos](PT-Contracts).

**Etapas do calendário que recusam o clique.** Quatorze campeonatos — Formula One, WEC, IMSA GTP, Indycar e os grids de GT e protótipos da era oficial — são grids fechados nos quais você não entra por conta própria, e o calendário antes os pintava como disponíveis e depois recusava em silêncio. Agora eles dizem **By invitation**, com o caminho: *grid fechado — as equipes contratam pelo Market. Assine um contrato para correr aqui.* Etapas de memória dessas mesmas classes tinham caído nessa rede por engano e voltaram a ficar abertas, porque o ingresso de uma memória é o carro, não um contrato. As etapas também podem trazer **Requires superlicense**, **Requires DLC** ou **One race per day**.

**Eventos especiais nos quais você não consegue entrar.** Um cartão de evento só é clicável enquanto está no ar, jogável e com o conteúdo instalado. Cartões futuros e encerrados deliberadamente não são clicáveis, e o selo neles diz qual é o caso. **NEEDS {product}** ou **MISSING CONTENT** quer dizer que o evento roda numa pista ou classe que você não tem, e assim que você tiver, o evento abre sozinho. Um evento só para apoiadores é clicável e leva você ao Patreon. Um que não consegue ser montado dá **Couldn't set this event up**. Veja [Eventos especiais](PT-Special-Events).

**O Open event de um convite por e-mail que não fez nada.** Isso era real. O botão procurava o evento na lista carregada na inicialização, e essa lista era lida uma vez, enquanto a cópia nova ainda estava baixando — perca essa corrida e o botão ficava morto pela sessão inteira, sem erro nenhum em lugar nenhum. Agora a lista é relida no momento em que o download chega, e um evento que ainda assim não for encontrado é escrito no log de suporte junto com o que foi pedido. Note também que um evento recém-baixado não aparece dentro de um AMS2 que já está rodando; ele está lá depois de você reiniciar o jogo.

**Um pacote de skins instalado que não mostra INSTALLED.** O selo não é sobre o arquivo que você largou na pasta, é sobre as pinturas dentro do seu jogo: ele conta quantas pinturas do pacote consegue realmente encontrar. Reinicie o AMS2 primeiro, porque o jogo só lê pinturas na abertura, e nem o selo nem a prévia real aparecem antes disso. Se ainda assim recusar, as pinturas no seu jogo não têm os nomes que aquele pacote traz, ou um segundo pacote para o mesmo carro foi instalado depois dele — com dois pacotes para um carro, só o que casa com mais pinturas fica com o selo. Ter o 7-Zip instalado só afeta a descompactação do arquivo, e o caso do 7-Zip ausente diz isso com todas as letras: **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.** Veja [Skins](PT-Skins).

## Nomes e rótulos que parecem errados

**E-mail com nome interno de pista.** O e-mail pós-corrida, a aba **Times** (os tempos) e o log de corrida antes imprimiam o local e a variante colados — "Silverstone Silverstone_Intl_2019". Agora eles são juntados direito, então você recebe o nome legível. O que já foi escrito numa carreira antiga mantém o texto antigo.

**Uma classe arquivada na disciplina errada.** A disciplina é o que agrupa as séries em famílias e as colore em **Race** (as corridas) e **Tree** (a árvore). Ela é deduzida a partir da série onde isso funciona e declarada explicitamente onde o palpite estava errado, e um lote de séries que antes caía em monopostos — copas de turismo, escadas de entrada, monomarcas de GT, protótipos — agora é nomeado explicitamente. Kartcross é rallycross, os Caterham são a escada de entrada, e os dois batem em todo lugar. Se alguma ainda cair na família errada, reporte o nome da série. Veja [Séries e eras](PT-Series-And-Eras).

**Memories dizendo que você teve vários pais.** Resolvido. A aba **Memories** (as memórias) deduz o lugar de cada era na sua árvore genealógica a partir do ano de nascimento na sua ficha de piloto, e duas eras que caíam na mesma geração estavam sendo chamadas de pai as duas. Agora só a década mais recente de uma geração é a linha direta — pai, avô, bisavô — e o resto daquela geração são os seus tios e tios-avós, para que a árvore se leia como uma família só. Um ano de nascimento diferente na ficha move a árvore inteira, o que é intencional, não defeito. Veja [Memories](PT-Memories).

## Volantes, controles e entrada

**Seu volante parou de funcionar no jogo.** Comece por aqui, porque quase sempre é a mesma coisa. O mod entra no Automobilista 2 por um arquivo que o app coloca ao lado do executável do jogo antes de abrir, e esse arquivo é o `dinput8.dll` — justamente a biblioteca do Windows que o jogo usa para ler volantes e pedais. O nosso repassa cada chamada direto para a cópia do próprio Windows, então a entrada passa intocada, mas uma cópia velha ou danificada desse arquivo é um volante morto.

Três fatos deixam a solução óbvia:

- O app retira esse arquivo quando você fecha, Alt+F4 incluído, e limpa uma sobra na próxima abertura se ele foi morto em vez de fechado. O Windows não apaga um arquivo que o jogo tem aberto, então, se o AMS2 ainda estiver rodando, o app espera ele sair; se o jogo durar mais que essa espera, a próxima abertura do app resolve.
- Apertar **Play** escreve uma cópia nova toda vez. Uma atualização do AMS2 que apague o arquivo não coloca nada em risco — o próximo **Play** repõe.
- Abrir o AMS2 direto pela Steam, com o app fechado e o arquivo fora, é o seu jogo puro, sem mod. Esse é o teste para saber se o mod tem alguma coisa a ver.

Então: feche o AMS2, abra e feche o app uma vez, e depois inicie o AMS2 pela Steam e teste o volante. Se funcionar, volte a abrir pelo **Play**. Se o arquivo continuar na pasta do jogo com o app fechado, apague na mão. E, se você já tinha um `dinput8.dll` próprio de outro mod, o nosso nunca sobrescreve: o seu é movido para o lado com o mesmo nome e `.ztobak` no fim, e devolvido quando o nosso sai — mas, enquanto o nosso está no lugar, aquele outro mod é o que não carrega. A página [Atualizar e desinstalar](PT-Updating-And-Uninstalling) lista tudo o que o mod escreve na sua pasta do jogo e quem retira cada coisa.

**Seu volante não está listado no app.** Isso é outra coisa completamente diferente, e não é defeito. **Settings** → **Controller / wheel** mostra o que o app enxerga, e um dispositivo aparece como ausente até você encostar nele: **No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.** Aperte alguma coisa com o app em foco e ele aparece, com o botão ou eixo que você está apertando mostrado ao vivo como **Button** ou **Axis** e um número. Os mapeamentos são guardados por dispositivo, então um rig com volante, controle e button box tem três mapeamentos separados, e **Reset to defaults** desfaz só o que você está olhando. O direcional de um volante chega como eixo e é aceito como tal. Veja [Navegando sem mouse](PT-Navigating-Without-A-Mouse).

**Mais uma regra de entrada, para a preparação em si.** Enquanto o **Setting up your race…** está na tela, o jogo não distingue os seus cliques dos do mod, e um toque no volante cai no mesmo menu. É isso que o **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.** está pedindo.

## Se algo parecer errado

- **"Diz AMS2 didn't start in time, e eu estava com o antivírus desligado e tudo"** - o antivírus produz o painel **AMS2 bridge could not start**, nunca um tempo esgotado. Tempo esgotado é a Steam lenta, um seletor de inicialização esperando resposta, ou uma abertura cancelada. Deixe o app aberto; ele se conecta quando o jogo finalmente responder.
- **"Fica em Connecting… para sempre"** - confira se o AMS2 está mesmo no menu principal dele e não atrás do seletor da Steam, e se só uma cópia do jogo está aberta. Duas cópias e nenhuma delas conecta.
- **"Meu antivírus chama de vírus. É seguro, e o que eu excluo?"** - confira primeiro o SHA-256 do instalador contra a lista da versão e depois reporte a detecção ao seu fornecedor. Se ainda quiser abrir uma exceção, são três pastas: a pasta de instalação, `%LOCALAPPDATA%\ZeroToApex` e a sua pasta do Automobilista 2.
- **"O jogo congelou no menu principal por minutos quando eu apertei Race"** - é a varredura de memória por trás do **Setting up your race…**. Acabou. Numa versão mais antiga, ligue o **Low RAM (experimental)** e abra o jogo de novo.
- **"Estou travado na tela de tirar as mãos"** - aquele aviso nunca bloqueia: ele conta o tempo e dispara a corrida sozinho, e o **Continue** pula. O que travou está atrás dele. Confira se o AMS2 está rodando e leia o log de suporte.
- **"A etiqueta diz CHECK THE SETUP"** - leia a segunda linha, que nomeia os grupos que não entraram. Um preset deixado ativo no jogo, uma mudança manual que você fez nos menus dele, ou uma janela de desktop escondida em VR são os três motivos de sempre.
- **"Não teve cobertura nem etiqueta nenhuma"** - alguma coisa está envolvendo o renderizador do jogo. O log de suporte nomeia, e para o Smooth Motion da NVIDIA nomeia até o botão.
- **"Eu venci e nada foi registrado"** - Shared Memory. A etiqueta antes da largada teria dito **SHARED MEMORY OFF**. Ajuste no AMS2 e reinicie o jogo.
- **"O app continua esperando e eu terminei faz tempo"** - cruzar a linha não é sair da sessão. Volte ao menu principal do AMS2 e o app vem para a frente com o seu resultado.
- **"Voltei para os boxes e ele escreveu um DNF"** - recolher para a garagem é abandono. Use o **Simulate to end** quando quiser terminar cedo.
- **"Meu campeonato mostra P0"** - você ainda não apurou uma etapa naquela série. Não é temporada perdida.
- **"O REP no canto tem quatro dígitos e a minha reputação não"** - aquele canto é o seu Rating. O rótulo está errado e vai ser corrigido.
- **"Fico vencendo sem dirigir"** - o **Race simulation (debug)** está ligado. Desligue na tela **Play** ou em **Settings**.
- **"A IA está estranha e eu não reconheço os nomes"** - reinicie o AMS2 pelo app primeiro, já que os grids só são lidos na abertura. Se persistir, o grid foi descartado e o log de suporte diz por quê.
- **"Uma etapa de campeonato não abre"** - procure por **By invitation**, **Requires superlicense**, **Requires DLC** ou **One race per day** nela.
- **"O app se fecha sozinho sem erro"** - rode a versão atual uma vez, deixe fechar e mande o `app_panic.log` da pasta de logs junto com o seu relato.
- **"Meu volante morreu no jogo depois de uma atualização"** - feche o AMS2, abra e feche o app uma vez para ele limpar o arquivo que coloca na pasta do jogo, e depois teste o jogo direto pela Steam.
- **"Meu volante não está listado em Settings"** - aperte um botão nele com a janela do app na frente. Nada aparece antes disso.
- **"Quero correr online em seguida"** - feche o app e reinicie o jogo antes. As dicas de carregamento dizem o mesmo.

## Veja também

- [Reportando um bug](PT-Reporting-A-Bug)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Instalação](PT-Installing)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Como ler os seus resultados](PT-Reading-Your-Results)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [A corrida de calibração](PT-The-Calibration-Race)
- [Dinheiro](PT-Money)
- [Eventos especiais](PT-Special-Events)
- [Skins](PT-Skins)
- [Memories](PT-Memories)
- [Navegando sem mouse](PT-Navigating-Without-A-Mouse)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)
- [Glossário](PT-Glossary)

---

[English](Troubleshooting) · [Español](ES-Troubleshooting) · **Português** · [Italiano](IT-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
