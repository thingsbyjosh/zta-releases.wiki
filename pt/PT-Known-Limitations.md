# Limitações conhecidas

O que o Zero to Apex não consegue fazer, e o que ele faz de um jeito que é melhor você saber agora do que descobrir no meio de uma temporada.

## Quem tem que abrir o jogo é o app. Não há como contornar.

O mod entra no Automobilista 2 por um arquivo que o app deixa na sua pasta do jogo antes de o jogo abrir, e o Windows lê esse arquivo uma vez, na inicialização. O arquivo só fica ali enquanto o app está aberto, e é retirado de novo quando você fecha.

Então um AMS2 aberto pela Steam, por um atalho na área de trabalho ou pela pasta do jogo é o AMS2 puro. Sem carreira, sem os seus grids, sem resultado registrado, sem jeito de se acoplar depois. Passe sempre pelo **Play**.

O VR não muda nada disso. O **Game launch mode** (o modo como o app abre o jogo) com **VR** escolhido, e a linha **VR runtime** embaixo dele — **SteamVR**, **Oculus VR**, **Choose in Steam** — decidem apenas *como* o app abre o jogo. Elas não dão a você um jeito de abrir por conta própria e ficar conectado. Se o AMS2 já estiver aberto quando você apertar **Play**, o botão vira **Restart AMS2** e explica o porquê antes de fechar qualquer coisa: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.**

Não existe ajuste para desligar isso, e não vai existir.

## O AMS2 lê o que a gente escreve uma vez, na abertura

O jogo carrega grids, pinturas e dados de carreira quando inicia e nunca mais olha. Tudo o que muda com o AMS2 rodando chega à pista na próxima abertura, não antes. É o mesmo reinício com cinco disfarces diferentes:

| O que mudou | Onde você vê | O que é preciso |
|---|---|---|
| Pilotos trocaram de vaga depois de uma assinatura ou de uma virada de temporada | Faixa **The grids on track are out of date** — *pilotos mudaram de vaga desde que o AMS2 iniciou. O jogo só lê os grids quando abre, então reinicie para correr contra as formações novas.* | **Restart AMS2 now**, na própria faixa |
| Você instalou uma pintura | **Installed — restart AMS2 to see it** | Reiniciar |
| Você mudou o **Most cars on track** | **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** | Reiniciar |
| Você trocou de perfil de carreira e os grids foram reconstruídos | **The grids were regenerated for this profile. Restart AMS2 to apply them.** | Reiniciar |
| Um novo evento especial foi publicado | Ele aparece em **Special events** quando você reabre o app | Reiniciar o jogo; o convite chega ao seu **Inbox** (os e-mails) na próxima abertura |

Os eventos especiais são consultados toda vez que o app abre, e não por um cronômetro, então reabrir o app é o que traz os novos. Sem conexão, os que você já tinha são mantidos e nada se perde.

## Só janela sem bordas

O AMS2 tem que rodar em modo de janela sem bordas, conferido no assistente de primeira execução, e não há modo de tela cheia nem botão para dispensar a exigência. Se a tela cheia dá mais quadros na sua máquina do que a janela sem bordas, essa diferença é o preço de rodar o mod: o app cobre a janela do jogo no modo de gestão e devolve o foco quando você aperta Race, e nenhuma das duas coisas funciona contra uma janela que o jogo detém com exclusividade.

O que você ganha em troca é que o app não fica desenhando por cima da sua corrida. A partir do momento em que uma corrida começa ele fica minimizado, e só volta para a frente quando você estiver de volta ao menu principal do AMS2. **Settings** (as configurações) → **Auto-switch focus** desliga essa passagem de bastão, se você preferir mexer nas janelas por conta própria. A página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o raciocínio completo e o passo do assistente.

## O que o mod custa enquanto você dirige

O mod roda dentro do Automobilista 2, na mesma thread que desenha os seus quadros, então ele não sai de graça. Duas coisas no app mudam esse custo, e vale testar as duas antes de qualquer outra coisa:

- **Settings** → **Performance** → **Most cars on track** corta grids grandes até um número que você escolhe. **No limit** deixa como está. Vale a partir da próxima abertura do jogo.
- **Low RAM (experimental)**, no canto inferior esquerdo da tela **Play**: *ligue se o AMS2 congela por muito tempo (e a RAM dele dispara) quando você aperta Race. Isso impede o mod de fazer uma varredura pesada da memória enquanto a corrida carrega.* Esse é para um congelamento longo na abertura, não para um engasgo enquanto você dirige.

Um engasgo que se repete não é coisa de adivinhar. Quando um quadro demora muito mais do que deveria, o mod escreve isso no log junto com um detalhamento de qual parte do próprio trabalho comeu o tempo. **Settings** → **Support** → **View log** abre a pasta. Ponha isso no seu relato e a causa vem junto.

Em VR há mais um caso. O painel do headset deveria aparecer nos menus e se recolher enquanto você dirige. Se ele estiver convencido de que você continua nos menus, fica espelhando a janela a corrida inteira, e isso é sentido como um engasgo constante. O motivo de sempre é a Shared Memory desligada no AMS2, que deixa o mod sem como distinguir uma corrida de um menu — a página [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) tem o ajuste.

## Motion rigs precisam do seletor de inicialização da Steam

As ferramentas de compensação de movimento para motion rig precisam do AMS2 aberto no modo OpenXR, e a Steam só oferece esse modo pelo seletor de inicialização dela. As aberturas diretas em VR do app — **SteamVR** e **Oculus VR** — passam direto pelo seletor, então nunca chegam lá.

O caminho é o **Choose in Steam**, descrito no **Game launch mode** exatamente assim: *'Choose in Steam' abre o seletor de inicialização da própria Steam — use para escolher o modo OpenXR do AMS2 (necessário para ferramentas de compensação de motion rig).* A linha **VR runtime** rotula essa opção como **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Ela custa duas coisas. O painel flutuante dentro do headset não é preparado nessa rota, porque o app não tem como saber qual opção você escolheu no seletor, então você cuida da carreira no monitor. E o app não pode responder o seletor por você: se você deixar aquilo parado, a abertura estoura o tempo e você recebe **AMS2 didn't start in time.** enquanto a Steam espera um clique.

## O teclado do headset não tem letras acentuadas

O **On-screen keyboard** (o teclado na tela) com que você digita nomes de piloto e de equipe dentro do headset traz o alfabeto latino simples, números, hífen, ponto e apóstrofo, além de **space**, **clear** e **done**. Sem Ñ, sem acentos, de propósito: cada fileira a mais é mais uma fileira de teclas para errar com o olhar.

Se o seu nome precisa de um caractere que não está ali, digite no desktop, antes de colocar o headset ou com o jogo fechado.

## As punições não são lidas

O mod acompanha a sua corrida pelo canal de memória compartilhada do AMS2, e esse canal carrega uma lista curta: em que posição você está, voltas completadas, se você bateu, se uma volta foi invalidada, se você está sob bandeira preta e quanto dano aerodinâmico o carro carrega. É dessa lista que sai o veredito de **Clean race**.

As punições não estão nela. Uma punição por excesso de velocidade nos boxes, um drive-through, um stop-and-go — o mod não vê nenhuma delas. Nenhuma estraga a sua corrida limpa, e nenhuma aparece em lugar algum de **Results**.

Elas ainda custam alguma coisa, mas só pela posição em que você termina, e só se o jogo tiver terminado de aplicá-las antes de o mod olhar. A classificação que o mod registra é a ao vivo, no momento em que a corrida acaba. Uma punição de tempo que o jogo soma ao seu tempo depois, mudando a ordem na tela de resultados dele, chega tarde demais para ser vista. A tela de pré-corrida faz a mesma observação sobre sair cedo: *para um resultado limpo, espere todo mundo cruzar a linha.*

## As tabelas são indexadas pelo nome que o jogo reporta

A classificação de campeonato se acumula sob o nome que o Automobilista 2 dá ao mod para você — o seu nome de Steam ou de AMS2 —, e não o nome da sua ficha de piloto. A ficha decide o que você lê na tela; o jogo decide sob que nome as tabelas arquivam você.

Quando esses dois deixam de bater, o mod conserta por você. Renomeie-se na ficha e as tabelas se mudam na hora; troque o seu nome de Steam e elas se mudam na primeira vez que o mod vir o nome novo, antes de qualquer pontuação. De qualquer forma, ele funde as suas linhas em todas as tabelas de campeonato daquela carreira, para você continuar sendo um piloto em vez de virar dois. O log registra: *piloto renomeado … tabela(s) de campeonato mudaram com você.*

Duas bordas valem ser conhecidas. A fusão é uma fusão: onde o nome antigo e o novo tiverem resultado na mesma etapa, o melhor sobrevive e o outro some, e não há como desfazer. E o que se muda são as tabelas de campeonato — pontos e posições. Nada mais é reescrito para acompanhar.

## Duas corridas às quais você não consegue ir

Uma etapa não ocupa apenas o dia da corrida. Ela toma um bloco de dias ao redor, e a largura desse bloco depende da série: uma etapa de clube ou de kart toma o dia em que roda e nada mais; uma regional, de GT ou de stock toma também a véspera; uma etapa de monopostos de ponta toma o fim de semana inteiro; e uma etapa que dura um dia ou mais toma quase a semana inteira ao redor. Duas etapas se chocam quando esses blocos se tocam, então uma etapa de sábado num circuito pode se chocar com uma de domingo em outro.

Mesmo dia e mesmo circuito é a exceção. Essas duas só se chocam se os horários de fato se sobrepuserem, o que é o que permite uma dobradinha legítima existir. E uma corrida de memória nunca se choca com nada: ela é tempo livre.

Você é avisado antes de qualquer prejuízo. A aba **Race** (as corridas) põe **⚠** num dia em conflito e o cabeçalho conta, **{n} enrolled · {n} clashes**. Largar numa delas levanta o **Schedule conflict** — *você já tem {série} nesse dia. Correr esta vai marcar aquela como DNF. Continuar?* — com **Race anyway** como o botão que você tem que apertar por conta própria. A aba **Championships** (os campeonatos) marca a etapa que você abriu mão como **Clash**, e qualquer outra corrida daquele dia em outro circuito vira **Elsewhere** depois que você correr, porque o dia já foi gasto.

Esse DNF não é uma linha em branco. Numa série em que você tem contrato, ele conta como uma etapa em que você não apareceu: o seu Rating leva a penalidade de ausência, a falta vai para a ficha do contrato, e faltas suficientes rasgam o contrato antes do fim da temporada.

## Os conflitos são conferidos contra a temporada em que você está, e nada mais

Numa oferta em **Market** (o mercado), o selo **⚠ Calendar conflict** — passe o cursor para ver **Clashes with: …** — compara aquela série com as temporadas em que você *já está inscrito*, usando o calendário deste ano e só as etapas ainda à frente de hoje.

Acordos assinados durante uma janela de transferências começam na temporada seguinte, e uma vaga assinada nessa janela não gera inscrição até o ano virar. Então duas ofertas assinadas na mesma janela podem se chocar entre si a temporada inteira sem que nenhuma das duas exiba o selo. No fim do ano, com a maioria das etapas já corrida, a verificação tem muito pouco a comparar e o selo emudece pelo mesmo motivo.

O selo também só é desenhado em ofertas que você poderia assinar agora. Uma oferta guardada para um nível de carreira mais alto, uma que você já recusou e uma cujo requisito de rating você não cumpre não mostram nada.

Até o ano virar, leia as marcas ⚠ em **Race** e **Championships** como a resposta de verdade, e trate uma segunda assinatura na mesma janela como não conferida.

## Seus arquivos de Custom AI

O mod escreve os grids dele na pasta de pilotos de IA do próprio jogo, e ele não sobrescreve os seus. Para cada classe em que escreve, o seu arquivo é guardado de lado com um backup ao lado antes, e **Settings** → **Game files** → **Restore originals** devolve todos e apaga os nossos: *o mod de carreira escreve os grids de IA dele em UserData\CustomAIDrivers, fazendo backup de qualquer arquivo que você já tivesse… Feche o AMS2 primeiro; o mod vai reescrever os grids dele na próxima vez que você jogar.* Feche o jogo, senão o botão recusa — **Close Automobilista 2 first — its files are in use while the game runs.** — e, quando roda, ele relata o que fez: **Done — {n} of your files restored, {n} mod files removed.**

Classes que o mod nunca corre nunca são tocadas. Já numa classe que ele corre, o seu arquivo não é o que está valendo enquanto o grid do mod está no lugar: os dois não podem ser o pelotão ao mesmo tempo. Restaurar devolve o seu, e o mod escreve o dele de novo na próxima vez que você jogar, então isso é uma troca, não uma fusão.

Se guardar o seu arquivo de lado falhar — arquivo travado por alguma coisa, um problema de permissão, um disco cheio —, o mod não escreve nada para aquela classe em vez de arriscar o seu arquivo. Você corre aquela etapa contra os pilotos do próprio jogo, e não contra os nossos.

Um tipo de etapa roda pilotos genéricos por outro motivo. Circuitos de baixo downforce como Monza e Le Mans, e os ovais, põem os carros em outro kit de carroceria, e o AMS2 então procura o grid sob outro nome de classe. Toda variante que conhecemos está coberta; se alguma não estiver, o mod avisa na pista e nomeia a classe no log para ela poder ser acrescentada. A página [Rivais e grids](PT-Rivals-And-Grids) tem essa verificação por inteiro.

## Só um jogador

Tudo o que o mod faz é para um jogador só. Ele escreve a sua corrida no Custom Race do próprio Automobilista 2, observa e lê o resultado de volta. Não há cooperativo, nem carreira compartilhada, nem lobby online, e nada no projeto aponta para esse lado.

Ir para o online depois de uma sessão de carreira é uma quebra limpa, não uma troca de modo, e o jogo diz isso na tela de pré-corrida: *vai correr online em seguida? Feche o app e reinicie o jogo antes.* Isso retira o arquivo do mod da sua pasta do jogo, que é como uma sessão online deve ser.

## O REP do canto é o seu Rating

O canto superior direito do app, embaixo do seu nome, mostra **REP** seguido de um número de quatro dígitos. Esse número é o seu **Rating**, não os seus pontos de reputação. O rótulo está no lugar errado. Vai ser corrigido.

Até lá, leia aquele canto como o seu Rating. Seus pontos de reputação são o número de dois ou três dígitos em **Market**, embaixo de **REPUTATION**. São dois números diferentes que se movem por motivos diferentes, e a página [Glossário](PT-Glossary) separa os dois direito.

## Se algo parecer errado

- **"Abri o AMS2 por conta própria e o app nunca conectou"** - o jogo lê o arquivo do mod só na inicialização, e o arquivo só fica na sua pasta enquanto o app está aberto. Aperte **Play** e deixe o app fazer.
- **"Quero abrir em VR sem abrir o app antes"** - não dá. A conexão é feita antes de o jogo iniciar, tanto no monitor quanto em VR.
- **"A janela sem bordas me custa quadros e eu quero tela cheia"** - não existe modo de tela cheia. Tente **Settings** → **Performance** → **Most cars on track**.
- **"O jogo engasga a cada poucos segundos com o app acoplado"** - o **View log** em **Settings** → **Support** nomeia qual parte do mod está demorando demais nesses quadros. Em VR, confira se a Shared Memory está mesmo ligada: com ela desligada, o painel do headset continua espelhando a corrida inteira em vez de se recolher.
- **"O AMS2 congela por um minuto quando eu aperto Race"** - **Low RAM (experimental)**, no canto inferior esquerdo da tela **Play**. Vale a partir da próxima abertura do jogo.
- **"Minha compensação de movimento para de funcionar quando o app abre o jogo"** - ela precisa do modo OpenXR do AMS2, que só o seletor da Steam oferece. Coloque o runtime em **Choose in Steam** e conte com o painel do headset desligado nessa rota.
- **"Levei uma punição nos boxes e o app agiu como se nada tivesse acontecido"** - ele não lê punições. Sua corrida limpa é julgada por contato, voltas invalidadas, bandeiras pretas e danos; a punição chega ao mod só pela posição em que você termina.
- **"Terminei na frente de alguém e o app inverteu a gente"** - o mod registra a classificação ao vivo no fim da corrida, então uma punição de tempo aplicada depois da bandeirada não está nela.
- **"Mudei meu nome e a classificação me conta duas vezes"** - renomear na ficha funde na hora; um nome novo de Steam funde na primeira vez que o mod vir. Se os dois nomes pontuaram na mesma etapa, só o melhor resultado sobrevive à fusão.
- **"Corri e outra série virou DNF"** - os dias ocupados por elas se sobrepunham. A caixa **Schedule conflict** avisa antes de você largar, e **Race anyway** é o botão que aceita isso.
- **"As duas corridas eram em dias diferentes e uma virou DNF mesmo assim"** - um fim de semana grande toma os dias ao redor, não só o dia dele. As marcas ⚠ em **Race** mostram os dias que uma etapa de fato ocupa.
- **"A outra corrida daquele dia agora diz Elsewhere"** - você já correu em outro lugar naquele dia. Uma corrida por dia, a não ser que seja o mesmo circuito num horário que não se sobreponha.
- **"Assinei dois acordos e eles se chocam a temporada toda, e nada me avisou"** - o selo de conflito numa oferta só olha para temporadas em que você já está inscrito. Uma segunda assinatura na mesma janela fica sem conferência até o ano virar.
- **"O app vai apagar meus arquivos de piloto de IA?"** - não. Eles têm backup por classe, e **Settings** → **Game files** → **Restore originals** devolve todos.
- **"Restaurei meus arquivos e os grids do mod voltaram"** - eles são reescritos na próxima vez que você joga. Restaurar não é um botão de desligar.
- **"Tem cooperativo ou multijogador?"** - não, e nada disso está planejado.
- **"O canto diz REP mas o número parece o meu rating"** - é o seu Rating mesmo. O rótulo está errado e vai ser corrigido.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
