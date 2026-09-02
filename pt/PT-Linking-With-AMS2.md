# Conectar com o AMS2

O Zero to Apex roda dentro do Automobilista 2. Enquanto os dois não estiverem conectados, você tem a tela do **Play** e nada mais: sem abas, sem carreira. O app faz essa conexão sozinho, toda vez, a partir do botão **Play**.

## O app tem que ser quem abre o jogo

Aperte **Play** e o botão vai narrando cada etapa: **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…**. Por trás dessas palavras, o app põe o arquivo de overlay dele na sua pasta do Automobilista 2, abre o jogo pela Steam, espera o jogo aparecer e depois fica conversando com ele enquanto você joga.

A ordem é o ponto todo, e o próprio app diz isso quando precisa reiniciar o jogo para você: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — o AMS2 já está aberto; o Windows só lê o arquivo do overlay quando o jogo começa, então ele precisa ser reiniciado, e qualquer corrida em andamento se perde. Um jogo que já está rodando não pode ser acessado depois. Não existe uma segunda porta.

Embaixo do botão, o **Game launch mode** decide como o jogo é aberto: **Flat** (tela comum) ou **VR**. Escolher **VR** abre a lista de runtimes logo abaixo — **SteamVR**, **Oculus VR**, **Choose in Steam** — junto com os ajustes do painel do headset.

## Abrir o AMS2 por conta própria não conecta, e não existe ajuste para isso

Esse arquivo é o `dinput8.dll`, e ele vai ao lado do executável do jogo. O app o copia para lá quando você aperta **Play** e o retira quando você fecha o app; se o app foi encerrado à força em vez de fechado, a cópia que sobrou é limpa na próxima vez que ele abrir. Sem esse arquivo, abrir o Automobilista 2 pela Steam, por um atalho na área de trabalho ou pela pasta do jogo entrega o AMS2 puro: sem carreira, sem os seus grids, sem resultado registrado. Nenhum ajuste muda isso. Vá sempre pelo **Play**.

Dois efeitos colaterais dessa arrumação valem ser conhecidos. Se você já tinha um `dinput8.dll` seu, de outro mod, o seu é movido para o lado antes de o nosso entrar e volta ao lugar quando o nosso sai, de modo que um nunca sobrescreve o outro. E o Windows não deixa o app apagar um arquivo que o jogo ainda tem aberto, então fechar o app com o AMS2 ainda rodando faz o app esperar o jogo sair primeiro. Essa espera termina em cerca de meio minuto. Se o jogo durar mais que isso, o arquivo fica onde está até a próxima vez que você abrir o app — e, nessa brecha, abrir o AMS2 por conta própria de fato carrega o mod, sem nenhum app para conversar com ele.

Há um caso em que o app se conecta de propósito a um jogo que não foi ele quem abriu. Feche o app e deixe o AMS2 rodando: o mod continua carregado dentro do jogo, e abrir o app de novo o reconecta direto. É só isso que a linha embaixo do botão quer dizer com **Start AMS2 or press Play to link up.** Partindo do zero, com a pasta do jogo limpa, abrir o AMS2 por conta própria não conecta nada.

## O que significa cada estado da tela do Play

| O que a tela diz | O que está acontecendo | O que fazer |
|---|---|---|
| **Play** | Nada foi conectado ainda nesta sessão. | Escolha um espaço de carreira e aperte. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | A sequência normal. | Espere. Numa primeira abertura o botão fica apagado até terminar. |
| **Reconnect** | Você estava conectado e a conexão caiu. | Aperte. Se o jogo já foi embora, ele é aberto de novo. |
| **AMS2 has closed. Press Reconnect to launch it again.** | O processo do jogo não está mais lá. | Aperte **Reconnect**. |
| **AMS2 is running but not linked to the app.** | O jogo está vivo, mas ainda não respondeu. | Leia o parágrafo seguinte antes de apertar qualquer coisa. |
| **AMS2 didn't start in time.** | O jogo não apareceu dentro do tempo de espera. | Veja abaixo. Não é definitivo. |

O estado de **not linked** merece cuidado, porque ele aparece em aberturas perfeitamente normais. O app conclui que o jogo não está conectado uns dez segundos depois de o processo aparecer sem responder, e o Automobilista 2 demora muito mais que isso para chegar ao menu principal. Ver essa mensagem enquanto o jogo ainda está nas telas de carregamento não quer dizer nada. Deixe quieto: assim que o jogo responder, a tela troca para o app sozinha. Só trate isso como real se o AMS2 estiver parado no menu principal dele há um bom tempo.

Essa mensagem ainda termina com *Press Link to attach*. Não existe mais botão Link; o botão embaixo dela diz **Restart AMS2**, e apertá-lo é de propósito uma operação em duas etapas. O primeiro toque só se explica — **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — e vira **Yes, close and restart**. Nada fecha até você apertar esse segundo.

## "AMS2 didn't start in time"

O app dá ao jogo cerca de dois minutos para aparecer antes de dizer isso. Quer dizer que o jogo nunca apareceu, então não é sobre os arquivos do próprio mod: um programa de segurança segurando esses arquivos trava o app mais cedo, em **Launching AMS2…**, e o jogo nem chega a ser chamado. As causas comuns são todas do lado da Steam:

- A Steam está atualizando o jogo, ou compilando shaders. A primeira abertura depois de uma atualização do AMS2 é a lenta.
- O modo de abertura está em **Choose in Steam**, então a Steam abriu o seletor dela e está esperando você responder. O app não pode responder por você.
- A abertura foi cancelada ou dispensada na Steam enquanto o app continuava contando.
- O jogo está num disco lento e estava começando do zero.

A mensagem não é o fim da tentativa. O app continua escutando depois que ela aparece, então, se o AMS2 ainda estiver carregando, não faça nada: quando o jogo finalmente responder, o app abre sozinho.

Não aperte **Play** de novo para apressar. Com o AMS2 já rodando, o **Play** fecha o jogo e começa tudo de novo — e aqui ele faz isso sem perguntar, porque a confirmação só existe no estado de **not linked**. Você jogaria fora todo o carregamento que já pagou.

## Quando a conexão está bloqueada, e não apenas lenta

Duas coisas impedem uma abertura antes de o jogo sequer aparecer, e elas não se parecem em nada.

A primeira não tem mensagem. O app precisa pôr o `dinput8.dll` na pasta do seu jogo antes de abrir qualquer coisa e, se esse passo falhar, o botão fica em **Launching AMS2…** e a Steam nunca é chamada. Nada mais muda na tela, então um botão que está dizendo **Launching AMS2…** há um minuto sem nenhuma janela da Steam é o sintoma. Programa de segurança pondo esse arquivo em quarentena é a causa mais comum: reinicie o app e depois confira, na Segurança do Windows, em Proteção contra vírus e ameaças, no Histórico de proteção, se algo nosso foi para a quarentena; se foi, reinstale a partir da versão oficial e reporte o arquivo ao seu fornecedor de segurança como falso positivo. A outra causa é o AMS2 se recusar a fechar depois de você confirmar um reinício, já que o app não consegue sobrescrever um arquivo que o jogo está segurando — ele espera uns quinze segundos pelo jogo sair e para por ali. Feche o jogo pelo Windows e aperte **Play** de novo. De um jeito ou de outro, a falha fica escrita no registro de suporte.

A segunda é um painel. **AMS2 version not supported** é a trava de compatibilidade, e ela substitui por completo os espaços de carreira e o botão, parando a abertura antes de o jogo ser tocado: *Running on an unvalidated build can crash the game.* — rodar numa versão não validada pode travar o jogo. Ela diz a sua versão e as versões contra as quais esta build foi validada, e oferece **Check for a mod update** — em geral a resposta certa, já que uma atualização do AMS2 normalmente é seguida por uma do mod — ou **Continue anyway (at your own risk)**, que abre mesmo assim.

Se você correr esse risco e o jogo for mesmo uma versão que o mod não conhece, você entra no app com tudo legível e nada executável. O painel **Session** no **Hub** diz tudo: **Safe mode: this AMS2 build is not supported; game actions are disabled.** Ele nunca aparece na tela do Play, porque a essa altura você já está dentro do app.

## Depois de conectado

As abas, o seu saldo e o seu nome aparecem no alto. O painel **Session** no **Hub** mostra a etiqueta **Connected** e a linha **AMS2 is running and attached. Switch to the game window to drive.** — o AMS2 está rodando e acoplado; passe para a janela do jogo para pilotar.

Quando o AMS2 chega ao menu principal, o app se traz para a frente, no modo de janela em que você o deixou. Isso é o **Auto-switch focus**, em **App preferences**, dentro de **Settings**, no modo **Automatic**; mude para **Manual** e você mesmo cuida das janelas. Em VR, com o painel do headset ligado, o app de propósito não rouba o foco, porque tirar o foco do jogo ali pode travar o carregamento dele.

Uma coisa nessa barra de cima está com o nome errado. Embaixo do seu nome fica **REP** seguido de um número de quatro dígitos. Esse número é o seu **Rating**, não os seus pontos de reputação — é o mesmo valor que o painel **Rating** no **Hub** mostra, e dá para pôr os dois lado a lado para conferir. A etiqueta está no lugar errado e vai ser corrigida; até lá, leia aquele canto como o seu Rating. Os seus pontos de reputação são o número de dois ou três dígitos em **Market**, sob **REPUTATION**.

Duas faixas podem aparecer no alto depois de conectado, e as duas são sobre a conexão, não sobre a sua carreira. **Shared Memory disabled in AMS2** quer dizer que o mod não consegue ler os seus resultados de jeito nenhum, e ela já traz a solução exata. **The grids on track are out of date** quer dizer que houve troca de pilotos desde que o jogo abriu; o AMS2 só lê os grids ao iniciar, então a faixa oferece **Restart AMS2 now**, que fecha e reabre o jogo para você, e **Dismiss**, se você preferir correr com as formações antigas.

Fechar o app com o jogo aberto pergunta **Close AMS2 too?**, com **Close both**, **App only** e **Cancel**.

## Se algo parecer errado

- **"Diz que o AMS2 está rodando mas não conectado, e o jogo ainda está na tela de carregamento"** - isso é o app ainda não ter ouvido nada do jogo. Espere o AMS2 estar de fato no menu principal antes de acreditar, e não aperte **Restart AMS2** nesse meio-tempo.
- **"Ele me mandou apertar Link e não existe botão Link"** - o texto está desatualizado. O botão embaixo daquela linha é o **Restart AMS2**, e ele pede confirmação antes de fechar qualquer coisa.
- **"Abri o jogo pela Steam e o app nunca conectou"** - o app tem que ser quem abre o jogo. O `dinput8.dll` vai para a pasta do jogo quando você aperta **Play**, e o Windows só o lê enquanto o jogo está iniciando, nunca depois. Feche o AMS2 e aperte **Play**.
- **"Deu tempo esgotado, e eu estava com o antivírus desligado e tudo"** - **AMS2 didn't start in time.** não é sobre os arquivos do mod: quer dizer que a Steam não conseguiu pôr o jogo de pé em dois minutos. Steam ocupada, um seletor de abertura esperando resposta, ou uma abertura que foi cancelada. Deixe o app aberto e não aperte **Play** de novo: ele se conecta sozinho quando o jogo finalmente responder.
- **"Fica em Connecting… para sempre"** - ele não fica ali muito tempo. Em poucos segundos vira **AMS2 has closed. Press Reconnect to launch it again.** ou **AMS2 is running but not linked to the app.**, e cada um desses tem a linha dele na tabela acima. Se realmente ficar parado ali, o jogo está respondendo devagar, não deixando de responder — em VR ainda mais, onde o motor pode levar uns quinze segundos a mais para responder.
- **"Tinha duas cópias do jogo abertas e nenhuma conectou"** - só um jogo por vez pode ficar com a conexão, e o app fala com a cópia que a reivindicou primeiro. A outra roda sem conexão nenhuma. Feche todas as cópias do AMS2 e aperte **Play** uma vez.
- **"O Play não faz nada e o botão continua apagado"** - se ele ainda diz **Play**, não há carreira selecionada, e a linha embaixo diz **Pick a career, or create one, to start**. Se ele diz **Launching AMS2…** e a Steam nunca abre, o `dinput8.dll` não pôde ser posto no lugar — ou algo o pôs em quarentena, ou o AMS2 não quis fechar. Veja a seção acima.
- **"Funcionava ontem e hoje não conecta"** - se o AMS2 atualizou durante a noite, você recebe **AMS2 version not supported** em vez de uma conexão. Use **Check for a mod update**.
- **"O app não encontra o meu jogo"** - a pasta do jogo é escolhida uma vez, no assistente de primeira execução, em **Finding Automobilista 2** → **Game installation**. A detecção lê a lista de bibliotecas da própria Steam, então o jogo pode estar em qualquer disco, mas só se a Steam em si tiver sido instalada onde a Steam se instala. Fora isso você recebe **Not found** e escolhe a pasta com **Choose folder…**.
- **"Preciso mandar isso para alguém"** - **Settings** → **Support** → **View log** abre a pasta com os dois arquivos para anexar. Toda tentativa de abertura, todo caminho que o app encontrou ou não encontrou e toda queda de conexão ficam escritos ali.

## Veja também

- [Instalação](PT-Installing)
- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Jogando em VR](PT-Playing-In-VR)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)
- [Resolvendo problemas](PT-Troubleshooting)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Glossário](PT-Glossary)

---

[English](Linking-With-AMS2) · [Español](ES-Linking-With-AMS2) · **Português** · [Italiano](IT-Linking-With-AMS2) · [Deutsch](DE-Linking-With-AMS2) · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
