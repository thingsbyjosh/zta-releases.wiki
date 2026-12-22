# O que é o Zero to Apex

O Zero to Apex é um modo carreira para o Automobilista 2: um app separado que roda ao lado do jogo, coloca você sem contrato e com reputação zero, e faz você conquistar cada passo. A primeira tela do assistente de configuração o descreve como *A living career layer for Automobilista 2* — uma camada de carreira viva para o Automobilista 2.

## O que ele acrescenta, e o que ele deixa quieto

O AMS2 já tem os carros, as pistas e a corrida. O que ele não tem é um motivo para você entrar numa corrida em vez de outra. Essa é a parte que o Zero to Apex acrescenta:

- Um calendário que só anda para a frente. **Corridas** dispõe a temporada dia a dia sob **Relógio contínuo · gerencie sua agenda**, e uma data que ficou para trás continua para trás.
- Contratos. Equipes te oferecem vagas, você assina ou recusa no **Paddock**, e cumpre o que a equipe espera ou não.
- Dinheiro. Toda corrida tem inscrição e prêmio, e você pode terminar uma temporada mais pobre do que começou.
- Uma escada de sete níveis, de **Kart e Clube** até **Fábrica**, e portões que decidem quais séries te deixam entrar.
- Um paddock que se move sozinho. Os pilotos da IA têm contratos, trocam de equipe, se aposentam e são promovidos, você olhando ou não.

A pilotagem fica intacta. Toda corrida é uma corrida normal de AMS2, no seu jogo, com o seu volante, as suas ajudas e o seu acerto. O app escreve a corrida no Custom Race do jogo para você, sai da frente e lê o resultado de volta quando você termina.

## Um fim de semana de corrida, do começo ao fim

Uma corrida vem antes de tudo isso. Numa carreira nova, **Corridas** não tem calendário nenhum: a aba tem apenas uma **Corrida de calibração**, com carro e circuito já escolhidos, e um botão, **Começar calibração**. Corra e o calendário aparece.

1. Abra **Corridas**. As etapas ficam agrupadas por dia. Cada cartão traz a classe, o circuito, a distância, o tamanho do grid e uma etiqueta dourada de **PRÊMIO**; um cartão trancado diz o que falta, com palavras como **Requer superlicença** (precisa de superlicença) ou **Requer DLC** (precisa do DLC). Aperte **ENTER →**.
2. A tela de pré-corrida põe preço no fim de semana. **Duração** deixa você encurtar a distância, o painel de custos mostra o **custo total estimado da corrida** e você escolhe o carro: um do **YOUR GARAGE** (a sua garagem) ou um dos **AVAILABLE FOR THIS EVENT** (disponíveis para este evento), que você compra com **BUY** ou aluga com **RENT**. **RACE THIS CAR** dispara tudo.
3. O app escreve a corrida no Custom Race do AMS2, sai de cena sozinho e avisa: **Troque para o Automobilista 2 para pilotar. Seu resultado aparece aqui assim que a corrida for registrada.** — passe para o AMS2 e dirija, que o resultado aparece aqui assim que a corrida for apurada.
4. Corra no AMS2, até o fim.
5. Quando o mod tiver apurado, o app diz **Corrida registrada**: *Seu resultado já está pronto. Saia da corrida no Automobilista 2 para voltar ao menu principal, e ele abre aqui.* — o seu resultado chegou; saia da corrida no AMS2 para voltar ao menu principal, e ele abre aqui. Cruzar a linha não basta: a tela de resultados espera você estar de volta ao menu principal do próprio AMS2.
6. **Resultados** abre: a sua posição final, o dinheiro detalhado linha a linha e as cartas **ELO**, **REP** e **EXP**, que dizem o que a corrida fez com a sua carreira.

Um dia pode ter mais de uma etapa e, quando tem, o calendário escreve **Uma corrida por dia** nele: entrar numa transforma a outra em abandono. Todo o resto — reparos, pagamentos de patrocínio, a classificação, se a equipe continua satisfeita com você — se acerta a partir daquele resultado sem que você faça nada.

## Dois programas, uma carreira

O app não substitui o AMS2 e não funciona sem ele. Aperte **Jogar** e ele abre o jogo pela Steam e se prende a ele. Ele não consegue se prender a um jogo que já está aberto: nesse caso o botão passa a dizer **Reiniciar o AMS2**, e apertá-lo explica o motivo — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*, o Windows só lê o arquivo do overlay quando o jogo começa, então o jogo precisa ser reiniciado, e qualquer corrida em andamento se perde — e vira **Sim, fechar e reiniciar**. Ou seja: abra o AMS2 pelo app, não pela Steam.

Duas coisas no AMS2 precisam estar certas, e o app confere as duas. O jogo tem que rodar em janela sem bordas, porque o app cobre a janela do jogo enquanto você administra a carreira. E o **Shared Memory** tem que estar em **Project CARS 2** nas opções do próprio jogo — sem isso, nas palavras do aviso, *the mod can't read results or settle your races*: o mod não consegue ler resultados nem apurar as suas corridas.

Na primeira vez que você abre, um assistente de cinco passos escolhe o idioma, encontra a sua instalação e a pasta de usuário do jogo, confere o modo de janela, oferece montar as fotos dos carros e os mapas das pistas a partir da sua própria cópia do jogo, e termina em **Sua carreira**. As imagens são o passo demorado, e é o único que dá para pular: o app roda com imagens provisórias até você gerá-las, e **Ajustes** → **Assets do jogo** faz isso depois, com **Regenerar**.

Para pôr os seus rivais na pista, o mod escreve os próprios grids de IA na pasta de usuário do AMS2, com backup de qualquer arquivo seu que estivesse lá. **Restaurar originais**, no canto inferior esquerdo da tela **Jogar**, devolve os seus e remove os do mod — feche o AMS2 antes, porque o jogo mantém esses arquivos abertos enquanto roda. Quando pilotos trocam de vaga o app recarrega os grids no jogo em execução; só se isso falhar ele mostra uma faixa com o botão **Reiniciar o AMS2 agora**.

A sua carreira não fica guardada dentro do save do AMS2. Ela mora numa pasta própria, `%LOCALAPPDATA%\ZeroToApex`, e é por isso que atualizar o jogo não põe o seu progresso em risco. Dá para manter várias carreiras lado a lado: **Ajustes** → **Perfis** guarda um save por perfil, no modo **Carreira** ou no **Sandbox**, que o app descreve assim: *everything unlocked from the start plus 10,000,000 CR. No calibration race.* — tudo destravado desde o começo mais 10.000.000 de créditos, e nenhuma corrida de calibração.

## O app, aba por aba

Doze abas correm no topo da janela, mais a engrenagem de **Ajustes**, nesta ordem.

| Aba | Para que serve |
|---|---|
| [O Hub](PT-Hub) | A sua carreira em um olhar: contratos, créditos, rating, o que vem pela frente. |
| [Race](PT-Race) | O calendário mestre. É aqui que as corridas começam. |
| [O Tree](PT-Tree) | A escada inteira numa grade, disciplina por disciplina, com o que cada série travada exige. |
| [Championships](PT-Championships) | As temporadas em que você está inscrito, as que poderia entrar e as classificações. |
| [Race Times](PT-Times) | Toda corrida que você fez, com o grid completo e os tempos de volta. |
| [Paddock](PT-Paddock) | Ofertas, quem pilota onde e até quando, e o que você assinou. Quatro sub-abas: **Ofertas**, **Procura-se piloto**, **Meus contratos**, **O paddock**. |
| [Sponsors](PT-Sponsors) | As suas cartas de patrocínio: os que pagam e os do banco. |
| [Memories](PT-Memories) | Eras históricas. Você entra numa quando tem um carro dela. |
| [Profile](PT-Profile) | O seu histórico completo: faixa de rating, ranking mundial, arco da carreira, licenças de piloto e superlicenças. |
| [Inbox](PT-Inbox) | E-mail de Atenea, a sua manager, além de ofertas, renovações e entrevistas de imprensa. |
| [Garage](PT-Garage) | Os carros que você tem. Uma vaga de equipe te empresta um carro; ter um te deixa entrar por conta própria. |
| [Skins](PT-Skins) | Pinturas para os seus carros e pacotes que você pode instalar no jogo. |
| [Settings](PT-Settings) | Dificuldade, preferências do app, perfis, arquivos e assets do jogo, a sua conta e o log de suporte. |

Não há aba Market: ofertas, vagas abertas, renovações e convites estão todos no **Paddock**.

Algumas telas não são abas e só aparecem quando chega a hora: [A tela de pré-corrida](PT-Pre-Race) antes de sair, [Testes de avaliação](PT-Tryouts) quando uma equipe quer te ver pilotar antes, [A loja de patrocínio](PT-Card-Shop) depois de um pódio e [A virada de temporada](PT-Season-Rollover) no fim de dezembro.

## Rating e reputação

A carreira roda em cima de dois números separados, e é aqui que a maioria dos jogadores novos se enrola.

O seu **Rating** é o seu nível esportivo. Começa em 1250, sempre tem quatro dígitos e se move conforme quem você deixa para trás. A sua **Reputation** é o quanto você é conhecido, contada em pontos. Começa em 0, fica pequena por muito tempo e se move conforme onde você termina e o que você diz à imprensa.

Embaixo do seu nome, no canto superior direito, fica **RATING** com um número de quatro dígitos: o seu nível esportivo. Os pontos de reputação são um número à parte, mostrado como **REP** em **Resultados**.

## O que ele não faz

Ele não pilota por você e não decide a sua corrida. Todo resultado que ele apura é um resultado que você produziu no AMS2.

Ele não entrega conteúdo que você não tem. Uma etapa cujos carros dependem de um pacote que você não comprou fica trancada e diz **Requer DLC**, com o nome do pacote ao lado. Já uma etapa cujo *circuito* pertence a um pacote que você não tem não fica trancada: ela muda para um circuito que você tem e carrega o selo **trocado**; passe o mouse por cima e ele diz em que circuito a etapa correria e a que pacote esse circuito pertence. **Ajustes** → **Conteúdo e DLC** lista o que ele encontrou na sua instalação.

Ele não mexe nos carros, nas pistas nem na física do jogo. O que ele acrescenta às suas pastas do AMS2 são os grids de IA dele, mais o ajuste de vídeo se você tiver pedido que ele corrigisse isso — e guarda uma cópia de segurança dos dois. **Restaurar originais** devolve os grids.

## Se algo parecer errado

- **"Cruzei a linha e o app continua esperando"** - se ele diz **Corrida registrada**, saia da sessão no AMS2 e volte ao menu principal do jogo: a tela de resultado abre lá. Se nunca conta nada, confira a **Shared Memory** nas opções do AMS2. Precisa dizer **Project CARS 2**, e o jogo precisa reiniciar depois de mudar.
- **"Abri o AMS2 pela Steam e o app não se conecta"** - não dá para conectar a um jogo que já estava rodando. O botão vira **Reiniciar o AMS2**; aperte duas vezes e ele fecha o AMS2 e o abre de novo para você. Da próxima vez, aperte **Jogar** no app primeiro.
- **"Os pilotos na pista não são os que o app listou"** - o app normalmente recarrega os grids mudados no jogo em execução. Se falhou, mostra uma faixa com o botão **Reiniciar o AMS2 agora**; aperte-o.
- **"O app diz que minha versão do AMS2 não é suportada"** - uma atualização do jogo chegou antes da do mod. Verifique atualização do mod em vez de forçar: rodar numa build não validada pode travar o jogo.
- **"Continuo vencendo corridas que nunca pilotei"** - **Simulação de corrida (debug)** nos **Ajustes** está ligada, e um selo **SIM** fica na barra superior enquanto estiver. Ela fabrica um resultado em alguns segundos para testar o progresso da carreira e pula a pilotagem por completo.
- **"Uma etapa diz que corre em outro lugar e acho que está travada"** - um selo **trocado** não é uma trava. A etapa corre, num circuito que você tem, porque o do calendário pertence a um pacote que você não tem. Uma etapa travada diz **Requer DLC**.
- **"O app está cobrindo a janela do meu jogo"** - é o modo de gestão, e é por isso que o AMS2 precisa rodar sem bordas. Ele sai da frente sozinho quando uma corrida é lançada.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
