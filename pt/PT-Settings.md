# Settings

A última aba: o quanto a IA é dura, o que é escrito em cada corrida, quais carreiras existem e tudo o que o app guarda sobre o seu PC.

## Como chegar lá

**Settings** é a última aba, e as abas só existem enquanto o app está ligado ao Automobilista 2. Antes disso só existe a tela de Play, então um controle que você não acha pode simplesmente estar uma tela atrás — veja [Conectar com o AMS2](PT-Linking-With-AMS2).

A tela é uma coluna só, longa e rolável, encabeçada por **SETTINGS** com o rótulo **Difficulty** e a linha *Sets the overall challenge* (define o desafio geral). Não há botão de salvar em lugar nenhum: cada botão grava no instante em que você o aperta.

## Os blocos, em ordem

| Bloco | O que ele decide | Pertence a |
|---|---|---|
| **Difficulty** | O nível da IA com que as suas corridas rodam | a carreira |
| **AI aggression** | O quanto os rivais atacam e defendem | a carreira |
| **Race setup** | O que o mod escreve no Custom Race a cada corrida | a carreira |
| **Share race data** | Se os resultados das suas corridas saem do seu PC | a carreira |
| **App preferences** | Foco, modo de abertura, tamanho da interface, simulação, tutorial | a instalação |
| **Driver profile** | Seu nome, sexo, nacionalidade e data de nascimento | a carreira |
| **Profiles** | As suas três carreiras | — |
| **Content & DLC** | Quais pacotes o mod trata como se você tivesse | a instalação |
| **Controller / wheel** | Andar pelo app sem mouse | a instalação |
| **Performance** | **Most cars on track** | a instalação |
| **Game assets** | Fotos de carros e mapas de pista | a instalação |
| **Support** | **View log** | — |
| **Updates** | A sua versão, e a instalação da próxima | — |
| **Account** | O seu vínculo com o Patreon | a instalação |

Tudo o que está marcado como *carreira* faz parte do save, então as suas três carreiras podem ter cada uma o seu. Tudo o que está marcado como *instalação* é compartilhado por todas e sobrevive a você apagar todas as carreiras que tiver. [Onde fica o seu save](PT-Where-Your-Save-Lives) mostra em que arquivo cada coisa cai.

Dois blocos podem sumir por completo: **Share race data** e **Content & DLC** só aparecem quando o mod rodando dentro do jogo é tão novo quanto o app. Se você atualizou o app mas o AMS2 ainda está com uma versão anterior carregada, feche o jogo e abra de novo.

## Difficulty

Seis cartas — **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** e **Fixed** — e você escolhe uma. A carta selecionada cresce com o que precisa: **Adaptive** cria um **Manual trim** com botões de menos e mais e um link **See more**, e **Fixed** cria um controle deslizante. As duas mostram o número da IA em corpo grande ao lado de um `/ 120`.

Passar o mouse sobre esse número em **Adaptive** abre **BY CATEGORY**, uma linha por categoria. O **See more** abre **Difficulty by category**, um painel lateral com a trilha de 70 a 120, um cadeado em cada linha e uma chave **Lock all** no topo. Escape ou um clique fora fecham.

Todo esse bloco é assunto de [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI): qual modo aterrissa onde, o que uma corrida ensina ao modo adaptativo e o que um cadeado congela e o que ele não congela.

As descrições das cartas mencionam ajudas, danos e punições. Ignore essa parte: o mod nunca as escreve, em modo nenhum. Elas ficam exatamente onde você as deixou nas opções do próprio AMS2.

## AI aggression

Cinco botões: **Auto**, **Low**, **Medium**, **High** e **Max**, sob a linha *How hard rivals attack and defend*.

O **Auto** nunca passa de **Medium**, em nenhum nível da escada, e isso é de propósito: acima de **Medium** o jogo troca o caráter próprio de cada rival por um valor único para o pelotão inteiro, e o grid deixa de se comportar como um grid de indivíduos. Os Superlicense Tests são a exceção, e o app diz isso — *gate qualifiers always run at maximum*, as provas de acesso sempre rodam no máximo. O raciocínio está em [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI).

## Race setup

Uma linha só, com um botão **Open** que toma a tela. Dentro há quatro blocos: **Auto or Inherited** campo a campo (**Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty**, **Practice & qualifying**), **Auto race multipliers** para desgaste de pneus e consumo, **Safety car / Full Course Yellow** como **On**, **Off** ou **Inherited**, e **Weather** com a sua **Weather source** e a grade de imagens do clima que você permite. **← SETTINGS**, no canto superior esquerdo, traz você de volta.

Tudo o que há ali dentro é [Clima e formato de corrida](PT-Weather-And-Race-Format). A linha que vale levar é a nota sob o primeiro bloco: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* — vale para corridas do calendário; a corrida de calibração, os testes de contrato e os eventos especiais sempre usam a configuração própria deles; e **Inherited** quer dizer que o jogo mantém o que quer que aquele campo tenha sido ajustado por último no Custom Race.

### O Career pace é somente leitura

Sob a linha do **Race setup** fica o **Career pace**, mostrando **Easy**, **Normal** ou **Hard** com uma porcentagem embaixo. Ele não tem botões. Você o escolheu ao criar a carreira e ele é fixo pela vida dela; o único jeito de rodar outro é um perfil novo.

O que ele faz está escrito ao lado: *Scales the money, REP and XP you earn, and it is fixed for this career. It does not change the AI on track: that one tunes itself to your pace.* — ele escala o dinheiro, o REP e o XP que você ganha, é fixo para esta carreira e não muda a IA em pista, que se ajusta sozinha ao seu ritmo.

### O REP dessa frase

O REP a que essa linha se refere são os seus pontos de reputação — a cifra pequena em **Market**, embaixo de **REPUTATION**.

Ele **não** é o número de quatro dígitos no canto superior direito do app, o que aparece rotulado como **REP** sob o seu nome. Aquele número é o seu **Rating**. O rótulo está no lugar errado e vai ser corrigido. Até lá, leia o canto como o seu Rating e leia o **Market** para os seus pontos de reputação. [Glossário](PT-Glossary) põe os dois números lado a lado e explica por que uma oferta pedindo "REP 1400" e uma vaga pedindo "REP 400" estão pedindo coisas diferentes.

## Share race data

Dois botões, **On** e **Off**, na linha **Send race data**: *Class, track, launch settings, result and lap times of each race. Never your name or anything about your PC.* — classe, pista, ajustes de lançamento, resultado e tempos de volta de cada corrida; nunca o seu nome nem nada sobre o seu PC.

Esta é a mesma pergunta que o app fez uma vez, antes do seu primeiro **Play**. Mudar aqui é mudar aquela resposta. Desligue e as corridas que estavam na fila esperando conexão são apagadas em vez de enviadas; deixe ligado e uma corrida que você rodou offline sai sozinha quando a conexão voltar.

## App preferences

Seis linhas, todas lembradas entre sessões e compartilhadas por todas as carreiras.

| Linha | Opções | O que muda |
|---|---|---|
| **Auto-switch focus** | **Automatic** / **Manual** | Se o AMS2 é trazido para a frente quando uma corrida começa e se o app volta quando ela termina. Em **Manual** você mesmo conduz as janelas, com os botões do canto superior direito. |
| **Pre-race reminder** | **On** / **Off** | O painel âmbar de "mãos fora" que faz a contagem enquanto o mod percorre os menus do jogo. Este é o único lugar de onde trazê-lo de volta depois de marcar *don't show this again* no próprio painel. |
| **Game launch mode** | **Flat** / **SteamVR** / **Oculus VR** / **Choose in Steam** | Como o **Play** abre o jogo. As duas opções de VR estão marcadas como **Experimental**. Só vale quando é o app que abre o AMS2; se o jogo já estiver rodando, o **Play** apenas se conecta a ele. |
| **Interface size** | 90% / 100% / 110% / 125% / 150% | Aproxima o conteúdo dentro da mesma janela. Vale na hora. Ctrl + e Ctrl - fazem o mesmo, e Ctrl 0 volta para 100%. |
| **Race simulation (debug)** | **On** / **Off** | Veja abaixo. |
| **Interface tutorial** | **Show again** | Reproduz do zero todos os balões guiados, em todas as telas. Eles são lembrados por instalação, então uma carreira nova não os repete por si só. |

**SteamVR** e **Oculus VR** não são dois nomes para a mesma coisa: um abre o modo OpenVR do jogo e o outro o modo nativo Meta/Oculus, e qual serve para você depende de como o seu headset se conecta. O **Choose in Steam** abre o seletor de lançamento da própria Steam, a única via para a entrada OpenXR do jogo. O painel dentro do headset, o tamanho dele, a distância e a tecla de confirmação não estão aqui — moram ao lado do botão **Play**. Veja [Jogando em VR](PT-Playing-In-VR).

### Race simulation (debug)

É esta a chave por trás de resultados que você não dirigiu.

Com ela ligada, apertar **Race** não abre nada no jogo. O mod inventa o resultado em poucos segundos — quase sempre uma vitória ou um pódio, de vez em quando meio do pelotão, o fundo ou um abandono — e o acerta pelo caminho normal, então o dinheiro, o REP, o XP, os pontos de campeonato, a classificação e a entrada em **Times** são todos escritos na sua carreira exatamente como uma corrida de verdade escreveria. A descrição da própria linha diz isso: *the race is not launched in the game: the mod fabricates the result in a few seconds (almost always a podium, it can fail) so you can test career progress.* — a corrida não é aberta no jogo; o mod fabrica o resultado em poucos segundos (quase sempre um pódio, e pode dar errado) para você testar o progresso da carreira.

Três coisas na tela dizem que ela está ligada, e estão ali justamente para ninguém jogar uma temporada inteira sem perceber:

- A própria linha fica âmbar, título incluído.
- Um selo âmbar **SIM** fica na barra do topo, à esquerda dos seus créditos, em todas as telas.
- A tela de espera depois do lançamento diz **Simulating race…** — *Simulation mode is on: no driving needed. The result will be generated in a few seconds.*, o modo de simulação está ligado, não é preciso dirigir e o resultado vem em poucos segundos — em vez da mensagem de sempre, e o app não sai da frente para o jogo tomar a tela.

Ela existe para testar o progresso de carreira sem gastar uma hora por corrida. Vem desligada, e é a mesma chave do botão **Race simulation: ON / OFF** da tela de Play — desligar uma desliga a outra. O app lembra a escolha e a empurra para o jogo toda vez que se conecta, que é por que uma carreira em que você a ligou semanas atrás continua simulando hoje.

Desligá-la impede que a próxima corrida seja inventada. Ela não volta atrás para remover as que já foram acertadas: essas ficam no save como qualquer outro resultado, e o campeonato em torno delas também se moveu. Se você quer uma corrida limpa, comece um perfil novo.

## Driver profile

Uma linha e um botão **Edit profile**, que abre a mesma ficha que você preencheu ao criar o piloto: nome, sexo, nacionalidade e data de nascimento. O campo de nacionalidade é uma busca que aceita o código do país ou o nome em inglês ou em espanhol.

Editar não é destrutivo — *Your credits, calendar and career progress are untouched.*, os seus créditos, o calendário e o progresso da carreira ficam intocados. Um nome que já pertence a um piloto do grid é recusado, com **That name belongs to a driver on the grid. Pick another one.** Veja [Criar o seu piloto](PT-Creating-Your-Driver).

## Profiles

As suas carreiras, até três, com a nota *Multiple careers at once: each profile keeps its own save* — várias carreiras ao mesmo tempo, cada perfil com o seu próprio save.

Cada linha é uma carreira. A que você está jogando traz um ponto e **ACTIVE** e não tem botões; as outras oferecem **Switch** e **Delete**. Apagar exige dois toques: o primeiro deixa o botão vermelho e o muda para **Delete forever?**, e só o segundo apaga de fato. Deixe alguns segundos e ele se desarma sozinho, e armar outra linha desarma a primeira. Não há como desfazer.

A linha tracejada no fim cria uma carreira: um nome, depois **Career** ou **Sandbox**, depois **Create**.

- **Career** — *Regular career: you start as a rookie with the full onboarding.*, a carreira comum: você começa como estreante, com toda a introdução.
- **Sandbox** — *Sandbox: everything unlocked from the start plus 10,000,000 CR. No calibration race.*, tudo destravado desde o começo mais 10.000.000 CR, e sem corrida de calibração. Uma carreira sandbox leva o selo **SANDBOX** na linha dela pelo resto da vida.

Com três carreiras, o botão **Create** fica esmaecido e a linha embaixo dele fica âmbar: **Max 3 profiles — delete one to add another.**

Trocar de perfil ou criar um reescreve os grids de IA, então aparece um aviso âmbar **Restart AMS2**: *The grids were regenerated for this profile. Restart AMS2 to apply them.* — os grids foram gerados de novo para este perfil; reinicie o AMS2 para aplicá-los. Os grids que estão em pista são os que o jogo leu quando iniciou, então até você reiniciá-lo estará correndo contra os rivais da carreira anterior. O **Got it** dispensa o aviso. Apagar uma carreira não faz o aviso aparecer: nada mudou no grid em que você está correndo.

## Content & DLC

Uma linha com um botão **Manage** que abre uma lista de todos os pacotes do AMS2, cada um marcado como **Track pack**, **Car pack** ou **Cars & tracks**, e cada um com três botões: **Auto**, **On** e **Off**.

O **Auto** segue o que o mod encontra na sua instalação, e a linha sob o nome do pacote diz no que isso deu — **Detected** ou **Not detected**, e depois **on by detection** ou **off by detection**. **On** e **Off** são decisão sua e ficam de pé através de atualizações do jogo e novas detecções.

Deixar um pacote em **Off** faz o mod inteiro se comportar como se você não o tivesse: os carros dele param de aparecer nos grids, as categorias dele travam e as rodadas nas pistas dele são movidas para um circuito substituto. É para isso que serve — conferir o que um amigo sem aquele pacote vê, ou forçar uma substituição que você prefere. [DLC e conteúdo que falta](PT-DLC-And-Missing-Content) cobre como essas substituições aparecem a partir do calendário.

Um pacote que a sua conta Steam não tem carrega um **Not in your Steam account** âmbar, e o botão **On** dele não pode ser apertado: o mod não vai correr conteúdo que a conta não comprou. **Off** e **Auto** continuam funcionando nele.

Se o mod ainda não leu os catálogos do jogo, uma linha âmbar diz isso: **Waiting for the game catalog — launch AMS2 once to detect your content.** A posse leva alguns segundos para assentar depois que o jogo inicia, então se a lista parecer errada logo após o lançamento, feche-a e aperte **Manage** de novo — ela relê a cada vez que você a abre.

## Controller / wheel

O subtítulo é o resumo: *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.* — navegue pelo app com o direcional ou o analógico; A seleciona, B volta, LB/RB trocam de aba.

**Detected devices** lista o que o app de fato enxerga, uma linha por dispositivo, com a contagem de botões e eixos e o rótulo ao vivo do que você estiver apertando naquele instante — **Button 3**, **Axis 9 (-0.71)**. Essa coluna ao vivo é o diagnóstico: se ela se mexe, o dispositivo está chegando ao app.

Uma lista vazia não quer dizer que o seu controle está quebrado, e o app diz isso: *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.* — nenhum dispositivo detectado ainda; aperte um botão do controle ou do volante com esta janela à frente, porque o navegador não revela um dispositivo antes disso. O contador no canto superior direito do bloco diz **No controller** até então, e **Controller connected** depois.

O **Controller control** **On** / **Off** habilita a navegação por foco. Ligue e selecione um dispositivo na lista, e oito ações reconfiguráveis aparecem embaixo: **Up**, **Down**, **Left**, **Right**, **Select / confirm**, **Back**, **Previous tab** e **Next tab**. Aperte uma e ela mostra **Press a button…** até você apertar algo naquele dispositivo; aperte a mesma linha de novo para cancelar. O direcional de um volante chega como eixo e é aceito.

Cada dispositivo guarda os próprios comandos e todos funcionam ao mesmo tempo, então um volante e um controle no mesmo PC não brigam por quem está ativo. Um dispositivo com comandos próprios é marcado como **custom** na lista, e o **Reset to defaults** só reinicia o que você tiver selecionado.

O teclado é separado e está sempre ligado, com chave ou sem ela: as setas movem o foco, Enter ativa, Escape volta, e Q e E trocam de aba. As abas de propósito não são alcançáveis pelas setas. Veja [Navegando sem mouse](PT-Navigating-Without-A-Mouse).

## Performance

Um ajuste só: **Most cars on track**, com **No limit**, **32**, **24**, **20** e **16**.

*Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* — grids maiores são aparados até esse número; os menores ficam como estão, e um fim de semana multiclasse reparte o limite entre as classes. É um ajuste sobre o seu PC, não sobre uma carreira, então as três carreiras o compartilham.

Ele não vale no ar. As letras miúdas dizem **Applies the next time you launch the game**, e no instante em que você o muda a linha fica âmbar e explica a armadilha: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** Como o grid é completado até esse número é assunto de [Rivais e grids](PT-Rivals-And-Grids).

## Game assets

As fotos de carro e os mapas de pista que o app mostra são gerados a partir da sua própria instalação do AMS2 na primeira execução. O **Regenerate** roda isso de novo: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.* — gere de novo depois de uma atualização do AMS2 para pegar carros e pistas novos; as imagens existentes são mantidas e só as que faltam são criadas.

Ele informa **Generating… 12/340** enquanto trabalha e termina com uma contagem de imagens novas, de falhas e das que já existiam. Duas falhas se explicam sozinhas em vez de imprimir um código de erro: o passo de extração precisa do .NET Runtime de 64 bits e diz onde consegui-lo se ele faltar, e ele avisa que é preciso reinstalar se a ferramenta de extração que vem com o app foi danificada ou colocada em quarentena por um antivírus.

## Support

**Activity log**, e um botão **View log** que abre `%LOCALAPPDATA%\ZeroToApex\logs` no Explorer. Essa pasta guarda os arquivos que devem ser anexados quando você reporta um problema: corridas, compras, mudanças de dificuldade, ações do app e o caminho exato de qualquer imagem que não tenha carregado.

O botão abre a pasta mesmo quando nada foi escrito nela ainda. [Reportando um bug](PT-Reporting-A-Bug) diz qual arquivo é qual e o que enviar.

## Updates

**Current version:** com o número da sua versão, e um botão que muda conforme o estado.

| O que a linha diz | Qual é o botão |
|---|---|
| **Checking…** | **Check for updates**, desabilitado |
| **You are up to date** | **Check for updates** |
| **Version 0.6.5 available** | **Install now** |
| **Downloading… 47%** | **Check for updates**, desabilitado |
| **Restarting to apply the update…** | **Check for updates**, desabilitado |
| **Update error:** com o motivo | **Check for updates** |

Quando há atualização disponível, um resumo **What's new** abre embaixo, com um título por mudança e um contador de mudanças; o **Show the detail** expande o parágrafo por trás de cada título e o **Headlines only** os fecha de novo. É o mesmo resumo que o app mostra ao iniciar. O **Install now** baixa e reinicia o app para aplicar. Veja [Atualizar e desinstalar](PT-Updating-And-Uninstalling).

## Account

Se o seu Patreon está vinculado, e o botão para mudar isso. A linha mostra um entre **Not connected**, **Waiting for Patreon in your browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Session expired — reconnect**, ou **Account error:** com o motivo em vermelho.

O **Connect Patreon** abre o Patreon no seu navegador e a linha passa a esperar, com **Cancel** ao lado. Uma vez conectado, o botão vira **Disconnect**. O vínculo é mantido entre aberturas, então isso é perguntado uma vez, não toda vez que você abre o app.

O nível de apoio é o que decide se um evento especial de apoiador é jogável ou apenas uma amostra travada, e conectar ou desconectar destrava ou trava de novo na hora, sem reiniciar o app. Uma sessão que expira derruba você para **Free** sozinha, e o evento trava junto. Veja [Eventos especiais](PT-Special-Events).

## O que não está em Settings

- **O idioma da interface.** É o botão **EN** / **ES** da barra do topo, ao lado dos seus créditos.
- **O painel do headset** — se ele aparece, de que tamanho, a que distância e qual tecla o clica. Esses ficam ao lado do botão **Play**, porque é nesse momento que passam a valer.
- **A duração da corrida.** Ela é escolhida por corrida, na tela de pré-corrida.
- **Ajudas, danos e punições.** O mod nunca as escreve, em modo de dificuldade nenhum. Elas ficam onde você as deixou nas opções do próprio AMS2.
- **Low RAM** e **Restore originals**, o botão que devolve os seus próprios arquivos de pilotos de IA. Os dois estão na tela de Play.

## Se algo parecer errado

- **"Eu venço tudo sem dirigir e os resultados parecem falsos"** - o **Race simulation (debug)** está ligado. Procure o selo âmbar **SIM** na barra do topo, ao lado dos seus créditos; a chave está em **Settings** → **App preferences**, e há uma cópia dela na tela de Play. Desligue e a próxima corrida abre no jogo de verdade. Os resultados inventados que já estão no save continuam lá.
- **"Toda corrida é pódio e eu nunca toco no volante"** - a mesma chave. A tela de espera diz **Simulating race…** em vez de pedir que você dirija; esse é o sinal antes mesmo de o resultado chegar.
- **"Eu não acho o Settings de jeito nenhum"** - as abas só aparecem quando o app está ligado ao AMS2. Antes disso só existe a tela de Play.
- **"Share race data e Content & DLC não estão na tela"** - o mod carregado dentro do jogo é mais antigo que o app. Feche o AMS2 e abra de novo pelo **Play**.
- **"Meu controle diz No controller, mas funciona no jogo"** - aperte um botão dele com a janela do app à frente. Nada aparece em **Detected devices** antes disso.
- **"As oito linhas de botões não estão lá"** - o **Controller control** tem de estar em **On** e um dispositivo tem de estar selecionado em **Detected devices**: as linhas pertencem ao dispositivo selecionado.
- **"Reconfigurei os botões e o meu outro volante perdeu os ajustes"** - não perdeu. Os comandos são por dispositivo, e o **Reset to defaults** só toca no dispositivo selecionado na lista.
- **"Ajustei o Most cars on track e o grid continua do mesmo tamanho"** - ele vale no próximo lançamento. Se o AMS2 já estava aberto quando você mudou, feche e abra o jogo de novo.
- **"Um DLC que eu tenho aparece como Not detected"** - veja se ele está em **Auto**, **On** ou **Off**. Em **Auto**, a linha sob o pacote diz a que a detecção chegou; coloque em **On** para passar por cima disso, e essa escolha sobrevive a atualizações do jogo.
- **"O botão On de um pacote não faz nada"** - a linha diz **Not in your Steam account**. O mod não habilita conteúdo que a conta não tem; **Off** e **Auto** continuam funcionando.
- **"O Career pace não tem botões"** - ele não pode ser mudado. É fixado quando a carreira é criada; um ritmo diferente exige um perfil novo.
- **"Troquei de perfil e os rivais em pista são os errados"** - reinicie o AMS2. O aviso âmbar **Restart AMS2** em **Profiles** está dizendo exatamente isso: o jogo leu os grids quando iniciou.
- **"Apaguei uma carreira sem querer"** - são necessários dois toques e não há como desfazer. Só uma cópia da pasta dela feita por você a traz de volta.
- **"Gerar as imagens de novo falha na hora"** - leia a mensagem. A falta do .NET Runtime de 64 bits e uma ferramenta de extração danificada avisam e dizem o que fazer; qualquer outra coisa vai para o log.
- **"O canto diz REP e o número parece o meu Rating"** - é o seu Rating. O rótulo está fora de lugar e vai ser corrigido; os seus pontos de reputação estão em **Market**, embaixo de **REPUTATION**.

## Veja também

- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Navegando sem mouse](PT-Navigating-Without-A-Mouse)
- [Jogando em VR](PT-Playing-In-VR)
- [Eventos especiais](PT-Special-Events)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Settings) · [Español](ES-Settings) · **Português** · [Italiano](IT-Settings) · [Deutsch](DE-Settings) · [Français](FR-Settings) · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
