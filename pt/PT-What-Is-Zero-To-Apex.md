# O que é o Zero to Apex

O Zero to Apex é um modo carreira para o Automobilista 2: um app separado que roda ao lado do jogo, coloca você sem contrato e com reputação zero, e faz você conquistar cada passo. A primeira tela do assistente de configuração o descreve como *A living career layer for Automobilista 2* — uma camada de carreira viva para o Automobilista 2.

## O que ele acrescenta, e o que ele deixa quieto

O AMS2 já tem os carros, as pistas e a corrida. O que ele não tem é um motivo para você entrar numa corrida em vez de outra. Essa é a parte que o Zero to Apex acrescenta:

- Um calendário que só anda para a frente. **Race** (o calendário) mostra a temporada dia a dia, sob a linha **Continuous clock · manage your schedule** (relógio contínuo, a agenda é sua), e uma data que ficou para trás fica para trás.
- Contratos. As equipes oferecem vagas, você negocia, e ou cumpre o objetivo ou perde o carro.
- Dinheiro. Toda corrida tem inscrição e prêmio, e dá para terminar uma temporada mais pobre do que começou.
- Uma escada de sete níveis, do **Karting & Club** até o **Works**, e travas que decidem quais categorias deixam você entrar.
- Um paddock que anda sozinho. Os pilotos de IA têm contrato, trocam de equipe, se aposentam e sobem de nível esteja você olhando ou não.

A pilotagem fica intacta. Toda corrida é uma corrida normal de AMS2, no seu jogo, com o seu volante, as suas ajudas e o seu acerto. O app escreve a corrida no Custom Race do jogo para você, sai da frente e lê o resultado de volta quando você termina.

## Um fim de semana de corrida, do começo ao fim

Uma corrida vem antes de tudo isso. Numa carreira nova, **Race** não tem calendário nenhum: a aba tem apenas uma **Calibration race**, com carro e circuito já escolhidos, e um botão, **Start calibration**. Corra e o calendário aparece.

1. Abra **Race**. As etapas ficam agrupadas por dia. Cada cartão traz a classe, o circuito, a distância, o tamanho do grid e uma etiqueta dourada de **PRIZE**; um cartão trancado diz o que falta, com palavras como **Requires superlicense** (precisa de superlicença) ou **Requires DLC** (precisa do DLC). Aperte **ENTER →**.
2. A tela de pré-corrida põe preço no fim de semana. **RACE LENGTH** deixa você encurtar a distância, o painel de custos mostra o **estimated total race cost** (o custo total estimado da corrida) e você escolhe o carro: um do **YOUR GARAGE** (a sua garagem) ou um dos **AVAILABLE FOR THIS EVENT** (disponíveis para este evento), que você compra com **BUY** ou aluga com **RENT**. **RACE THIS CAR** dispara tudo.
3. O app escreve a corrida no Custom Race do AMS2, sai de cena sozinho e avisa: **Switch to Automobilista 2 to drive. Your result appears here once the race settles.** — passe para o AMS2 e dirija, que o resultado aparece aqui assim que a corrida for apurada.
4. Corra no AMS2, até o fim.
5. Quando o mod tiver apurado, o app diz **Race scored**: *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* — o seu resultado chegou; saia da corrida no AMS2 para voltar ao menu principal, e ele abre aqui. Cruzar a linha não basta: a tela de resultados espera você estar de volta ao menu principal do próprio AMS2.
6. **Results** abre: a sua posição final, o dinheiro detalhado linha a linha e as cartas **ELO**, **REP** e **EXP**, que dizem o que a corrida fez com a sua carreira.

Um dia pode ter mais de uma etapa e, quando tem, o calendário escreve **One race per day** nele: entrar numa transforma a outra em abandono. Todo o resto — reparos, pagamentos de patrocínio, a classificação, se a equipe continua satisfeita com você — se acerta a partir daquele resultado sem que você faça nada.

## Dois programas, uma carreira

O app não substitui o AMS2 e não funciona sem ele. Aperte **Play** e ele abre o jogo pela Steam e se prende a ele. Ele não consegue se prender a um jogo que já está aberto: nesse caso o botão passa a dizer **Restart AMS2**, e apertá-lo explica o motivo — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*, o Windows só lê o arquivo do overlay quando o jogo começa, então o jogo precisa ser reiniciado, e qualquer corrida em andamento se perde — e vira **Yes, close and restart**. Ou seja: abra o AMS2 pelo app, não pela Steam.

Duas coisas no AMS2 precisam estar certas, e o app confere as duas. O jogo tem que rodar em janela sem bordas, porque o app cobre a janela do jogo enquanto você administra a carreira. E o **Shared Memory** tem que estar em **Project CARS 2** nas opções do próprio jogo — sem isso, nas palavras do aviso, *the mod can't read results or settle your races*: o mod não consegue ler resultados nem apurar as suas corridas.

Na primeira vez que você abre, um assistente de cinco passos escolhe o idioma, encontra a sua instalação e a pasta de usuário do jogo, confere o modo de janela, oferece montar as fotos dos carros e os mapas das pistas a partir da sua própria cópia do jogo, e termina em **Your career**. As imagens são o passo demorado, e é o único que dá para pular: o app roda com imagens provisórias até você gerá-las, e **Settings** → **Game assets** faz isso depois, com **Regenerate**.

Para pôr os seus rivais na pista, o mod escreve os próprios grids de IA na sua pasta de usuário do AMS2, guardando uma cópia de qualquer arquivo que você já tivesse lá. **Settings** → **Game files** tem um botão **Restore originals** que devolve os seus e apaga os do mod — feche o AMS2 antes, porque o jogo mantém esses arquivos abertos enquanto roda. O AMS2 lê os grids só quando abre, então, quando os pilotos trocam de carro, o app mostra uma faixa com um botão **Restart AMS2 now**.

A sua carreira não fica guardada dentro do save do AMS2. Ela mora numa pasta própria, `%LOCALAPPDATA%\ZeroToApex`, e é por isso que atualizar o jogo não põe o seu progresso em risco. Dá para manter várias carreiras lado a lado: **Settings** → **Profiles** guarda um save por perfil, no modo **Career** ou no **Sandbox**, que o app descreve assim: *everything unlocked from the start plus 10,000,000 CR. No calibration race.* — tudo destravado desde o começo mais 10.000.000 de créditos, e nenhuma corrida de calibração.

## O app, aba por aba

São treze abas no alto da janela, nesta ordem.

| Aba | Para que serve |
|---|---|
| [O Hub](PT-Hub) | A sua carreira num relance: contratos, créditos, rating, o que vem pela frente. |
| [Race](PT-Race) | O calendário-mestre. É daqui que as corridas saem. |
| [O Tree](PT-Tree) | A escada inteira numa grade só, disciplina por disciplina, com o que cada categoria trancada exige. |
| [Championships](PT-Championships) | As temporadas em que você está inscrito, as que poderia disputar e as classificações. |
| [Race Times](PT-Times) | Todas as corridas que você fez, com o grid completo e os tempos de volta. |
| [Paddock](PT-Paddock) | Ofertas, quem pilota onde e até quando, e com quem você está comprometido. Três sub-abas: **OPPORTUNITIES**, **THE PADDOCK**, **MY CONTRACTS**. |
| [Sponsors](PT-Sponsors) | As suas cartas de patrocínio: as que estão pagando e as que estão no banco. |
| [Memories](PT-Memories) | Eras históricas. Você entra numa quando tem um carro daquela época. |
| [Profile](PT-Profile) | A sua ficha completa: faixa de rating, posição no ranking mundial, arco de carreira, superlicenças. |
| [Inbox](PT-Inbox) | Mensagens da Atenea, a sua empresária, além de ofertas, renovações e entrevistas à imprensa. |
| [Garage](PT-Garage) | Os carros que você tem. Uma vaga de equipe empresta um carro a você; ter um seu deixa você se inscrever por conta própria. |
| [Skins](PT-Skins) | Pinturas para os seus carros e pacotes que dá para instalar no jogo. |
| [Settings](PT-Settings) | Dificuldade, preferências do app, perfis, arquivos e imagens do jogo, a sua conta e o registro de suporte. |

Não existe aba Market. O mercado de pilotos mora dentro do **Paddock**, na primeira sub-aba, **OPPORTUNITIES** — é ali que as ofertas chegam e é para ali que o resto do app manda você quando diz para ir olhá-las. [A tela **Market**](PT-Market) cobre isso.

Algumas telas não são abas e só aparecem quando chega a hora: [A tela de pré-corrida](PT-Pre-Race) antes de você ir para a pista, [A tela de negociação](PT-Negotiation) quando você responde a uma oferta, [Testes de avaliação](PT-Tryouts) quando uma equipe quer ver você pilotar antes, [A loja de patrocínio](PT-Card-Shop) depois de um pódio, e [A virada de temporada](PT-Season-Rollover) no fim de dezembro.

## Rating e reputação, e uma etiqueta que mente

A carreira roda em cima de dois números separados, e é aqui que a maioria dos jogadores novos se enrola.

O seu **Rating** é o seu nível esportivo. Começa em 1250, sempre tem quatro dígitos e se move conforme quem você deixa para trás. A sua **Reputation** é o quanto você é conhecido, contada em pontos. Começa em 0, fica pequena por muito tempo e se move conforme onde você termina e o que você diz à imprensa.

O canto superior direito do app, embaixo do seu nome, mostra a etiqueta **REP** seguida de um número de quatro dígitos. **Esse número é o seu Rating, não os seus pontos de reputação.** A etiqueta está no lugar errado e vai ser corrigida. Até lá, leia aquele canto como o seu Rating; os seus pontos de reputação são o número pequeno em **Paddock** → **OPPORTUNITIES**, sob o título **REPUTATION**. O [Glossário](PT-Glossary) põe as duas escalas lado a lado, junto com o **XP**, que é um terceiro número e o único que sobe o seu nível de carreira.

## O que ele não faz

Ele não pilota por você e não decide a sua corrida. Todo resultado que ele apura é um resultado que você produziu no AMS2.

Ele não entrega conteúdo que você não tem. Uma etapa cujos carros dependem de um pacote que você não comprou fica trancada e diz **Requires DLC**, com o nome do pacote ao lado. Já uma etapa cujo *circuito* pertence a um pacote que você não tem não fica trancada: ela muda para um circuito que você tem e carrega o selo **swapped** (trocado); passe o mouse por cima e ele diz em que circuito a etapa correria e a que pacote esse circuito pertence. **Settings** → **Content & DLC** lista o que ele encontrou na sua instalação.

Ele não mexe nos carros, nas pistas nem na física do jogo. O que ele acrescenta às suas pastas do AMS2 são os grids de IA dele, mais o ajuste de vídeo se você tiver pedido que ele corrigisse isso — e guarda uma cópia de segurança dos dois. **Restore originals** devolve os grids.

## Se algo parecer errado

- **"O canto diz REP, mas aquele número parece o meu ELO"** - é o seu Rating. A etiqueta está errada e vai ser corrigida. Os seus pontos de reputação estão em **Paddock** → **OPPORTUNITIES**, sob **REPUTATION**.
- **"Cruzei a linha e o app continua esperando"** - se ele diz **Race scored**, saia da sessão no AMS2 e volte ao menu principal do jogo: a tela de resultados abre lá. Se ele nunca apura nada, confira o **Shared Memory** nas opções do AMS2. Tem que estar em **Project CARS 2**, e o jogo precisa ser reiniciado depois de você mudar isso.
- **"Abri o AMS2 pela Steam e o app não se conecta"** - ele não consegue se prender a um jogo que já estava rodando. O botão vira **Restart AMS2**; aperte duas vezes e ele fecha o AMS2 e abre de novo para você. Da próxima vez, aperte **Play** no app primeiro.
- **"Os pilotos na pista não são os que o app listou"** - o AMS2 lê os grids só quando abre. Reinicie o jogo; o app mostra uma faixa com um botão **Restart AMS2 now** quando esse é o motivo.
- **"O app diz que a minha versão do AMS2 não é suportada"** - uma atualização do jogo chegou antes da atualização do mod. Procure uma atualização do mod em vez de forçar: rodar numa versão não validada pode travar o jogo.
- **"Fico vencendo corridas que nunca dirigi"** - o **Race simulation (debug)** em **Settings** está ligado, e uma etiqueta **SIM** fica na barra de cima enquanto isso durar. Ele fabrica um resultado em alguns segundos para dar para testar o progresso da carreira, e pula a pilotagem por completo.
- **"Uma etapa diz que corre em outro lugar e acho que está trancada"** - o selo **swapped** não é uma trava. A etapa acontece, num circuito que você tem, porque o do calendário pertence a um pacote que você não tem. Uma etapa trancada diz **Requires DLC**.
- **"O app está cobrindo a janela do meu jogo"** - isso é o modo de administração, e é por isso que o AMS2 tem que rodar em janela sem bordas. Ele sai de cena sozinho quando uma corrida é lançada.

## Veja também

- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Instalação](PT-Installing)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Criar o seu piloto](PT-Creating-Your-Driver)
- [A corrida de calibração](PT-The-Calibration-Race)
- [Sua primeira corrida, do início ao fim](PT-Your-First-Race-Start-To-Finish)
- [Glossário](PT-Glossary)
- [A escada e o acesso às séries](PT-The-Ladder-And-Series-Access)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Limitações conhecidas](PT-Known-Limitations)

---

[English](What-Is-Zero-To-Apex) · [Español](ES-What-Is-Zero-To-Apex) · **Português** · [Italiano](IT-What-Is-Zero-To-Apex) · [Deutsch](DE-What-Is-Zero-To-Apex) · [Français](FR-What-Is-Zero-To-Apex) · [Русский](RU-What-Is-Zero-To-Apex) · [한국어](KO-What-Is-Zero-To-Apex)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
