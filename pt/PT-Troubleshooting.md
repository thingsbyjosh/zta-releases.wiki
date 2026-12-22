# Resolvendo problemas

Os problemas que as pessoas realmente reportam, o que cada um é e o que fazer a respeito. Onde outra página cobre o assunto por inteiro, esta aqui nomeia e manda você para lá.

## Comece pelo log

**Ver registro**, na tela **Jogar** ou em **Ajustes** → **Suporte**, abre `%LOCALAPPDATA%\ZeroToApex\logs`. Há dois arquivos ali, `zta_support.log` e `zta_engine.log`, e um relato quer os dois.

Está tudo neles: toda tentativa de abertura, toda pasta encontrada ou ausente na inicialização, toda corrida encerrada, toda compra, toda mudança de dificuldade e todo comando que o app enviou e o jogo recusou, com o motivo por extenso. Entra uma linha quando você abre a corrida de calibração, a loja de patrocinadores, o pré-corrida de um evento, a criação de piloto, uma oferta, os resultados ou a virada de temporada, para uma falha poder ser situada no fluxo. Erros dentro do app também entram, até trinta por sessão, e passando disso o log diz que parou de registrá-los. Uma foto que não carrega deixa o caminho exato que falhou.

Leia antes de escrever qualquer coisa. Várias falhas nomeiam a própria solução ali, em texto claro: qual pacote de pinturas jogou o seu grid fora, qual programa está sentado em cima do renderizador do jogo, quais ajustes de corrida não entraram. Metade desta página termina em "leia o log" porque o log conhece causas que a tela não tem como mostrar. A página [Reportando um bug](PT-Reporting-A-Bug) cobre o que mais enviar.

Anote o caminho da pasta. É ele que importa nos dias em que o app nem chega perto de abrir os **Ajustes**.

## O app em si

**Algo deu errado** — *o app encontrou um erro inesperado. Ele foi registrado no log de suporte (Ajustes, seção Suporte). Reiniciar costuma resolver.* — com um botão **Reiniciar o app**. Essa é uma tela que não conseguiu ser desenhada, capturada para que o app não fique branco e mudo no lugar. Numa falha muito no começo, o texto aparece em inglês mesmo com o app em espanhol.

Um app que **se fecha sozinho, sem nenhuma caixa de erro**, sempre no mesmo ponto, é outro bicho, e a criação de piloto é onde isso costuma ser reportado. Esse caso não está resolvido. O que está resolvido é o silêncio: quando o lado nativo do app morre, ele escreve todo o detalhe técnico em `app_panic.log`, na pasta de logs, e deixa um ponteiro no log de suporte na descida. Se esse é o seu caso, rode a versão atual uma vez, deixe fechar e mande esse arquivo. Ele é a investigação inteira.

A janela reabre onde você deixou, no monitor em que você deixou e do tamanho que você deixou, e cai para um monitor conectado se aquele sumiu. Ou seja: um app que "não abriu" às vezes é um app que abriu numa tela para a qual você não estava olhando.

## Entrando no jogo

A conexão é feita pelo **Jogar** e por mais nada. A página [Conectar com o AMS2](PT-Linking-With-AMS2) tem a sequência completa. Estas são as cinco formas de dar errado.

**O AMS2 não iniciou a tempo.**. O app espera uns dois minutos pelo jogo aparecer. Antivírus não é a causa deste caso — antivírus dá um painel diferente, logo abaixo. As causas são a Steam atualizando, uma reconstrução de shaders depois de um patch do AMS2, um disco frio e lento, ou o seletor de inicialização da própria Steam aberto esperando resposta. A mensagem também não é o fim da tentativa: o app continua escutando, então, se o jogo ainda está carregando, deixe quieto e o app abre sozinho quando o jogo responder.

**Fica em Connecting…, ou diz que não está conectado.** A conexão é uma conversa, e pode ser lenta, recusada ou já ocupada. A lenta é a comum. **O AMS2 está aberto mas não conectado ao app. Aperte Reiniciar o AMS2 para conectar.** aparece depois de alguns segundos sem resposta, e o Automobilista 2 demora muito mais que isso para chegar ao menu principal, então ver essa mensagem sobre as telas de carregamento quer dizer que nada está errado. Em VR o motor pode demorar uns quinze segundos a mais. Deixe: o app vem para a frente no momento em que o jogo responde, e se reconecta sozinho se a conexão cair depois. Só trate como real quando o AMS2 estiver parado no menu principal há um tempo.

Recusada tem uma causa que vale conhecer: só uma cópia do jogo pode segurar a conexão. Um segundo Automobilista 2 já rodando com o mod ocupa o lugar, e o novo não tem com quem conversar. Feche todas as cópias e aperte **Jogar** uma vez. Reabrir ou recarregar o app, em contrapartida, é seguro — a conexão nova substitui a antiga em vez de entrar na fila —, e cada conexão é escrita no log de suporte no momento em que é feita.

**Ponte do AMS2 não iniciada.**. O antivírus levou os arquivos do mod. O painel lista três passos em ordem: **Abra Segurança do Windows > Vírus e proteção contra ameaças > Histórico de proteção e veja se o Zero to Apex foi colocado em quarentena.**, **Reinstale só a partir da release oficial do GitHub e depois verifique o SHA-256 dela.** e **Se foi bloqueado, envie o arquivo ao seu provedor de segurança como falso positivo.** A linha acima deles nomeia o que estava faltando — **Falta a DLL necessária do Zero to Apex.**, **A DLL do Zero to Apex é inválida ou está danificada.**, **O Windows negou o acesso enquanto a ponte do AMS2 estava iniciando.** e mais uma dezena. Copie essa linha para o seu relato; ela é a diferença entre um arquivo apagado e um problema de permissão. A próxima seção cobre as exclusões.

**Versão do AMS2 não suportada.** Esta versão precisa do AMS2 V1.7.0 (builds 1.7.0.24 e 1.7.0.25); no branch `previousbuild` mantenha o Zero to Apex 0.8.2. Senão, o jogo se atualizou e o mod não acompanhou. **Verificar atualização do mod** costuma ser a resposta. **Continuar mesmo assim (por sua conta e risco)** joga de todo jeito, e se o mod não consegue se acoplar àquela build você cai no app com **Modo seguro: esta versão do AMS2 não é compatível; as ações no jogo estão desativadas.**

**Nada conecta com três telas.** Triple screen tem suporte. Quando o mod percorre os menus do jogo, ele mede a faixa em que o jogo realmente desenha o menu, então laterais pretas e proporções incomuns são tratadas, e ele guarda o que mediu para a próxima vez. O que pega os rigs de três telas é o ajuste por trás disso: eles costumam ficar em algum modo de tela cheia, e o passo **Requisito de tela** do assistente não fica verde enquanto não ler janela sem bordas. O **Corrigir para mim** ajusta com o jogo fechado, guardando antes uma cópia da sua configuração de exibição. Veja [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings).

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

## Depois de atualizar para a 0.8.3

Carros e pistas novos sem foto, ou um aviso de que os assets do jogo estão desatualizados: vá em **Ajustes** → **Assets do jogo** → **Regenerar**. Uma carreira que não se comporta na 0.8.2 depois de aberta na 0.8.3 é esperado: restaure a cópia de `saves` que você fez antes de atualizar.

## O passo das imagens na primeira execução

**A geração falhou:** com um motivo em seguida. Três desses motivos são nomeados, e cada um pede a sua própria solução.

| O que aparece | O que fazer |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Instale o .NET Runtime, na versão x64, e aperte **Tentar novamente**. |
| **Espaço temporário insuficiente em disco (~10 GB necessários durante a geração).** | Libere espaço no disco em que o Windows guarda arquivos temporários — normalmente o disco do Windows, não o que tem o jogo. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Reinstale e libere a pasta de instalação no seu antivírus. Uma instalação interrompida ou um arquivo em quarentena causam isso. |

Nada disso é fatal. Você pode pular o passo e jogar com fotos de espaço reservado, e **Ajustes** → **Assets do jogo** → **Regenerar** faz o serviço mais tarde. Ele mantém o que já existe e cria só o que falta, então repetir não custa outros três a seis minutos.

## Enquanto a corrida está sendo preparada

Apertar **Race** ou **Rent** entrega o jogo ao mod por alguns segundos. O aviso **Mãos longe por alguns segundos** explica: *estamos prestes a percorrer os menus do Automobilista 2 e escrever a sua corrida no Custom Race. O jogo não distingue os nossos cliques dos seus enquanto isso acontece, então nos dê alguns segundos.* Ele também pede as duas coisas que de fato quebram uma preparação: **Não toque no mouse, teclado ou volante até ver TUDO PRONTO na tela. Um clique seu cai no mesmo menu e desfaz o que acabamos de escrever.** e **Também não faça Alt+Tab na mão. O app se afasta sozinho e volta quando a corrida termina.**

Esse aviso tem contagem e um botão **Continuar**, e ele dispara a corrida sozinho quando a contagem acaba. **Ele nunca bloqueia.** Então, se você está sentado olhando para ele, a largada já saiu e o que travou está atrás dele, no jogo: confira se o AMS2 está mesmo rodando e leia os dois parágrafos seguintes. **Não mostrar de novo** desliga o aviso de vez e **Ajustes** → **Aviso antes da corrida** liga de novo.

**Setting up your race…** é a cobertura que o mod desenha no jogo enquanto escreve. Antes ela conseguia ficar ali por muito tempo — alguns segundos numa máquina folgada, minutos numa apertada de memória —, porque o mod varria a memória inteira do jogo atrás dos contêineres onde os seus ajustes moram, justamente na thread que o jogo precisa para continuar desenhando. Por baixo, tudo seguia: os ajustes eram aplicados e a corrida começava, você só não conseguia ver. Essa varredura acabou; o mod pega esses contêineres do jogo enquanto monta cada corrida. Numa versão mais antiga, o **Low RAM (experimental)** no pé da tela **Jogar** é o mesmo remédio e vale a partir da próxima abertura: *ligue se o AMS2 congela por muito tempo (e a RAM dele dispara) quando você aperta Race.*

Quando a cobertura sai, a etiqueta acima dela diz como foi. Leia com atenção, não de relance.

| Etiqueta | O que quer dizer |
|---|---|
| **ALL SET** | *Sua corrida está configurada. Parte disso só vai aparecer quando a corrida carregar, então não se preocupe se algo parecer errado: deixe como está e aperte Start.* Leve isso ao pé da letra. Vários valores não aparecem na tela do Custom Race até a corrida carregar, e "corrigi-los" na mão é como uma boa corrida vira uma ruim. |
| **CHECK THE SETUP** | *Não conseguimos aplicar tudo. Confira isto antes de apertar Start:*, seguido dos grupos que não entraram — **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. **CAR** ou **TRACK** nessa linha quer dizer que a corrida não é a que o seu calendário diz, e dessa vale sair fora. |
| **SHARED MEMORY OFF** | *Esta corrida NÃO vai contar: o mod não consegue ver a largada nem a chegada.* Esse passa na frente dos outros dois, porque é o único que torna a corrida inteira inútil. A solução vem junto: *AMS2 > Options > System > Shared Memory = "Project CARS 2", depois reinicie o jogo*. |

Três coisas fazem os ajustes entrarem só pela metade, e todas as três parecem o mod se comportando mal.

**Um preset ativo no seu jogo.** Um preset filtra a lista de pistas e escreve as regras dele na mesma tela do Custom Race em que o mod escreve. Com um ligado, a lista de locais fica curta e dois botões extras aparecem embaixo da foto da pista. Desligue o filtro de preset antes de largar pelo app. Essa é a primeira coisa a conferir quando uma corrida aparece com uma regra ou um circuito que você não escolheu, e ela se soma a qualquer campo em **Herdado** nos **Ajustes** → **Configuração da corrida**, que por definição deixa o que o Custom Race tinha por último — sobras de preset incluídas.

**Mudanças feitas na mão dentro do jogo entre uma largada e outra.** Se você escolheu outro carro ou circuito por conta própria, ou abriu o editor de rivais do jogo, a preparação automática seguinte conseguia escrever num lugar que o jogo nunca lê: todas as verificações verdes, a tela ainda mostrando as suas escolhas manuais e a combinação errada carregando. Agora o mod percebe que houve uma mudança manual e faz o caminho longo em vez do atalho. Sair da tela de corrida do jogo e aplicar a mesma corrida de novo também produzia um **CHECK THE SETUP** falso; isso também acabou.

**Uma partida em VR com a janela de desktop fora de vista.** O mod conduz a janela de desktop do jogo. Minimizada, escondida ou nunca desenhada, a escrita entra pela metade. Mantenha o espelho do AMS2 na tela enquanto a preparação corre. A página [Resolvendo problemas em VR](PT-VR-Troubleshooting) tem o resto.

Um aviso não é aviso nenhum: num fim de semana multiclasse, o jogo assume como os rivais são divididos entre as classes, então é esperado que **RIVALS** volte diferente. O log diz isso numa linha calma em vez de soar alarme.

## Engasgos, congelamentos e frames

Uma janela do AMS2 travada enquanto o app trabalha atrás dela é a varredura de memória citada acima. Essa é a grande, e está resolvida.

O micro-stutter cíclico *enquanto o app está rodando*, que some no momento em que não está, teve três causas distintas e as três estão fechadas. A lista de ofertas era reconstruída do zero toda vez que o app atualizava o estado — cerca de uma vez a cada um segundo e meio, na própria thread do jogo, a corrida inteira — só para contar um selo. A navegação automática de menus continuava tentando chegar à tela de Custom Race depois de a corrida já estar ao vivo. E um hook que falhava ao se instalar era tentado de novo dentro do loop de renderização do jogo, o que podia cortar o frame rate pela metade.

Em VR a causa costuma ser o painel do headset. Com o painel recolhido, o app continuava sendo capturado e copiado quadro após quadro para ninguém; no Oculus, uma captura que não conseguia iniciar era repetida a cada segundo na thread de renderização do headset; e uma cópia velha dos dados compartilhados do jogo deixava o painel aberto por uma corrida inteira, enviando uma janela que ninguém podia ver. As três estão resolvidas, e agora o painel segue a verdade: fora quando a sessão começa, de volta quando você retorna ao menu.

Engasgo que aparece junto com **outros utilitários de simulação** é outro problema, e o log é a porta de entrada. Qualquer coisa que envolva o renderizador do jogo — sobreposições de captura e streaming, o Smooth Motion da NVIDIA, ajustes forçados pelo NVIDIA App — compete com o painel do mod dentro do jogo. Quando o mod encontra esse envelopamento na inicialização, ele escreve a solução no log de suporte pelo nome, até o botão exato: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, depois reinicie o jogo*. Esse mesmo envelopamento é o que faz a cobertura de carregamento e a etiqueta não aparecerem de jeito nenhum, então uma corrida que parece se preparar sem cobertura e sem etiqueta é o mesmo achado.

Se a sua máquina simplesmente não dá conta de um grid cheio, isso não é defeito e existe um ajuste: **Ajustes** → **Desempenho** → **Máximo de carros na pista**, com **Sem limite**, **32**, **24**, **20** e **16**. *Grids maiores são cortados até esse número. Menores são deixados em paz, e um fim de semana multiclasse divide o limite entre as classes.* Vale a partir da próxima abertura do jogo, e a linha âmbar depois de você mudar diz isso: **Novo limite salvo. O AMS2 lê isso ao iniciar — se o jogo já estiver aberto agora, reinicie para correr com esse limite.**

## A corrida não contou

Duas regras explicam a maioria desses casos.

**Uma corrida é contada pela Shared Memory.** Ela precisa estar em **Project CARS 2**; o app avisa quando não está, mesmo quando outro programa criou o canal. Desligada, o mod nunca vê a sessão começar nem você cruzar a linha, então não há resultado, prêmio, XP nem pontos de campeonato. Você correu; só não existe. O app avisa numa faixa laranja, **Shared Memory desativada no AMS2** — *Sem isso, o mod não consegue ler os resultados nem registrar suas corridas. Ative no AMS2: Opções → Sistema → Shared Memory = "Project CARS 2", depois reinicie o jogo.* — e o jogo avisa na pílula antes de você apertar Start. Veja [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings).

**Os resultados esperam você sair da corrida.** Cruzar a linha não abre os **Resultados**; sair da sessão abre. Enquanto você dirige, o app mostra **Corrida lançada** com **Esperando a corrida terminar…**. Volte ao menu principal do AMS2 e o app vem para a frente com o seu resultado. Duas coisas pulam essa espera: uma corrida simulada, que não tem sessão para sair, e um jogo que parou de responder, caso em que o app dá alguns segundos e abre o resultado assim mesmo, em vez de pedir para você sair de uma corrida que não existe mais.

**A corrida que termina tem que ser a corrida que largou.** O mod confere o circuito e a classe da sessão que está terminando contra os que ele escreveu. Se você mudou algum dos dois nos menus do próprio jogo depois da preparação, aquilo é outra corrida, e ela deliberadamente não é pontuada — sem resultado, sem etapa consumida, nada escrito na sua carreira. O log nomeia os dois lados da divergência quando isso acontece.

Existe ainda uma falha mais rara que vale nomear, porque foi ela que gerou o relato do tipo "acontece comigo de vez em quando": o jogo reinicia um contador interno quando troca de sessão, e o mod usava esse contador para saber se tinha pego um quadro escrito pela metade. Caindo do lado errado desse reinício, todas as leituras eram recusadas, em silêncio, pelo resto da corrida — uma corrida vencida e nada registrado. Isso está resolvido.

**A corrida de calibração continua sendo pedida.** A trava dela só abre quando a corrida é apurada, então tudo acima se aplica. Além disso, o líder precisa cruzar a linha. A página [A corrida de calibração](PT-The-Calibration-Race) tem o detalhe.

**O resultado saiu errado depois que você voltou para os boxes.** Recolher para a garagem é um abandono: o AMS2 marca você como retirado, o mod registra um **DNF** e você fica sem pontos em vez de ficar com a posição em que estava. Se você terminou cedo e quer a corrida apurada com honestidade, use o **Simulate to end** do próprio jogo antes de sair da sessão — é para isso que serve a dica de carregamento *terminou cedo? Aperte 'Simulate to end' para apurar a corrida*. Se você sair no meio, o mod apura pela foto que estava segurando, e ele atualiza essa foto até o momento em que você sai, então o que fica escrito é a última classificação que ele viu, e não o instante em que você desceu do carro. Uma esquisitice relacionada está resolvida: na linha de chegada o AMS2 vira a câmera para outro carro, e o resultado podia ser lido de quem a câmera pegou — a posição de outro, a melhor volta de outro, um DNF que não era seu. Agora a sua linha é encontrada pelo seu próprio nome. A página [Como ler os seus resultados](PT-Reading-Your-Results) cobre o que a apuração consegue e o que não consegue ver.

**Você vence tudo sem dirigir.** Isso é o **Simulação de corrida (debug)**, fazendo exatamente o que diz: *as corridas não abrem no jogo; o mod gera o resultado (na maioria pódios, pode falhar) para testar a progressão da carreira*. Procure por **Simulação de corrida: LIGADA** na tela **Jogar** ou pelo selo **SIM**; o mesmo botão está em **Ajustes**. Desligue e a próxima corrida larga de verdade.

## Problemas conhecidos da 0.8.3

Corridas que não são registradas, um travamento na abertura e convites que não chegam são conhecidos e continuam em aberto. Há outros: veja [Limitações conhecidas](PT-Known-Limitations). Se acontecer com você, envie o seu log.

## Números que parecem errados

**Rating e reputação são dois números.** O canto mostra **RATING**, o seu nível esportivo. Os pontos de reputação são a **REP** que você vê em **Resultados**. [Glossário](PT-Glossary) os põe lado a lado.

**P0 e 0 pontos num campeonato em que você está inscrito.** Não é temporada apagada. **MY CHAMPIONSHIPS** mostra a sua posição na tabela da série, e você não está nessa tabela até uma etapa dela ser apurada, então uma série em que você entrou mas ainda não correu aparece zerada. Ela se preenche com a sua primeira etapa apurada; se você correu uma e continua zerado, aquela etapa não foi apurada e a seção acima é onde olhar. Todas as tabelas são zeradas na virada do ano por definição — o encerramento da temporada anterior fica arquivado, não perdido.

**Cobrado por danos num carro que nunca correu.** Duas coisas diferentes fazem isso, e [Dinheiro](PT-Money) as separa. O **Insurance premium** no **Season end** é cobrado por cada contrato que você tem na virada do ano, inclusive um assinado para uma temporada que não começou, então pode chegar antes da primeira etapa daquela vaga. Danos de uma tentativa que você reiniciou são outra história e não são mais cobrados: a conta do conserto é medida a partir de uma base nova tirada em cada linha de largada, então só a corrida que vale é cobrada e uma última tentativa limpa conta como limpa.

**Toda corrida é mais longa que o tanque.** Isso era um defeito de verdade: o multiplicador media contra uma régua fixa em vez de medir contra a corrida que você estava realmente fazendo, então uma corrida de quatorze voltas pedia combustível para vinte e uma. Agora ele segue só a sua escolha de distância e nunca pode pedir mais do que um tanque.

**A corrida de calibração tem combustível para uma volta.** Mesma falha, mesma correção. A calibração é uma corrida curta fixa que sempre corre a distância inteira, então nada é escalado para ela. Se ainda vê isso, ponha **Consumo de combustível** em **Herdado** em **Ajustes** → **Configuração da corrida** → **Multiplicadores automáticos**.

**Os pneus nunca gastam.** Com **Desgaste de pneus** em **Sim**, *full distance stays at x1, shorter ones scale up to x5*, então uma corrida inteira roda desgaste autêntico e uma curta é elevada para igualar. Pneus verdes a corrida toda querem dizer que a chave está em **Herdado** e é a sua configuração do Automobilista 2 que está rodando. De um jeito ou de outro o seu ajuste global é devolvido depois de cada corrida. [Clima e formato de corrida](PT-Weather-And-Race-Format) tem a linha de prévia que diz os dois eixos antes de lançar.

## O grid na pista

O Automobilista 2 liga cada piloto de IA a um carro pelo nome da pintura. Se esse nome não bate com uma pintura de fato instalada, o jogo joga fora a inscrição inteira daquele carro e põe um piloto dele mesmo, com habilidades padrão — sem erro, sem aviso, e tudo o que você nota é que a IA está estranha e os nomes são de desconhecidos. O mod compara o grid real com o que escreveu, em toda corrida, e escreve a causa e a solução no log de suporte quando poucos demais dos carros que ele consegue julgar são nossos. Ele fica calado num grid curto ou com um único preenchedor genérico, que são situações normais.

| Sintoma | O que é |
|---|---|
| Os nomes na corrida não são os que o app mostra | O app recarrega os grids mudados no jogo em execução. Se falhou, **Os grids na pista estão desatualizados** oferece **Reiniciar o AMS2 agora** e faz por você. |
| O pelotão inteiro são os pilotos anônimos do próprio jogo | O grid foi descartado. Geralmente um pacote de pinturas que renomeou as pinturas para as quais o nosso grid aponta. Remova ou desative, ou regenere os grids em **Ajustes**, depois reinicie o jogo. O log lista os pilotos que ele não reconheceu. |
| Só certos circuitos fazem isso — Monza, Le Mans, os ovais | Essas pistas usam um kit aerodinâmico diferente e o jogo procura o grid sob outro nome de classe. É um achado diferente do de cima e o log diz isso com todas as letras, porque mandar você desinstalar skins que não tinham nada a ver era o erro antigo. O grid é escrito para todas as variantes que conhecemos; se uma escapar, o log imprime o nome da classe para relatar. |
| O mesmo piloto aparece duas vezes, com um número depois do nome | Uma classe que a carreira nunca corre não tem pelotão de campeonato por trás, então o grid repete um elenco curto pelas pinturas e os numera para os nomes serem únicos. Numa classe de carreira cada pessoa aparece uma vez, e a classificação conta um piloto uma vez por etapa, o melhor resultado, por mais vezes que um grid o liste. |
| Um rival mostra um identificador em vez de nome — um prefixo curto e um número longo | Um piloto que o mundo inventou numa virada cujo nome não conseguiu ser montado, então aparece da segunda temporada em diante. Vale relatar com a temporada e a série. |

A página [Rivais e grids](PT-Rivals-And-Grids) explica de onde vem cada campo e por que o tamanho do grid é fixo.

## Botões que não fazem nada

**Assinar uma oferta.** Uma assinatura recusada é nomeada na tela, por exemplo quando falta a licença: **You need the {licence} first**, ou **Você precisa antes da superlicença deste campeonato**. Abra **Perfil** → **Licenças de piloto** para ver o que falta. Veja [As ofertas](PT-Offers) e [Contratos](PT-Contracts).

**Cancelar um contrato entre vários.** Não há um botão único que encerre todos, de propósito. Cada cartão de contrato tem o próprio **Rescindir contrato**, em **Paddock** → **Meus contratos**. Veja [Contratos](PT-Contracts).

**Etapas do calendário que recusam o clique.** Alguns campeonatos — Formula One, WEC, IMSA GTP, Indycar e os grids de GT e protótipos da era de fábrica entre eles — são grids fechados em que você não entra sozinho, e o calendário os pintava como disponíveis e depois recusava em silêncio. Agora dizem **Por convite**, com o caminho: o texto no cartão. As equipes contratam para essas vagas pelo **Paddock**. Etapas de memória de era dessas mesmas classes foram pegas nessa rede por engano e estão abertas de novo, porque o ingresso de uma memória é o carro, não um contrato. Etapas também podem levar **Requer superlicença**, uma licença de piloto que falta, **Requer DLC** ou **Uma corrida por dia**.

**Eventos especiais nos quais você não consegue entrar.** Um cartão de evento só é clicável enquanto está no ar, jogável e com o conteúdo instalado. Cartões futuros e encerrados deliberadamente não são clicáveis, e o selo neles diz qual é o caso. **NEEDS {product}** ou **CONTEÚDO FALTANDO** quer dizer que o evento roda numa pista ou classe que você não tem, e assim que você tiver, o evento abre sozinho. Um evento só para apoiadores é clicável e leva você ao Patreon. Um que não consegue ser montado dá **Não foi possível configurar este evento**. Veja [Eventos especiais](PT-Special-Events).

**O Open event de um convite por e-mail que não fez nada.** Isso era real. O botão procurava o evento na lista carregada na inicialização, e essa lista era lida uma vez, enquanto a cópia nova ainda estava baixando — perca essa corrida e o botão ficava morto pela sessão inteira, sem erro nenhum em lugar nenhum. Agora a lista é relida no momento em que o download chega, e um evento que ainda assim não for encontrado é escrito no log de suporte junto com o que foi pedido. Note também que um evento recém-baixado não aparece dentro de um AMS2 que já está rodando; ele está lá depois de você reiniciar o jogo.

**Um pacote de skins instalado que não mostra INSTALLED.** O selo não é sobre o arquivo que você largou na pasta, é sobre as pinturas dentro do seu jogo: ele conta quantas pinturas do pacote consegue realmente encontrar. Reinicie o AMS2 primeiro, porque o jogo só lê pinturas na abertura, e nem o selo nem a prévia real aparecem antes disso. Se ainda assim recusar, as pinturas no seu jogo não têm os nomes que aquele pacote traz, ou um segundo pacote para o mesmo carro foi instalado depois dele — com dois pacotes para um carro, só o que casa com mais pinturas fica com o selo. Ter o 7-Zip instalado só afeta a descompactação do arquivo, e o caso do 7-Zip ausente diz isso com todas as letras: **Para descompactar o arquivo é preciso o 7-Zip, e ele não foi encontrado neste PC. Instale-o e solte o pacote de novo.** Veja [Skins](PT-Skins).

## Nomes e rótulos que parecem errados

**E-mail com nome interno de pista.** O e-mail pós-corrida, a aba **Tempos** e o log de corrida antes imprimiam o local e a variante colados — "Silverstone Silverstone_Intl_2019". Agora eles são juntados direito, então você recebe o nome legível. O que já foi escrito numa carreira antiga mantém o texto antigo.

**Uma classe arquivada na disciplina errada.** A disciplina é o que agrupa as séries em famílias e as colore em **Corridas** e **Árvore**. Ela é deduzida a partir da série onde isso funciona e declarada explicitamente onde o palpite estava errado, e um lote de séries que antes caía em monopostos — copas de turismo, escadas de entrada, monomarcas de GT, protótipos — agora é nomeado explicitamente. Kartcross é rallycross, os Caterham são a escada de entrada, e os dois batem em todo lugar. Se alguma ainda cair na família errada, reporte o nome da série. Veja [Séries e eras](PT-Series-And-Eras).

**Memories dizendo que você teve vários pais.** Resolvido. A aba **Memórias** deduz o lugar de cada era na sua árvore genealógica a partir do ano de nascimento na sua ficha de piloto, e duas eras que caíam na mesma geração estavam sendo chamadas de pai as duas. Agora só a década mais recente de uma geração é a linha direta — pai, avô, bisavô — e o resto daquela geração são os seus tios e tios-avós, para que a árvore se leia como uma família só. Um ano de nascimento diferente na ficha move a árvore inteira, o que é intencional, não defeito. Veja [Memories](PT-Memories).

## Volantes, controles e entrada

**Seu volante parou de funcionar no jogo.** Comece por aqui, porque quase sempre é a mesma coisa. O mod entra no Automobilista 2 por um arquivo que o app coloca ao lado do executável do jogo antes de abrir, e esse arquivo é o `dinput8.dll` — justamente a biblioteca do Windows que o jogo usa para ler volantes e pedais. O nosso repassa cada chamada direto para a cópia do próprio Windows, então a entrada passa intocada, mas uma cópia velha ou danificada desse arquivo é um volante morto.

Três fatos deixam a solução óbvia:

- O app retira esse arquivo quando você fecha, Alt+F4 incluído, e limpa uma sobra na próxima abertura se ele foi morto em vez de fechado. O Windows não apaga um arquivo que o jogo tem aberto, então, se o AMS2 ainda estiver rodando, o app espera ele sair; se o jogo durar mais que essa espera, a próxima abertura do app resolve.
- Apertar **Jogar** escreve uma cópia nova toda vez. Uma atualização do AMS2 que apague o arquivo não coloca nada em risco — o próximo **Jogar** repõe.
- Abrir o AMS2 direto pela Steam, com o app fechado e o arquivo fora, é o seu jogo puro, sem mod. Esse é o teste para saber se o mod tem alguma coisa a ver.

Então: feche o AMS2, depois abra e feche o app uma vez, depois inicie o AMS2 pela Steam e confira o volante. Se funcionar, abra por **Jogar** de novo. Se o arquivo continua na pasta do jogo com o app fechado, apague à mão. E se você já tinha um `dinput8.dll` seu de outro mod, o nosso nunca o sobrescreve: o seu é posto de lado com o mesmo nome e `.ztobak` no fim e volta quando o nosso sai, e enquanto o nosso está no lugar o mod repassa tudo pelo seu, então ele continua funcionando. [Atualizar e desinstalar](PT-Updating-And-Uninstalling) lista tudo o que o mod escreve na pasta do jogo e quem devolve cada coisa.

**Seu volante não está listado no app.** Isso é outra coisa completamente diferente, e não é defeito. **Ajustes** → **Controle / volante** mostra o que o app enxerga, e um dispositivo aparece como ausente até você encostar nele: **Ainda não foi detectado nenhum dispositivo. Aperte um botão do seu controle ou volante com esta janela em primeiro plano: o navegador não revela um dispositivo até você fazer isso.** Aperte alguma coisa com o app em foco e ele aparece, com o botão ou eixo que você está apertando mostrado ao vivo como **Botão** ou **Eixo** e um número. Os mapeamentos são guardados por dispositivo, então um rig com volante, controle e button box tem três mapeamentos separados, e **Restaurar padrão** desfaz só o que você está olhando. O direcional de um volante chega como eixo e é aceito como tal. Veja [Navegando sem mouse](PT-Navigating-Without-A-Mouse).

**Mais uma regra de entrada, para a preparação em si.** Enquanto o **Setting up your race…** está na tela, o jogo não distingue os seus cliques dos do mod, e um toque no volante cai no mesmo menu. É isso que o **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.** está pedindo.

## Se algo parecer errado

- **"Diz O AMS2 não iniciou a tempo, e eu estava com o antivírus desligado e tudo"** - o antivírus produz o painel **Ponte do AMS2 não iniciada**, nunca um timeout. Um timeout é a Steam lenta, um seletor de abertura esperando resposta ou uma abertura cancelada. Deixe o app aberto; ele se conecta sozinho quando o jogo finalmente responde.
- **"Fica em Connecting… para sempre"** - confira se o AMS2 está mesmo no menu principal e não atrás do seletor de abertura da Steam, e se só há uma cópia do jogo aberta. Duas cópias e nenhuma se conecta.
- **"Meu antivírus chama de vírus. É seguro, e o que excluo?"** - confira primeiro o SHA-256 do instalador contra a lista da versão, depois reporte a detecção ao seu fornecedor. Se ainda quiser uma exceção, são três pastas: a de instalação, `%LOCALAPPDATA%\ZeroToApex` e a do Automobilista 2.
- **"O jogo congelou no menu principal por minutos quando apertei Race"** - a busca de memória por trás de **Setting up your race…**. Ela se foi. Numa build antiga, ligue **Low RAM (experimental)** e relance.
- **"Estou preso na tela sem as mãos"** - esse aviso nunca bloqueia: conta regressivamente e dispara a corrida sozinho, e **Continuar** o pula. O que está parado é a abertura atrás dele. Confira se o AMS2 está rodando e leia o log de suporte.
- **"A pílula diz CHECK THE SETUP"** - leia a segunda linha, que nomeia os grupos que não entraram. Um preset ativo no jogo, uma mudança manual nos menus ou uma janela de desktop escondida em VR são os três motivos usuais.
- **"Não apareceu capa nem pílula"** - algo está envolvendo o renderizador do jogo. O log de suporte o nomeia, e para o Smooth Motion da NVIDIA nomeia também a chave.
- **"Venci e nada foi registrado"** - Shared Memory. A pílula antes da largada teria dito **SHARED MEMORY OFF**. Ajuste no AMS2 e reinicie o jogo.
- **"O app continua esperando e terminei há séculos"** - cruzar a linha não é sair da sessão. Saia até o menu principal do AMS2 e o app vem para a frente com o resultado.
- **"Voltei aos boxes e saiu um DNF"** - abandonar para a garagem é um abandono. Use **Simulate to end** quando quiser terminar antes.
- **"Meu campeonato mostra P0"** - você ainda não encerrou uma etapa naquela série. Não é uma temporada perdida.
- **"O app diz que precisa de uma licença"** - veja **Perfil** → **Licenças de piloto**.
- **"Continuo vencendo sem pilotar"** - **Simulação de corrida (debug)** está ligada. Desligue na tela **Jogar** ou em **Ajustes**.
- **"A IA está estranha e não reconheço os nomes"** - reinicie o AMS2 pelo app primeiro. Se persistir, o grid foi descartado e o log de suporte diz por quê.
- **"Uma etapa de campeonato não abre"** - procure **Por convite**, **Requer superlicença**, **Requer DLC** ou **Uma corrida por dia** nela.
- **"O app fecha sozinho sem erro"** - rode a versão atual uma vez, deixe fechar e envie o `app_panic.log` da pasta de logs com o relato.
- **"Meu volante morreu no jogo depois de uma atualização"** - feche o AMS2, abra e feche o app uma vez para ele limpar o arquivo que põe na pasta do jogo, depois tente o jogo direto pela Steam.
- **"Meu volante não aparece nos Ajustes"** - aperte um botão nele com a janela do app na frente. Nada aparece antes disso.
- **"Quero correr online depois"** - feche o app e reinicie o jogo antes. As dicas de carregamento dizem o mesmo.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
