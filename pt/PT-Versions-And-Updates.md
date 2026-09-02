# Versões e atualizações

O que significa o número de versão no canto, como uma versão nova chega ao seu PC e no que ela encosta quando chega.

## Dois números de versão que não têm relação

O **Zero to Apex** tem o dele, e ele se parece com `0.6.5`. A tela **Play** imprime esse número no canto inferior esquerdo com um `v` na frente, e **Settings** (as configurações) → **Updates** imprime a mesma coisa como **Current version:**. Esse é o número de que um relato de bug precisa.

O **Automobilista 2** também tem o dele, e ele pertence ao jogo. Cada versão do mod é validada contra builds específicas do jogo, e o app nomeia essas builds quando precisa: aperte **Play** numa build que não está na lista e você recebe o aviso âmbar **AMS2 version not supported**, com a versão que ele leu do seu jogo e as que esta versão do mod suporta. Esse painel não está dizendo que a sua instalação do mod está quebrada — normalmente é o jogo que recebeu um patch e o mod ainda não acompanhou. A página [Requisitos e compatibilidade](PT-Requirements-And-Compatibility) cobre o que fazer nesse caso.

## Como uma versão nova chega até você

O app pergunta sozinho, uma vez, toda vez que você o abre, e há dois lugares onde você vê a resposta.

A tela **Play** imprime na linha do canto inferior esquerdo, logo depois da versão: **You are up to date**, ou **Version 0.6.5 available**, ou o motivo pelo qual a consulta falhou.

Se houver algo mais novo, um painel com o título **Update available** também aparece por cima do que você estava vendo, com o número da versão, um resumo do que mudou e os botões **Install now** e **Later**. O **Later** guarda o painel até a próxima vez que você abrir o app, ou seja, ele volta; não é um não definitivo. O painel nunca aparece por cima de uma corrida que você já largou, nem por cima da tela **AMS2 version not supported** — essa tem o próprio botão **Check for a mod update**, que vira **Install now** quando encontra uma.

Você também pode perguntar a qualquer momento, em **Settings** → **Updates** → **Check for updates**. De um jeito ou de outro, a resposta é uma linha só.

| Linha | O que está acontecendo |
|---|---|
| **Checking…** | Ele está perguntando. O botão fica desativado nesse meio-tempo. |
| **You are up to date** | Não há nada mais novo publicado. |
| **Version 0.6.5 available** | Há sim. O botão vira **Install now**. |
| **Downloading… 47%** | O **Install now** foi apertado. A porcentagem é o download. |
| **Restarting to apply the update…** | O download terminou e o app está se fechando para voltar na versão nova. |
| **Update error:** com um motivo | A consulta ou o download falhou. |

O **Install now** faz o serviço inteiro: baixa, instala e reinicia o app para você. As atualizações vêm sempre da página oficial de releases, e o app instala apenas uma versão que traga a assinatura do próprio mod.

Uma consulta que falha não custa nada e não instala nada — você continua na versão que tinha. Na inicialização ele também é discreto: sem conexão, simplesmente não aparece painel nenhum, e o motivo aparece na linha da tela **Play** e em **Settings** → **Updates**. Aperte **Check for updates** mais tarde, ou baixe a versão na mão.

Feche o Automobilista 2 antes de instalar. A atualização deixa o jogo em paz e não fecha ele para você, mas o app reinicia para concluir, e um jogo que já está aberto continua com a build com que iniciou. O app coloca isso nestas palavras quando você tenta se acoplar a um jogo já aberto: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.**

## Lendo o que mudou antes de instalar

Quando uma atualização está esperando, um bloco **What's new** fica embaixo da linha da versão — tanto no painel de inicialização quanto em **Settings** → **Updates**, com o mesmo texto nos dois.

É uma manchete por mudança, com a quantidade delas contada ao lado como **N changes**, agrupadas sob os títulos que as notas de versão usam: **Fixed**, **Added** e assim por diante. Esses títulos continuam em inglês mesmo com o app em espanhol, porque são copiados direto das notas. A lista rola sozinha quando fica longa.

O **Show the detail** abre o parágrafo por trás de cada manchete, e o **Headlines only** dobra tudo de volta. O guia de instalação que a página de release costuma acrescentar no fim não é uma mudança e não é contado como uma.

Quando as notas de uma versão não estão escritas nesse formato, nenhuma lista é desenhada e o painel é só o número da versão e os botões. Não há nada errado; não há o que resumir.

## O que uma atualização faz com a sua carreira

Nada. Suas carreiras moram em `%LOCALAPPDATA%\ZeroToApex\saves`, e instalar uma versão não encosta nessa pasta. Uma carreira escrita por uma versão mais antiga é atualizada enquanto carrega, mantendo a dificuldade por categoria, o modo de clima, o ajuste de bandeira amarela e os contratos, e ela continua no mesmo slot, com o mesmo dinheiro, a mesma classificação e o mesmo registro de corridas. Desinstalar é a única coisa capaz de remover uma carreira, e só se você marcar a caixa que diz isso. A página [Onde fica o seu save](PT-Where-Your-Save-Lives) tem a pasta em detalhe, e copiar `saves\profiles\` para outro lugar é o backup, se você quiser um mesmo assim.

O que uma atualização substitui são os dados do próprio mod: calendários, séries, a escada, a lista de pinturas recomendadas. Isso entra na primeira abertura do app depois de instalar — que é justamente o reinício que o atualizador já faz por você, então, quando você voltar a olhar para o app, já aconteceu. Reinicie o Automobilista 2 também antes da sua próxima corrida, porque o jogo lê os grids uma vez, na abertura.

## Depois que o jogo atualiza, e não o mod

Vale fazer duas coisas.

Carros e pistas novos chegam sem imagem até você rodar **Settings** → **Game assets** → **Regenerate**, que explica o que vai fazer: *regenere depois de uma atualização do AMS2 para incluir carros e pistas novos. As imagens existentes são mantidas; só as que faltam são criadas.*

E, se o mod ainda não suportar a build nova, o aviso âmbar **AMS2 version not supported** é o que você encontra no **Play**. O **Check for a mod update** é a primeira coisa a tentar; o **Continue anyway (at your own risk)** é a segunda, e ele quer dizer exatamente o que diz.

## Rótulos que esta versão erra

Algumas coisas na tela são sabidamente erradas e estão esperando uma versão futura. Elas estão escritas aqui para você não passar uma noite decidindo se o erro é seu.

O rótulo **REP** no canto superior direito, embaixo do seu nome, mostra um número de quatro dígitos. **Esse número é o seu Rating, não os seus pontos de reputação.** O rótulo está no lugar errado e vai ser corrigido. Até lá, leia aquele canto como o seu Rating: o seu nível esportivo, aquilo com que as vagas e a sua posição no mundo são medidas. Seus pontos de reputação são o número de dois ou três dígitos em **Market** (o mercado), embaixo do título **REPUTATION**. Depois de uma corrida, a tela **Results** mostra os dois lado a lado, um cartão **ELO** e um cartão **REP**, que é o jeito mais rápido de ver que são dois números separados. A página [Glossário](PT-Glossary) explica o que move cada um.

A página [Limitações conhecidas](PT-Known-Limitations) traz o resto do que esta versão ainda não faz.

## Se algo parecer errado

- **"O painel de atualização voltou depois que eu apertei Later"** - o **Later** esconde só naquela sessão. Ele volta na próxima vez que você abrir o app, e continua voltando até você instalar.
- **"Apertei Install now e o app sumiu"** - isso é o **Restarting to apply the update…** fazendo o trabalho dele. Dê um instante e ele volta na versão nova.
- **"Update error e nada foi instalado"** - nada foi mudado e você continua na versão que tinha. Tente de novo; se continuar falhando, instale a versão pela página oficial na mão.
- **"O app nunca mencionou uma atualização e existe uma nova"** - a consulta de inicialização é silenciosa quando falha, e estar sem conexão se parece exatamente com isso. Abra **Settings** → **Updates** e aperte **Check for updates** para ver o motivo.
- **"Settings diz que estou atualizado mas eu vejo uma versão mais nova"** - o app só oferece o que a página oficial de releases lista como a mais recente. Confira de novo mais tarde e instale aquela versão na mão se continuar assim.
- **"O painel de atualização não mostra lista de mudanças"** - as notas daquela versão não estão no formato que o resumo lê. O número da versão e os botões são o painel inteiro, e a instalação funciona normalmente.
- **"Atualizei e um calendário, uma série ou a escada continua igual à antiga"** - os dados novos entram na primeira abertura do app depois de instalar. Feche o app por completo, abra de novo e depois reinicie o AMS2 para o jogo reler os grids.
- **"Atualizei e a minha carreira sumiu"** - nenhuma atualização encosta em `saves`. Confira qual slot mostra **Active** na tela **Play**; pode estar selecionado outro.
- **"O painel âmbar diz que a minha versão do AMS2 não tem suporte"** - o jogo recebeu um patch na frente do mod. **Check for a mod update** primeiro e, só depois, **Continue anyway (at your own risk)**.
- **"Carros novos da última atualização do AMS2 estão sem foto"** - **Settings** → **Game assets** → **Regenerate**. Ele mantém as imagens que você tem e cria só as que faltam.
- **"O canto diz REP mas aquele número parece o meu ELO"** - é o seu Rating. O rótulo está errado e vai ser corrigido. Os pontos de reputação estão em **Market**, embaixo de **REPUTATION**.
- **"Em que versão eu estou?"** - canto inferior esquerdo da tela **Play**, ou **Settings** → **Updates**. Os dois imprimem o mesmo número, e é esse que se cita.

## Veja também

- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Settings](PT-Settings)
- [Limitações conhecidas](PT-Known-Limitations)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Glossário](PT-Glossary)

---

[English](Versions-And-Updates) · [Español](ES-Versions-And-Updates) · **Português** · [Italiano](IT-Versions-And-Updates) · [Deutsch](DE-Versions-And-Updates) · [Français](FR-Versions-And-Updates) · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
