# Navegando sem mouse

Toda tela do app pode ser usada com as setas do teclado, com um controle ou volante, ou com o ponteiro dentro do headset. Nada aqui depende só do mouse.

## O teclado está sempre valendo

As setas movem o foco para o elemento mais próximo na direção que você apertar, mantendo a linha ou a coluna em vez de escapar na diagonal. Uma moldura marca onde você está. Ela some no instante em que você toca no mouse, porque com um ponteiro na tela você não precisa dela, e volta na próxima tecla apertada.

**Enter** aciona o que estiver dentro da moldura. **Esc** fecha o que estiver aberto.

Mover o foco já rola a tela para você. Quando o próximo item da lista está abaixo do corte, o app traz ele para a vista, então um calendário longo se percorre com a seta para baixo, e não com a barra de rolagem.

**Q** e **E** passam pelas abas da barra de cima, dando a volta nos extremos. As setas nunca pulam entre abas, e isso é de propósito: elas ficam dentro do conteúdo da tela em que você está, então nunca há dúvida se você está apontando para uma aba ou para o que a aba mostra. Um rótulo lá em cima merece atenção enquanto você passa por ele: **REP** seguido de um número de quatro dígitos, embaixo do seu nome, é o seu Rating, não os seus pontos de reputação. O rótulo está no lugar errado e vai ser corrigido. Seus pontos de reputação são o número menor em **Market** (o mercado), embaixo de **REPUTATION**.

Dentro de um campo de texto as setas movem o cursor do texto, como devem. O foco para de andar até você sair do campo.

**Ctrl +** e **Ctrl -** mudam o tamanho da interface; **Ctrl 0** devolve para 100%.

Nada disso depende do botão de controle em **Settings** (as configurações). O teclado funciona com ele em **On** ou em **Off**.

## Um controle ou um volante

Ligue em **Settings** → **Controller / wheel** → **Controller control** → **On**. Os padrões são o que o subtítulo promete: *navegue pelo app com o direcional ou o analógico; A seleciona, B volta, LB/RB trocam de aba.* O analógico esquerdo move o foco tanto quanto o direcional, e segurar uma direção repete o movimento.

**Select / confirm** clica no que estiver dentro da moldura. Num campo de texto ele não clica em nada: o campo é simplesmente onde você está, e o que você digitar vai para lá.

**Back** aciona o botão de voltar da própria tela quando ela tem um, e age como **Esc** quando não tem, fechando uma folha ou uma caixa de diálogo.

Tudo o que estiver plugado funciona ao mesmo tempo. Um volante, uma button box e um controle navegam juntos, cada um com o seu mapeamento, então não existe dispositivo ativo para escolher nem nada para alternar. Um dispositivo remapeado ganha a marca **custom** em **Detected devices** (os dispositivos detectados), e **Reset to defaults** só mexe no que estiver selecionado nessa lista.

Essa lista também é o diagnóstico. Cada linha mostra à direita o que você está apertando naquele dispositivo neste momento — **Button 3**, ou **Axis 9 (-0.71)**. Aperte um botão e observe: se não aparecer nada ali, o app não está recebendo aquele dispositivo, e remapear não vai adiantar. O direcional de um volante costuma chegar como eixo em vez de botões, que é por que o rótulo às vezes diz **Axis**; ele é aceito como mapeamento exatamente como um botão.

Uma lista vazia não quer dizer que o dispositivo esteja com defeito, e o app avisa: *nenhum dispositivo detectado ainda. Aperte um botão no seu controle ou volante com esta janela na frente: o navegador não revela um dispositivo antes disso.*

## Telas longas e listas suspensas

Duas setas ficam encostadas na borda direita do app. Elas só aparecem quando há o que rolar, apagam em cada extremo, e cada toque move um pouco menos que uma tela cheia, para você não perder a referência. Elas existem para um ponteiro — o laser do headset ou o mouse — e não são paradas do foco: com teclado ou controle você rola movendo o foco, que é mais rápido.

As listas suspensas são desenhadas dentro da janela como uma lista de botões comuns com linhas grandes, então o foco anda por elas como por qualquer outra coisa e um laser consegue acertá-las. Cada uma abre já rolada até o valor que você tem, o que faz diferença nas longas, como o ano de nascimento na criação do piloto.

## Apontando dentro do headset

O painel é mirado de duas formas e você não escolhe entre elas. Mexa um controle e o laser dele assume. Deixe os controles parados um ou dois segundos — que é o que acontece com as duas mãos no volante — e a mira passa para onde você está olhando, marcada por um anel no painel.

**O clique é uma tecla. Nunca é só o gatilho, e nunca é encarar alguma coisa por tempo suficiente.** A tecla é a **VR confirm key** (a tecla de confirmação em VR), no bloco embaixo do **Play**, e ela começa como **M**. Essa única tecla clica nos dois modos de mira, e é por isso que só existe um gesto para aprender.

Então, quando o marcador acompanha você pelo painel e confirmar não faz nada, siga esta lista:

- **Olhe para o próprio marcador.** Ele muda no instante em que a tecla é registrada: o anel se preenche. Se ele nunca muda, a tecla não está chegando ao app e o problema é qual tecla é. Se ele muda e nada acontece, o clique saiu e não havia nada clicável embaixo.
- **Confira qual é a tecla.** A **VR confirm key** mostra a atual. Se você acabou de trocar, ela só vale a partir da próxima vez que o jogo abrir, e a linha embaixo dela diz isso.
- **Você não precisa clicar no app antes.** A tecla é lida enquanto o Automobilista 2 segura o foco — é justamente para isso que ela é uma tecla. Também é por isso que uma tecla usada pelo jogo dispara as duas coisas ao mesmo tempo, e por isso o app avisa quando você escolhe uma: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.**
- **Só o gatilho não clica no painel do SteamVR.** Ali o gatilho é do jogo. Use a tecla.
- **Na pista, nada clica.** O painel fica recolhido enquanto você dirige e nada o traz de volta; isso é regra, não defeito.

O analógico do controle rola a lista para a qual você estiver apontando.

## Digitando sem tocar num teclado

Clique num campo de texto com o ponteiro do headset e um teclado abre na parte de baixo do app: letras, números, **⇧** para uma maiúscula, **⌫**, além de **space**, **clear** e **done**. O campo que está recebendo o texto fica contornado em cor, porque com o app em segundo plano não existe cursor piscando para dizer onde as letras estão indo. Não há Ñ nem acentos, e isso é de propósito — quanto menos teclas, menos lugares para errar com os olhos. Use para o nome do seu piloto, o nome de uma equipe, o nome de um perfil ou a busca de pinturas.

Ele só é preparado para partidas em **SteamVR** e **Oculus VR**, não para **Choose in Steam**.

No desktop não existe teclado na tela, e nem precisa: um teclado de verdade digita no campo em que o foco estiver.

## Indo e voltando entre o app e o jogo

Essa é a troca que a maioria faz no Alt+Tab, e o app faz por você.

**Auto-switch focus** (a troca automática de janela), em **Settings** → **App preferences**, é o ajuste. Em **Automatic**, que é como ele vem, os dois trocam de lugar em quatro momentos: quando o Automobilista 2 termina de carregar e chega ao menu principal depois do **Play**, o app vem para a frente; quando você larga para uma corrida, o app se minimiza e deixa você diante do jogo; quando você abandona a corrida e volta ao menu, ele retorna; e quando a sua corrida é apurada, ele volta com **Results** aberto.

Esse último merece ser lido duas vezes. Cruzar a linha de chegada não é sair da corrida. O app espera o jogo voltar ao menu principal antes de vir para a frente, porque aparecer por cima de uma sessão que você ainda precisa encerrar não ajudaria ninguém. Encerre e ele aparece.

Ele volta no estado de janela que você escolheu por último. Os botões do canto superior direito — **Minimize**, **Windowed mode**, **Fullscreen**, **Close** — definem uma preferência, não uma ação isolada: deixe o app em janela e ele volta em janela, no mesmo lugar e do mesmo tamanho, corrida após corrida.

Quando a troca não acontece, é por um destes motivos, e todos eles estão visíveis em algum lugar da tela:

- **Auto-switch focus** está em **Manual**: *desligue para cuidar da janela por conta própria, com os controles do canto superior direito.* Aí as janelas são suas, por escolha.
- Você está em VR com o **VR overlay panel** ligado. O app deliberadamente não puxa o foco nesse caso: tirar o foco do jogo em VR pode travar o carregamento, e o painel já está na sua frente. Use o painel, ou desligue o painel e uma partida em VR passa a se comportar exatamente como uma no monitor.
- O Automobilista 2 não está em janela sem bordas. No modo de gestão, o app cobre a janela do jogo, e uma janela que o jogo detém com exclusividade não pode ser coberta — o foco fica pulando entre os dois em vez de assentar. O assistente de primeira execução confere isso e diz **Borderless is enabled** ou **AMS2 is not in borderless mode**, com o botão **Fix it for me**.
- **Race simulation (debug)** (a simulação de corrida) está ligada. Não há nada para dirigir, então o app fica onde está e a tela de espera diz **Simulating race…**.
- A faixa âmbar **Shared Memory disabled in AMS2** está no ar. O app não consegue ver o que o jogo está fazendo, então não sabe quando você voltou ao menu — e a corrida não está sendo pontuada de qualquer forma. Resolva isso primeiro: *ative no AMS2: Options → System → Shared Memory = "Project CARS 2", depois reinicie o jogo.*

Existe um momento em que você não deve trocar de janela na mão. Enquanto o aviso de tirar as mãos está no ar, o mod está percorrendo os menus do próprio jogo e escrevendo a sua corrida neles, e o jogo não distingue a sua entrada da do mod: *também não dê Alt+Tab na mão. O app sai de cena sozinho e volta quando a corrida acabar.* Espere o **ALL SET**.

## Se algo parecer errado

- **"A troca automática não faz nada e eu tenho que dar Alt+Tab toda vez"** - percorra as cinco causas acima em ordem: **Auto-switch focus** em **Automatic**, janela sem bordas no AMS2 e, em VR, se o **VR overlay panel** está ligado, o que suprime a troca de propósito.
- **"Ele volta por cima de tudo e eu quero em janela"** - aperte uma vez o botão de janela no canto superior direito. Essa escolha fica guardada, e a troca automática passa a respeitá-la.
- **"O app demora uma eternidade para voltar depois da corrida"** - ele está esperando o menu principal do jogo. Saia da sessão no Automobilista 2 e ele aparece.
- **"Meu volante não está em Detected devices"** - aperte um botão nele com a janela do app na frente. Nada é listado antes disso, e isso é o motor de navegador por baixo, não o mod.
- **"O foco anda mas o Select não faz nada"** - se a moldura está num campo de texto, está correto: ali é lugar de digitar, não um botão. Em qualquer outro lugar, confira a que está mapeado o **Select / confirm** naquele dispositivo.
- **"O foco anda sozinho sem eu tocar em nada"** - um eixo está em repouso onde algum mapeamento espera outra coisa. A primeira leitura de cada eixo é tomada como a posição de repouso dele, então um pedal pisado quando o app abriu fica descalibrado até você desconectar e reconectar o dispositivo. Use **Reset to defaults** naquele dispositivo e remapeie.
- **"As setas não sobem para as abas"** - de propósito. Use **Q** e **E**, ou os botões de ombro.
- **"Vejo o ponto do olhar mas confirmar não faz nada"** - quem clica é a **VR confirm key**, que começa como **M**, e o anel se preenche quando ela é registrada. Se você trocou a tecla, ela só vale a partir da próxima abertura do jogo. Só o gatilho não clica no painel do SteamVR.
- **"O marcador não acompanha meus olhos"** - um controle está acordado e fica com a mira enquanto estiver sendo rastreado. Deixe ele parado e fora de vista por um ou dois segundos e a mira volta para o olhar.
- **"O ponto some quando eu olho para fora do painel"** - ele se esconde cerca de um segundo depois que o seu olhar sai do painel, e volta na hora em que você olha para o painel de novo.
- **"Os cliques caem ao lado do que eu estou apontando"** - a imagem do painel ficou velha, não é o ponteiro se comportando mal. Feche e abra de novo pelo **Play**.

## Veja também

- [Jogando em VR](PT-Playing-In-VR)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Settings](PT-Settings)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Como ler os seus resultados](PT-Reading-Your-Results)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Navigating-Without-A-Mouse) · [Español](ES-Navigating-Without-A-Mouse) · **Português** · [Italiano](IT-Navigating-Without-A-Mouse) · [Deutsch](DE-Navigating-Without-A-Mouse) · [Français](FR-Navigating-Without-A-Mouse) · [Русский](RU-Navigating-Without-A-Mouse) · [한국어](KO-Navigating-Without-A-Mouse)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
