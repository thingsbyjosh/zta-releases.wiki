# Conectar com o AMS2

O Zero to Apex roda dentro do Automobilista 2. Enquanto os dois não estiverem conectados, você tem a tela **Jogar** e nada mais: sem abas, sem carreira. O app faz essa conexão sozinho, toda vez, a partir do botão **Jogar**.

## O app tem que ser quem abre o jogo

Aperte **Jogar** e o botão vai narrando cada etapa: **Iniciando o AMS2…**, **Esperando o AMS2…**, **Vinculando com o AMS2…**, **Conectando…**. Por trás dessas palavras, o app põe o arquivo de overlay dele na sua pasta do Automobilista 2, abre o jogo pela Steam, espera o jogo aparecer e depois fica conversando com ele enquanto você joga.

A ordem é o ponto todo, e o próprio app diz isso quando precisa reiniciar o jogo para você: **O AMS2 já está aberto. O Windows só lê o arquivo do overlay quando o jogo inicia, então é preciso reiniciá-lo. Qualquer corrida em andamento será perdida.** — o AMS2 já está aberto; o Windows só lê o arquivo do overlay quando o jogo começa, então ele precisa ser reiniciado, e qualquer corrida em andamento se perde. Um jogo que já está rodando não pode ser acessado depois. Não existe uma segunda porta.

Embaixo do botão, o **Modo de lançamento** decide como o jogo é aberto: **Tela plana** (tela comum) ou **VR**. Escolher **VR** abre a lista de runtimes logo abaixo — **SteamVR**, **Oculus VR**, **Escolher no Steam** — junto com os ajustes do painel do headset.

## Abrir o AMS2 por conta própria não conecta, e não existe ajuste para isso

Esse arquivo é o `dinput8.dll`, e ele vai ao lado do executável do jogo. O app o copia para lá quando você aperta **Jogar** e o retira quando você fecha o app; se o app foi encerrado à força em vez de fechado, a cópia que sobrou é limpa na próxima vez que ele abrir. Sem esse arquivo, abrir o Automobilista 2 pela Steam, por um atalho na área de trabalho ou pela pasta do jogo entrega o AMS2 puro: sem carreira, sem os seus grids, sem resultado registrado. Nenhum ajuste muda isso. Vá sempre pelo **Jogar**.

Dois efeitos colaterais dessa arrumação valem ser conhecidos. Se você já tinha um `dinput8.dll` seu, de outro mod, o seu é movido para o lado antes de o nosso entrar e volta ao lugar quando o nosso sai, de modo que um nunca sobrescreve o outro. E o Windows não deixa o app apagar um arquivo que o jogo ainda tem aberto, então fechar o app com o AMS2 ainda rodando faz o app esperar o jogo sair primeiro. Essa espera termina em cerca de meio minuto. Se o jogo durar mais que isso, o arquivo fica onde está até a próxima vez que você abrir o app — e, nessa brecha, abrir o AMS2 por conta própria de fato carrega o mod, sem nenhum app para conversar com ele.

Há um caso em que o app se conecta de propósito a um jogo que não foi ele quem abriu. Feche o app e deixe o AMS2 rodando: o mod continua carregado dentro do jogo, e abrir o app de novo o reconecta direto. É só isso que a linha embaixo do botão quer dizer com **Abra o AMS2 ou aperte Jogar para conectar.** Partindo do zero, com a pasta do jogo limpa, abrir o AMS2 por conta própria não conecta nada.

## O que significa cada estado da tela do Play

| O que a tela diz | O que está acontecendo | O que fazer |
|---|---|---|
| **Jogar** | Nada foi conectado ainda nesta sessão. | Escolha um espaço de carreira e aperte. |
| **Iniciando o AMS2…** → **Esperando o AMS2…** → **Vinculando com o AMS2…** → **Conectando…** | A sequência normal. | Espere. Numa primeira abertura o botão fica apagado até terminar. |
| **Reconectar** | Você estava conectado e a conexão caiu. | Aperte. Se o jogo já foi embora, ele é aberto de novo. |
| **O AMS2 fechou. Aperte Reconectar para abri-lo de novo.** | O processo do jogo não está mais lá. | Aperte **Reconectar**. |
| **AMS2 is running but not linked to the app.** | O jogo está vivo, mas ainda não respondeu. | Leia o parágrafo seguinte antes de apertar qualquer coisa. |
| **O AMS2 não iniciou a tempo.** | O jogo não apareceu dentro do tempo de espera. | Veja abaixo. Não é definitivo. |

O estado de **not linked** merece cuidado, porque ele aparece em aberturas perfeitamente normais. O app conclui que o jogo não está conectado uns dez segundos depois de o processo aparecer sem responder, e o Automobilista 2 demora muito mais que isso para chegar ao menu principal. Ver essa mensagem enquanto o jogo ainda está nas telas de carregamento não quer dizer nada. Deixe quieto: assim que o jogo responder, a tela troca para o app sozinha. Só trate isso como real se o AMS2 estiver parado no menu principal dele há um bom tempo.

O botão sob essa mensagem diz **Reiniciar o AMS2**, e apertá-lo é de propósito um processo em dois passos. O primeiro toque só se explica — **O AMS2 já está aberto. O Windows só lê o arquivo do overlay quando o jogo inicia, então é preciso reiniciá-lo. Qualquer corrida em andamento será perdida.** — e vira **Sim, fechar e reiniciar**. Nada fecha até você apertar esse segundo.

## "AMS2 didn't start in time"

O app dá ao jogo cerca de dois minutos para aparecer antes de dizer isso. Quer dizer que o jogo nunca apareceu, então não é sobre os arquivos do próprio mod: um programa de segurança segurando esses arquivos trava o app mais cedo, em **Iniciando o AMS2…**, e o jogo nem chega a ser chamado. As causas comuns são todas do lado da Steam:

- A Steam está atualizando o jogo, ou compilando shaders. A primeira abertura depois de uma atualização do AMS2 é a lenta.
- O modo de abertura está em **Escolher no Steam**, então a Steam abriu o seletor dela e está esperando você responder. O app não pode responder por você.
- A abertura foi cancelada ou dispensada na Steam enquanto o app continuava contando.
- O jogo está num disco lento e estava começando do zero.

A mensagem não é o fim da tentativa. O app continua escutando depois que ela aparece, então, se o AMS2 ainda estiver carregando, não faça nada: quando o jogo finalmente responder, o app abre sozinho.

Não aperte **Jogar** de novo para apressar. Com o AMS2 já rodando, o **Jogar** fecha o jogo e começa tudo de novo — e aqui ele faz isso sem perguntar, porque a confirmação só existe no estado de **not linked**. Você jogaria fora todo o carregamento que já pagou.

## Quando a conexão está bloqueada, e não apenas lenta

Duas coisas impedem uma abertura antes de o jogo sequer aparecer, e elas não se parecem em nada.

A primeira não tem mensagem. O app precisa pôr o `dinput8.dll` na pasta do seu jogo antes de abrir qualquer coisa e, se esse passo falhar, o botão fica em **Iniciando o AMS2…** e a Steam nunca é chamada. Nada mais muda na tela, então um botão que está dizendo **Iniciando o AMS2…** há um minuto sem nenhuma janela da Steam é o sintoma. Programa de segurança pondo esse arquivo em quarentena é a causa mais comum: reinicie o app e depois confira, na Segurança do Windows, em Proteção contra vírus e ameaças, no Histórico de proteção, se algo nosso foi para a quarentena; se foi, reinstale a partir da versão oficial e reporte o arquivo ao seu fornecedor de segurança como falso positivo. A outra causa é o AMS2 se recusar a fechar depois de você confirmar um reinício, já que o app não consegue sobrescrever um arquivo que o jogo está segurando — ele espera uns quinze segundos pelo jogo sair e para por ali. Feche o jogo pelo Windows e aperte **Jogar** de novo. De um jeito ou de outro, a falha fica escrita no registro de suporte.

A segunda é um painel. **Versão do AMS2 não suportada** é a trava de compatibilidade, e ela substitui por completo os espaços de carreira e o botão, parando a abertura antes de o jogo ser tocado: *Running on an unvalidated build can crash the game.* — rodar numa versão não validada pode travar o jogo. Ela diz a sua versão e as versões contra as quais esta build foi validada, e oferece **Verificar atualização do mod** — em geral a resposta certa, já que uma atualização do AMS2 normalmente é seguida por uma do mod — ou **Continuar mesmo assim (por sua conta e risco)**, que abre mesmo assim.

Se você correr esse risco e o jogo for mesmo uma versão que o mod não conhece, você entra no app com tudo legível e nada executável. O painel **Sessão** no **Início** diz tudo: **Modo seguro: esta versão do AMS2 não é compatível; as ações no jogo estão desativadas.** Ele nunca aparece na tela do Play, porque a essa altura você já está dentro do app.

## Depois de conectado

As abas, o seu saldo e o seu nome aparecem no alto. O painel **Sessão** no **Início** mostra a etiqueta **Conectado** e a linha **O AMS2 está aberto e conectado. Mude para a janela do jogo para pilotar.** — o AMS2 está rodando e acoplado; passe para a janela do jogo para pilotar.

Quando o AMS2 chega ao menu principal, o app se traz para a frente, no modo de janela em que você o deixou. Isso é o **Troca automática de foco**, em **Preferências do app**, dentro de **Ajustes**, no modo **Automático**; mude para **Manual** e você mesmo cuida das janelas. Em VR, com o painel do headset ligado, o app de propósito não rouba o foco, porque tirar o foco do jogo ali pode travar o carregamento dele.

Embaixo do seu nome nessa barra superior fica **RATING** com um número de quatro dígitos, o mesmo que o painel **Rating** no **Início** mostra. Os pontos de reputação são outro número, mostrado como **REP** em **Resultados**.

Duas faixas podem aparecer no topo depois de conectado, e as duas são sobre a conexão, não sobre a sua carreira. **Shared Memory desativada no AMS2** quer dizer que o mod não consegue ler os seus resultados, e traz a correção exata. O app também avisa quando outro programa criou esse canal mas nada o preenche. Quando pilotos trocam de vaga, o app recarrega os grids no jogo em execução, inclusive depois de você sair de uma corrida antes do fim. **Os grids na pista estão desatualizados** só aparece se isso falhar; ele oferece **Reiniciar o AMS2 agora**, que fecha e reabre o jogo, e **Ignorar** se você prefere correr com as escalações antigas.

Fechar o app com o jogo aberto pergunta **Fechar o AMS2 também?**, com **Fechar os dois**, **Só o app** e **Cancelar**.

## Se algo parecer errado

- **"Diz que o AMS2 está rodando mas não conectado, e o jogo ainda está na tela de carregamento"** - é o app que ainda não ouviu o jogo. Espere o AMS2 estar de fato no menu principal antes de acreditar, e não aperte **Reiniciar o AMS2** enquanto isso.
- **"Abri o jogo pela Steam e o app nunca se conectou"** - o app precisa iniciar o jogo. O `dinput8.dll` vai para a pasta do jogo quando você aperta **Jogar**, e o Windows só o lê enquanto o jogo está iniciando, nunca depois. Feche o AMS2 e aperte **Jogar**.
- **"Deu timeout, e eu estava com o antivírus desligado e tudo"** - **O AMS2 não iniciou a tempo.** não é sobre os arquivos do mod: quer dizer que a Steam não conseguiu pôr o jogo para rodar em dois minutos. Steam ocupada, um seletor de abertura esperando resposta, ou uma abertura cancelada. Deixe o app aberto e não aperte **Jogar** de novo: ele se conecta sozinho quando o jogo finalmente responde.
- **"Fica em Connecting… para sempre"** - não fica tanto tempo. Em poucos segundos vira **O AMS2 fechou. Aperte Reconectar para abri-lo de novo.** ou **AMS2 is running but not linked to the app.**, e cada uma tem sua linha na tabela acima. Se ficar ali, o jogo está respondendo devagar, não deixando de responder — em VR principalmente, onde o motor pode demorar uns quinze segundos a mais.
- **"Duas cópias do jogo estavam abertas e nenhuma se conectou"** - só um jogo por vez pode ter a conexão, e o app fala com a cópia que a pegou primeiro. A outra roda sem conexão. Feche todas as cópias do AMS2 e aperte **Jogar** uma vez.
- **"Jogar não faz nada e o botão continua cinza"** - se ainda diz **Jogar**, nenhuma carreira está selecionada, e a linha abaixo diz **Escolha uma carreira, ou crie uma, para começar**. Se diz **Iniciando o AMS2…** e a Steam nunca abre, o `dinput8.dll` não pôde ser posto no lugar — algo o pôs em quarentena ou o AMS2 não quis fechar. Veja a seção acima.
- **"Funcionava ontem e hoje não conecta"** - se o AMS2 atualizou durante a noite, você recebe **Versão do AMS2 não suportada** em vez de uma conexão. Use **Verificar atualização do mod**.
- **"O app não acha o meu jogo"** - a pasta do jogo é escolhida uma vez, no assistente de primeira execução, em **Procurando Automobilista 2** → **Instalação do jogo**. A detecção lê a lista de bibliotecas da própria Steam, então o jogo pode estar em qualquer drive, mas só se a Steam foi instalada onde ela mesma se instala. Senão você recebe **Não encontrado** e escolhe a pasta com **Escolher pasta…**.
- **"Preciso mandar isso para alguém"** - **Ver registro**, na tela **Jogar** ou em **Ajustes** → **Suporte**, abre a pasta com os dois arquivos a anexar. Toda tentativa de abertura, todo caminho que o app achou ou não achou e toda conexão perdida ficam escritos ali.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
