# Limitações conhecidas

O que o Zero to Apex não consegue fazer, e o que ele faz de um jeito que é melhor você saber agora do que descobrir no meio de uma temporada.

## Problemas conhecidos na 0.8.3

- **Carros comprados antes da 0.8.3** ainda podem ser revendidos do jeito antigo, assim como um carro comprado com desconto de 100 %.
- **Os testes** ainda podem mudar o seu rating, XP e REP. Não foi confirmado que um teste nunca pontua num campeonato.
- **Resultados não registrados.** Alguns jogadores relatam corridas que não são registradas. O app avisa quando o AMS2 tem um bloco de Shared Memory que nunca é preenchido; outras causas continuam em aberto. Envie o seu log se acontecer com você.
- **Convites que não chegam.** Alguns jogadores de alto nível relatam não receber nenhum. Nenhuma regra mudou nesta versão.
- **O ritmo da IA na classificação** pode parecer muito mais rápido que na corrida.
- **Travamento na abertura** relatado por um jogador. Ainda sem correção.
- **Entrar numa etapa futura** pode mostrar duas datas diferentes no aviso, a de chegada e a da corrida.
- **Alguns pilotos F-Classic** (Erik Comas, Mauricio Gugelmin) ainda faltam na lista de pilotos.
- **As fotos novas de carros** não aparecem até você regenerar os assets do jogo (**Ajustes** → **Assets do jogo** → **Regenerar**).
- **VR por Virtual Desktop e SteamVR pode engasgar**, com ou sem o mod.

## Quem tem que abrir o jogo é o app. Não há como contornar.

O mod entra no Automobilista 2 por um arquivo que o app deixa na sua pasta do jogo antes de o jogo abrir, e o Windows lê esse arquivo uma vez, na inicialização. O arquivo só fica ali enquanto o app está aberto, e é retirado de novo quando você fecha.

Então um AMS2 aberto pela Steam, por um atalho na área de trabalho ou pela pasta do jogo é o AMS2 puro. Sem carreira, sem os seus grids, sem resultado registrado, sem jeito de se acoplar depois. Passe sempre pelo **Jogar**.

O VR não muda nada disso. O **Modo de lançamento** (o modo como o app abre o jogo) com **VR** escolhido, e a linha **Runtime de VR** embaixo dele — **SteamVR**, **Oculus VR**, **Escolher no Steam** — decidem apenas *como* o app abre o jogo. Elas não dão a você um jeito de abrir por conta própria e ficar conectado. Se o AMS2 já estiver aberto quando você apertar **Jogar**, o botão vira **Reiniciar o AMS2** e explica o porquê antes de fechar qualquer coisa: **O AMS2 já está aberto. O Windows só lê o arquivo do overlay quando o jogo inicia, então é preciso reiniciá-lo. Qualquer corrida em andamento será perdida.**

Não existe ajuste para desligar isso, e não vai existir.

## O AMS2 lê o que a gente escreve uma vez, na abertura

O jogo carrega pinturas e configurações ao iniciar, então a maioria das mudanças feitas com o AMS2 rodando chega à pista na próxima abertura. Os grids de pilotos são a exceção: o app os recarrega sem reiniciar.

| O que mudou | Onde você vê | O que é preciso |
|---|---|---|
| Pilotos trocaram de vaga depois de uma assinatura ou virada de temporada | Nada: o app recarrega os grids no jogo em execução. Só se isso falhar, uma janela, **Os grids na pista estão desatualizados** | **Reiniciar o AMS2 agora** nessa janela, ou **Ignorar** para continuar correndo com as escalações antigas. |
| Você instalou uma pintura | **Installed — restart AMS2 to see it** | Reiniciar |
| Você mudou **Máximo de carros na pista** | **Novo limite salvo. O AMS2 lê isso ao iniciar — se o jogo já estiver aberto agora, reinicie para correr com esse limite.** | Reiniciar |
| Você trocou de perfil de carreira e os grids foram reconstruídos | **Os grids foram regenerados para este perfil. Reinicie o AMS2 para aplicá-los.** | Reiniciar |
| Um novo evento especial foi publicado | Aparece em **Eventos especiais** quando você reabre o app | Reinicie o jogo; o convite chega à sua **Caixa de entrada** na próxima abertura |

Os eventos especiais são consultados toda vez que o app abre, e não por um cronômetro, então reabrir o app é o que traz os novos. Sem conexão, os que você já tinha são mantidos e nada se perde.

## Só janela sem bordas

O AMS2 tem que rodar em modo de janela sem bordas, conferido no assistente de primeira execução, e não há modo de tela cheia nem botão para dispensar a exigência. Se a tela cheia dá mais quadros na sua máquina do que a janela sem bordas, essa diferença é o preço de rodar o mod: o app cobre a janela do jogo no modo de gestão e devolve o foco quando você aperta Race, e nenhuma das duas coisas funciona contra uma janela que o jogo detém com exclusividade.

O que você ganha em troca é que o app não fica desenhando por cima da sua corrida. A partir do momento em que uma corrida começa ele fica minimizado, e só volta para a frente quando você estiver de volta ao menu principal do AMS2. **Ajustes** → **Troca automática de foco** desliga essa passagem de bastão, se você preferir mexer nas janelas por conta própria. A página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o raciocínio completo e o passo do assistente.

## O que o mod custa enquanto você dirige

O mod roda dentro do Automobilista 2, na mesma thread que desenha os seus quadros, então ele não sai de graça. Duas coisas no app mudam esse custo, e vale testar as duas antes de qualquer outra coisa:

- **Ajustes** → **Desempenho** → **Máximo de carros na pista** corta grids grandes até um número que você escolhe. **Sem limite** deixa como está. Vale a partir da próxima abertura do jogo.
- **Low RAM (experimental)**, no canto inferior esquerdo da tela **Jogar**: *ligue se o AMS2 congela por muito tempo (e a RAM dele dispara) quando você aperta Race. Isso impede o mod de fazer uma varredura pesada da memória enquanto a corrida carrega.* Esse é para um congelamento longo na abertura, não para um engasgo enquanto você dirige.

Um engasgo que se repete não é coisa de adivinhar. Quando um quadro demora muito mais do que deveria, o mod escreve isso no log junto com um detalhamento de qual parte do próprio trabalho comeu o tempo. **Ajustes** → **Suporte** → **Ver registro** abre a pasta. Ponha isso no seu relato e a causa vem junto.

Em VR há mais um caso. O painel do headset deveria aparecer nos menus e se recolher enquanto você dirige. Se ele estiver convencido de que você continua nos menus, fica espelhando a janela a corrida inteira, e isso é sentido como um engasgo constante. O motivo de sempre é a Shared Memory desligada no AMS2, que deixa o mod sem como distinguir uma corrida de um menu — a página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o ajuste.

## Motion rigs precisam do seletor de inicialização da Steam

As ferramentas de compensação de movimento para motion rig precisam do AMS2 aberto no modo OpenXR, e a Steam só oferece esse modo pelo seletor de inicialização dela. As aberturas diretas em VR do app — **SteamVR** e **Oculus VR** — passam direto pelo seletor, então nunca chegam lá.

O caminho é o **Escolher no Steam**, descrito no **Modo de lançamento** exatamente assim: *'Choose in Steam' abre o seletor de inicialização da própria Steam — use para escolher o modo OpenXR do AMS2 (necessário para ferramentas de compensação de motion rig).* A linha **Runtime de VR** rotula essa opção como **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Ela custa duas coisas. O painel flutuante dentro do headset não é preparado nessa rota, porque o app não tem como saber qual opção você escolheu no seletor, então você cuida da carreira no monitor. E o app não pode responder o seletor por você: se você deixar aquilo parado, a abertura estoura o tempo e você recebe **O AMS2 não iniciou a tempo.** enquanto a Steam espera um clique.

## O teclado do headset não tem letras acentuadas

O **Teclado na tela** com que você digita nomes de piloto e de equipe dentro do headset traz o alfabeto latino simples, números, hífen, ponto e apóstrofo, além de **espaço**, **limpar** e **pronto**. Sem Ñ, sem acentos, de propósito: cada fileira a mais é mais uma fileira de teclas para errar com o olhar.

Se o seu nome precisa de um caractere que não está ali, digite no desktop, antes de colocar o headset ou com o jogo fechado.

## As punições não são lidas

O mod acompanha a sua corrida pelo canal de memória compartilhada do AMS2, e esse canal carrega uma lista curta: em que posição você está, voltas completadas, se você bateu, se uma volta foi invalidada, se você está sob bandeira preta e quanto dano aerodinâmico o carro carrega. É dessa lista que sai o veredito de **Corrida limpa**.

As punições não estão nela. Uma punição por excesso de velocidade nos boxes, um drive-through, um stop-and-go — o mod não vê nenhuma delas. Nenhuma estraga a sua corrida limpa, e nenhuma aparece em lugar algum de **Resultados**.

Elas ainda custam alguma coisa, mas só pela posição em que você termina, e só se o jogo tiver terminado de aplicá-las antes de o mod olhar. A classificação que o mod registra é a ao vivo, no momento em que a corrida acaba. Uma punição de tempo que o jogo soma ao seu tempo depois, mudando a ordem na tela de resultados dele, chega tarde demais para ser vista. A tela de pré-corrida faz a mesma observação sobre sair cedo: *para um resultado limpo, espere todo mundo cruzar a linha.*

## As tabelas são indexadas pelo nome que o jogo reporta

A classificação de campeonato se acumula sob o nome que o Automobilista 2 dá ao mod para você — o seu nome de Steam ou de AMS2 —, e não o nome da sua ficha de piloto. A ficha decide o que você lê na tela; o jogo decide sob que nome as tabelas arquivam você.

Quando esses dois deixam de bater, o mod conserta por você. Renomeie-se na ficha e as tabelas se mudam na hora; troque o seu nome de Steam e elas se mudam na primeira vez que o mod vir o nome novo, antes de qualquer pontuação. De qualquer forma, ele funde as suas linhas em todas as tabelas de campeonato daquela carreira, para você continuar sendo um piloto em vez de virar dois. O log registra: *piloto renomeado … tabela(s) de campeonato mudaram com você.*

Duas bordas valem ser conhecidas. A fusão é uma fusão: onde o nome antigo e o novo tiverem resultado na mesma etapa, o melhor sobrevive e o outro some, e não há como desfazer. E o que se muda são as tabelas de campeonato — pontos e posições. Nada mais é reescrito para acompanhar.

## Duas corridas às quais você não consegue ir

Uma etapa não ocupa apenas o dia da corrida. Ela toma um bloco de dias ao redor, e a largura desse bloco depende da série: uma etapa de clube ou de kart toma o dia em que roda e nada mais; uma regional, de GT ou de stock toma também a véspera; uma etapa de monopostos de ponta toma o fim de semana inteiro; e uma etapa que dura um dia ou mais toma quase a semana inteira ao redor. Duas etapas se chocam quando esses blocos se tocam, então uma etapa de sábado num circuito pode se chocar com uma de domingo em outro.

Mesmo dia e mesmo circuito é a exceção. Essas duas só se chocam se os horários de fato se sobrepuserem, o que é o que permite uma dobradinha legítima existir. E uma corrida de memória nunca se choca com nada: ela é tempo livre.

Você é avisado antes de qualquer prejuízo. A aba **Corridas** põe **⚠** num dia em conflito e o cabeçalho conta, **{n} enrolled · {n} clashes**. Largar numa delas levanta o **Conflito de agenda** — *você já tem {série} nesse dia. Correr esta vai marcar aquela como DNF. Continuar?* — com **Correr mesmo assim** como o botão que você tem que apertar por conta própria. A aba **Campeonatos** marca a etapa que você abriu mão como **Conflito**, e qualquer outra corrida daquele dia em outro circuito vira **Outra sede** depois que você correr, porque o dia já foi gasto.

Esse DNF não é uma linha em branco. Numa série em que você tem contrato, ele conta como uma etapa em que você não apareceu: o seu Rating leva a penalidade de ausência, a falta vai para a ficha do contrato, e faltas suficientes rasgam o contrato antes do fim da temporada.

## Avisos de conflito

Antes de você assinar, o app avisa de conflitos com o que você já assinou e com as ofertas ainda abertas, etapa por etapa, incluindo o calendário da temporada seguinte durante uma janela de transferências. Ele avisa e não te bloqueia.

## Seus arquivos de Custom AI

O mod escreve os grids na pasta de pilotos de IA do próprio jogo enquanto o app está aberto, e devolve a pasta quando você o fecha. Para cada classe que ele escreve, o seu arquivo é primeiro separado com um backup ao lado; fechar o app remove os arquivos do mod e devolve os seus, então o AMS2 iniciado sozinho corre com os seus arquivos. Os grids são escritos de novo na próxima vez que você abre o app. **Restaurar originais**, no canto inferior esquerdo da tela **Jogar**, faz o mesmo à mão, a qualquer momento: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had… Close AMS2 first; the mod will rewrite its grids next time you play.* Feche o jogo ou o botão recusa — **Feche o Automobilista 2 primeiro — os arquivos dele estão em uso enquanto o jogo roda.** — e quando roda ele relata o que fez: **Done — {n} of your files restored, {n} mod files removed.**

Classes que o mod nunca corre nunca são tocadas. Já numa classe que ele corre, o seu arquivo não é o que está valendo enquanto o grid do mod está no lugar: os dois não podem ser o pelotão ao mesmo tempo. Restaurar devolve o seu, e o mod escreve o dele de novo na próxima vez que você jogar, então isso é uma troca, não uma fusão.

Se guardar o seu arquivo de lado falhar — arquivo travado por alguma coisa, um problema de permissão, um disco cheio —, o mod não escreve nada para aquela classe em vez de arriscar o seu arquivo. Você corre aquela etapa contra os pilotos do próprio jogo, e não contra os nossos.

Um tipo de etapa roda pilotos genéricos por outro motivo. Circuitos de baixo downforce como Monza e Le Mans, e os ovais, põem os carros em outro kit de carroceria, e o AMS2 então procura o grid sob outro nome de classe. Toda variante que conhecemos está coberta; se alguma não estiver, o mod avisa na pista e nomeia a classe no log para ela poder ser acrescentada. A página [Rivais e grids](PT-Rivals-And-Grids) tem essa verificação por inteiro.

## Só um jogador

Tudo o que o mod faz é para um jogador só. Ele escreve a sua corrida no Custom Race do próprio Automobilista 2, observa e lê o resultado de volta. Não há cooperativo, nem carreira compartilhada, nem lobby online, e nada no projeto aponta para esse lado.

Ir para o online depois de uma sessão de carreira é uma quebra limpa, não uma troca de modo, e o jogo diz isso na tela de pré-corrida: *vai correr online em seguida? Feche o app e reinicie o jogo antes.* Isso retira o arquivo do mod da sua pasta do jogo, que é como uma sessão online deve ser.

## Se algo parecer errado

- **"Abri o AMS2 sozinho e o app nunca se conectou"** - o jogo só lê o arquivo do mod na inicialização, e o arquivo só está na sua pasta enquanto o app está aberto. Aperte **Jogar** e deixe o app fazer.
- **"Quero abrir em VR sem abrir o app antes"** - não dá. A conexão é feita antes de o jogo iniciar, tanto na tela quanto em VR.
- **"A janela sem bordas me custa frames e quero tela cheia"** - não há modo de tela cheia. Tente **Ajustes** → **Desempenho** → **Máximo de carros na pista**.
- **"O jogo engasga a cada poucos segundos com o app acoplado"** - **Ver registro** em **Ajustes** → **Suporte** diz que parte do mod está demorando demais nesses quadros. Em VR, confira se a Shared Memory está mesmo ligada: desligada, o painel do headset fica espelhando a corrida inteira em vez de se recolher.
- **"O AMS2 congela um minuto quando aperto Corridas"** - **Low RAM (experimental)**, no canto inferior esquerdo da tela **Jogar**. Vale na próxima vez que você abrir o jogo.
- **"Minha compensação de movimento para quando o app abre o jogo"** - ela precisa do modo OpenXR do AMS2, que só o seletor da Steam oferece. Coloque o runtime em **Escolher no Steam** e conte que o painel do headset fique desligado nessa rota.
- **"Levei uma punição de pit lane e o app agiu como se nada tivesse acontecido"** - ele não lê punições. A sua corrida limpa é julgada por contato, voltas invalidadas, bandeiras pretas e danos; a punição só chega ao mod pela posição em que você termina.
- **"Terminei à frente de alguém e o app nos tem ao contrário"** - o mod registra a classificação ao vivo no fim da corrida, então uma punição de tempo somada depois da bandeirada não está nela.
- **"Mudei meu nome e a classificação me conta duas vezes"** - renomear o cartão as junta na hora; uma troca de nome na Steam junta na próxima vez que o mod a vê. Se os dois nomes pontuaram na mesma etapa, só o melhor resultado sobrevive.
- **"Corri e outra série deu DNF"** - os dias ocupados se sobrepuseram. O diálogo **Conflito de agenda** avisa antes de você lançar, e **Correr mesmo assim** é o botão que aceita.
- **"As duas corridas eram em dias diferentes e mesmo assim uma deu DNF"** - um fim de semana grande ocupa os dias em volta, não só o próprio. As marcas ⚠ em **Corridas** mostram os dias que uma etapa realmente toma.
- **"A outra corrida daquele dia agora diz Em outro lugar"** - você já correu em outro lugar naquele dia. Uma corrida por dia, a não ser que seja o mesmo circuito num horário que não se sobrepõe.
- **"O app vai apagar os meus arquivos de pilotos de IA?"** - não. Eles têm backup por classe e **Restaurar originais** na tela **Jogar** os devolve.
- **"Restaurei meus arquivos e os grids do mod voltaram"** - eles são reescritos na próxima vez que você joga. Restaurar não é um interruptor de desligar.
- **"Tem co-op ou multiplayer?"** - não, e não há nada planejado.

## Veja também

- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Jogando em VR](PT-Playing-In-VR)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Rivais e grids](PT-Rivals-And-Grids)
- [O relógio e o calendário](PT-The-Clock-And-The-Calendar)
- [Eventos especiais](PT-Special-Events)
- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)
- [Reportando um bug](PT-Reporting-A-Bug)

---

[English](Known-Limitations) · [Español](ES-Known-Limitations) · **Português** · [Italiano](IT-Known-Limitations) · [Deutsch](DE-Known-Limitations) · [Français](FR-Known-Limitations) · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
