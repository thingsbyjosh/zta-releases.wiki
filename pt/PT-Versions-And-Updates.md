# Versões e atualizações

O que significa o número de versão no canto, como uma versão nova chega ao seu PC e no que ela encosta quando chega.

## Dois números de versão que não têm relação

O **Zero to Apex** tem a própria, que se lê como `0.8.3`. A tela **Jogar** a imprime no canto inferior esquerdo com um `v` na frente, e **Ajustes** → **Atualizações** imprime o mesmo como **Current version:**. É o número que um relato de bug precisa.

O **Automobilista 2** também tem o dele, e ele pertence ao jogo. Cada versão do mod é validada contra builds específicas do jogo, e o app nomeia essas builds quando precisa: aperte **Jogar** numa build que não está na lista e você recebe o aviso âmbar **Versão do AMS2 não suportada**, com a versão que ele leu do seu jogo e as que esta versão do mod suporta. Esse painel não está dizendo que a sua instalação do mod está quebrada — normalmente é o jogo que recebeu um patch e o mod ainda não acompanhou. A página [Requisitos e compatibilidade](PT-Requirements-And-Compatibility) cobre o que fazer nesse caso.

## Passar para a 0.8.3

**Esta versão funciona só com o AMS2 V1.7.0.** Em versões mais antigas do jogo o app para com **Versão do AMS2 não suportada**. Se você fica no branch `previousbuild` da Steam, mantenha o Zero to Apex 0.8.2.

1. **Faça backup dos saves antes de instalar**: `%LocalAppData%\ZeroToApex\saves`.
2. Atualize o Automobilista 2 para a 1.7.0 e instale o Zero to Apex 0.8.3. As suas carreiras 0.8.2 se atualizam sozinhas quando você as abre. **Não as abra de novo com a 0.8.2**: ela não conhece as classes novas do AMS2 1.7.0.
3. Vá em **Ajustes** → **Assets do jogo** → **Regenerar**. Sem isso as fotos dos carros e pistas novos não aparecem. Um aviso no Início e em **Ajustes** te lembra.
4. Se você apoia no Patreon, saia no app e conecte de novo para atualizar o nível.

## Como uma versão nova chega até você

O app pergunta sozinho, uma vez, toda vez que você o abre, e há dois lugares onde você vê a resposta.

A tela **Jogar** a imprime na linha inferior esquerda, logo depois da versão: **Você está atualizado**, ou **Version 0.8.3 available**, ou o motivo de a verificação ter falhado.

Se houver algo mais novo, um painel com o título **Atualização disponível** também aparece por cima do que você estava vendo, com o número da versão, um resumo do que mudou e os botões **Instalar agora** e **Mais tarde**. O **Mais tarde** guarda o painel até a próxima vez que você abrir o app, ou seja, ele volta; não é um não definitivo. O painel nunca aparece por cima de uma corrida que você já largou, nem por cima da tela **Versão do AMS2 não suportada** — essa tem o próprio botão **Verificar atualização do mod**, que vira **Instalar agora** quando encontra uma.

Você também pode perguntar a qualquer momento, em **Ajustes** → **Atualizações** → **Buscar atualizações**. De um jeito ou de outro, a resposta é uma linha só.

| Linha | O que está acontecendo |
|---|---|
| **Verificando…** | Está perguntando. O botão fica desativado enquanto isso. |
| **Você está atualizado** | Nada mais novo foi publicado. |
| **Version 0.8.3 available** | Há. O botão vira **Instalar agora**. |
| **Downloading… 47%** | **Instalar agora** foi apertado. A porcentagem é o download. |
| **Reiniciando para aplicar a atualização…** | O download terminou e o app está se fechando para voltar na versão nova. |
| **Update error:** com um motivo | A verificação ou o download falhou. |

O **Instalar agora** faz o serviço inteiro: baixa, instala e reinicia o app para você. As atualizações vêm sempre da página oficial de releases, e o app instala apenas uma versão que traga a assinatura do próprio mod.

Uma consulta que falha não custa nada e não instala nada — você continua na versão que tinha. Na inicialização ele também é discreto: sem conexão, simplesmente não aparece painel nenhum, e o motivo aparece na linha da tela **Jogar** e em **Ajustes** → **Atualizações**. Aperte **Buscar atualizações** mais tarde, ou baixe a versão na mão.

Feche o Automobilista 2 antes de instalar. A atualização deixa o jogo em paz e não fecha ele para você, mas o app reinicia para concluir, e um jogo que já está aberto continua com a build com que iniciou. O app coloca isso nestas palavras quando você tenta se acoplar a um jogo já aberto: **O AMS2 já está aberto. O Windows só lê o arquivo do overlay quando o jogo inicia, então é preciso reiniciá-lo. Qualquer corrida em andamento será perdida.**

## Lendo o que mudou antes de instalar

Quando uma atualização está esperando, um bloco **Novidades** fica embaixo da linha da versão — tanto no painel de inicialização quanto em **Ajustes** → **Atualizações**, com o mesmo texto nos dois.

É uma manchete por mudança, com a quantidade delas contada ao lado como **N changes**, agrupadas sob os títulos que as notas de versão usam: **Fixed**, **Added** e assim por diante. Esses títulos continuam em inglês mesmo com o app em espanhol, porque são copiados direto das notas. A lista rola sozinha quando fica longa.

O **Ver os detalhes** abre o parágrafo por trás de cada manchete, e o **Só os títulos** dobra tudo de volta. O guia de instalação que a página de release costuma acrescentar no fim não é uma mudança e não é contado como uma.

Quando as notas de uma versão não estão escritas nesse formato, nenhuma lista é desenhada e o painel é só o número da versão e os botões. Não há nada errado; não há o que resumir.

## O que uma atualização faz com a sua carreira

As suas carreiras moram em `%LOCALAPPDATA%\ZeroToApex\saves`, e instalar uma versão não toca nessa pasta. Uma carreira escrita por uma build antiga é atualizada ao carregar, no mesmo slot. Algumas atualizações mudam o save para sempre: uma carreira aberta na 0.8.3 não deve ser aberta de novo com a 0.8.2, então copie `saves` para outro lugar antes de atualizar. Na 0.8.3 as séries F1 1989, 1990 e 1991 seguem as classes novas do jogo, e os seus carros, carro escolhido, estatísticas e dificuldade ficam com a mesma série e pintura. [Onde fica o seu save](PT-Where-Your-Save-Lives) tem a pasta em detalhe.

O que uma atualização também substitui são os dados do próprio mod: calendários, séries, a escada, a lista de pinturas recomendadas. Isso entra na primeira abertura do app depois de instalar.

## Depois que o jogo atualiza, e não o mod

Vale fazer duas coisas.

Carros e pistas novos chegam sem imagem até você rodar **Ajustes** → **Assets do jogo** → **Regenerar**, que explica o que vai fazer: *regenere depois de uma atualização do AMS2 para incluir carros e pistas novos. As imagens existentes são mantidas; só as que faltam são criadas.*

E, se o mod ainda não suportar a build nova, o aviso âmbar **Versão do AMS2 não suportada** é o que você encontra no **Jogar**. O **Verificar atualização do mod** é a primeira coisa a tentar; o **Continuar mesmo assim (por sua conta e risco)** é a segunda, e ele quer dizer exatamente o que diz.

## Se algo parecer errado

- **"O painel de atualização voltou depois de eu apertar Mais tarde"** - **Mais tarde** o esconde só naquela sessão. Ele volta na próxima vez que você abre o app e continua voltando até instalar.
- **"Apertei Instalar agora e o app sumiu"** - é o **Reiniciando para aplicar a atualização…** fazendo o trabalho dele. Dê um momento e ele volta na versão nova.
- **"Erro de atualização e nada instalado"** - nada mudou e você continua na versão que tinha. Tente de novo; se continuar falhando, instale a versão pela página oficial à mão.
- **"O app nunca falou de atualização e há uma nova"** - a verificação na inicialização é silenciosa quando falha, o que offline parece exatamente isso. Abra **Ajustes** → **Atualizações** e aperte **Buscar atualizações** para ver o motivo.
- **"Os Ajustes dizem que estou atualizado mas vejo uma versão mais nova"** - o app só oferece o que a página oficial lista como a mais recente. Verifique de novo depois, e instale essa versão à mão se continuar assim.
- **"O painel de atualização não mostra lista de mudanças"** - as notas daquela versão não estão no formato que o resumo lê. O número da versão e os botões são o painel todo, e instalar funciona normalmente.
- **"Atualizei e um calendário, uma série ou a escada ainda parece o antigo"** - os dados novos entram na primeira abertura do app depois de instalar. Feche o app por completo, abra de novo e reinicie o AMS2 para o jogo reler os grids.
- **"Atualizei e a minha carreira sumiu"** - nenhuma atualização toca em `saves`. Veja qual slot mostra **Ativo** na tela **Jogar**; outro pode estar escolhido.
- **"O painel âmbar diz que minha versão do AMS2 não é suportada"** - o jogo se atualizou antes do mod. **Verificar atualização do mod** primeiro, e só então **Continuar mesmo assim (por sua conta e risco)**.
- **"Os carros novos da última atualização do AMS2 não têm foto"** - **Ajustes** → **Assets do jogo** → **Regenerar**. Mantém as imagens que você tem e gera só as que faltam.
- **"Em que versão estou?"** - canto inferior esquerdo da tela **Jogar**, ou **Ajustes** → **Atualizações**. Os dois imprimem o mesmo número, e é o que você cita.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
