# Instalação

O Zero to Apex se instala como qualquer outro programa de Windows e, na primeira vez que você o abre, um assistente de cinco passos encontra o seu jogo, confere um ajuste do jogo e prepara as imagens.

## Antes de baixar

Abra o Automobilista 2 uma vez e deixe chegar aos menus. O passo 2 do assistente procura a pasta de usuário do jogo pelo arquivo de configuração de vídeo que o jogo escreve na primeira execução, então, numa máquina em que o jogo nunca foi aberto, não há nada ali para encontrar.

Confira também o seu espaço livre. O passo 4 gera as fotos dos carros e os mapas das pistas a partir da sua própria cópia do jogo: ele precisa de cerca de 10 GB de espaço temporário enquanto trabalha e guarda cerca de 450 MB ao terminar. O espaço temporário tem que estar livre no disco que o Windows usa para arquivos temporários, que normalmente é o disco do Windows, mesmo que o jogo esteja em outro.

## Onde pegar o instalador

Pegue o instalador na página oficial de versões no GitHub e em nenhum outro lugar. Toda versão publica um `SHA256SUMS.txt` ao lado do instalador, para você conferir o arquivo antes de executá-lo. No PowerShell, `Get-FileHash <o instalador> -Algorithm SHA256` mostra o hash do que você baixou; se bater com o publicado, você baixou os bytes publicados. É isso que um hash prova. Ele não prova, sozinho, que um arquivo seja seguro.

Execute o instalador e depois abra o **Zero to Apex** pelo menu Iniciar.

## Avisos do Windows e antivírus

O download é assinado. Uma autoridade certificadora verificou a identidade por trás dele, então a janela de instalação mostra um nome de publicador em vez de dizer que é desconhecido. O que ela mostra é o nome legal do desenvolvedor, não a marca — esse tipo de certificado é emitido para uma pessoa, então "Zero to Apex" não é o nome que você vai ler ali.

Mesmo assim, você ainda pode encontrar a tela azul **Windows protected your PC** nos primeiros downloads de uma versão nova. Essa tela conta quantas pessoas já executaram exatamente aquele arquivo, não o que há dentro dele, e nenhum certificado de nenhum tipo pula essa etapa. Clique em **More info** e depois em **Run anyway**.

Alguns antivírus vão além e agem sobre os arquivos. Duas coisas no app puxam esse tipo de reação. Os arquivos dele são novos em folha a cada versão e quase ninguém os executou ainda, o que já basta para um motor que pontua por reputação. E, para entrar no jogo, ele põe um arquivo chamado `dinput8.dll` na sua pasta do Automobilista 2, ou seja, uma pasta de mod escrevendo numa pasta de jogo. Nenhuma dessas duas coisas é um veredito sobre o conteúdo. Os vereditos também mudam sozinhos, sem ninguém mexer no código, então uma versão que passou limpa pode ser marcada um mês depois por um motor e por nenhum outro. Se o seu reclamar, mande para nós o texto exato e o nome do motor que disse aquilo.

Se alguma coisa for bloqueada ou sumir, siga nesta ordem:

1. Abra o **Histórico de proteção** na Segurança do Windows e leia o que foi retirado e com que nome.
2. Confira o SHA-256 do instalador contra a lista publicada com aquela versão.
3. Se não bater, apague o arquivo e baixe de novo na página oficial de versões.
4. Se bater e você achar que o bloqueio está errado, reporte ao fornecedor do seu antivírus como falso positivo. É isso que resolve para todo mundo, não só para você.

Restaure o que já estiver em quarentena antes de abrir o app. Um arquivo que foi para a quarentena e voltou pela metade é a causa mais comum do erro de ferramenta de extração danificada no passo 4.

Se, depois de tudo isso, você decidir abrir uma exceção, três pastas cobrem os arquivos que o app escreve: a pasta em que você o instalou, `%LOCALAPPDATA%\ZeroToApex`, onde ficam a sua carreira, os seus ajustes e os seus registros, e a pasta do seu Automobilista 2, onde aquele carregador fica enquanto você joga, junto com os arquivos de grid de IA que o mod escreve e as skins que você instalar pelo app. Exclua essas pastas, não um disco inteiro, e nunca no lugar de conferir o hash primeiro.

## Os cinco passos

O cabeçalho conta os passos, de **Step 1 of 5** a **Step 5 of 5**, com bolinhas ao lado. O **Continue** no canto inferior direito fica apagado enquanto o passo em que você está não estiver resolvido, e o **Back** volta ao anterior.

**1. Language.** English ou Español. O app inteiro muda no instante em que você escolhe, assistente incluído. Depois você troca pelo botão **EN** / **ES** na barra de cima, não por **Settings**.

**2. Finding Automobilista 2.** Duas linhas, **Game installation** e **Game user folder**. Cada uma mostra o caminho que encontrou à esquerda e uma etiqueta de estado à direita; um **Found** verde nas duas quer dizer que você terminou aqui. A detecção só procura a Steam em si nos dois lugares padrão dentro de Arquivos de Programas do disco C:; o jogo pode estar em qualquer disco, porque a partir dali o app segue a sua lista de bibliotecas Steam. Um cliente Steam instalado num lugar incomum é o que faz a busca voltar vazia. Quando uma linha diz **Not found**, aperte **Choose folder…** e aponte a pasta você mesmo. O assistente confere o que você escolheu e avisa se for a pasta errada: **Couldn't find AMS2AVX.exe there.** para a instalação, e **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** para a pasta de usuário, que é a mensagem de quando o jogo nunca foi aberto. O **Continue** fica desligado até as duas linhas ficarem verdes.

**3. Display requirement.** Aqui o app se explica: **The app covers the game window in management mode, so AMS2 must run in borderless.** — o app cobre a janela do jogo no modo de administração, então o AMS2 precisa rodar em janela sem bordas. Se já estiver certo, você recebe **Borderless is enabled.** e pode seguir. Se não, recebe **AMS2 is not in borderless mode.** e dois botões. O **Fix it for me** muda o ajuste para você, guardando antes uma cópia da sua configuração de vídeo original. O **Re-check** lê o ajuste de novo, e é o que você aperta depois de mudar dentro do jogo por conta própria. O jogo tem que estar fechado para o app mexer nesse arquivo e, enquanto ele estiver aberto, você recebe **Close AMS2 first so I can edit the display config.** e o botão de correção fica desativado. O **Continue** não acende enquanto o app não ler janela sem bordas, e não há como passar deste passo sem isso.

**4. Prepare game assets.** Aperte **Generate now** e ele roda, mostrando uma barra de progresso e uma linha com o que está sendo extraído e convertido, com um **Cancel** embaixo. Leva mais ou menos de três a seis minutos. As imagens saem da sua própria instalação; nada do jogo é redistribuído. Dá para pular o passo inteiro apertando **Continue**, e nesse caso o app roda com imagens provisórias e você gera as de verdade depois, em **Settings**, na parte de **Game assets**, com **Regenerate**. O que não dá é avançar enquanto ele está rodando.

**5. Your career.** Três cartões, e o cartão é o botão: não há **Continue** neste passo. Só o **Import existing save** faz algum trabalho aqui. Ele abre um seletor de pastas para você trazer uma carreira de uma versão antiga: escolha a pasta que contém o `career.sav`, não a pasta acima dela, e o app copia esse arquivo para a pasta dele dentro de `%LOCALAPPDATA%\ZeroToApex`. Se a pasta que você escolheu não tiver save nenhum, o assistente avisa na hora — embora o que ele mostre hoje seja um código curto, não uma frase. Se o save for de uma versão que o motor já não consegue ler, você descobre depois, na hora de carregá-lo. **New career** e **Just explore** simplesmente fecham o assistente e deixam você na mesma tela, que é onde a carreira em si é criada.

Tudo o que você escolheu é gravado em `%LOCALAPPDATA%\ZeroToApex`. O assistente não roda de novo, a não ser que essa configuração suma, volte ilegível ou deixe de ter um caminho para o seu jogo.

## Quando o passo 4 falha

As falhas aparecem em vermelho embaixo do passo, e o app troca o despejo técnico bruto por algo com que você possa fazer alguma coisa. Há três que ele reconhece pelo nome.

| O que ele diz | O que fazer |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Instale o .NET Runtime, tomando o cuidado de pegar a versão x64. A mensagem traz o link da página de download. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Libere espaço no disco que o Windows usa para arquivos temporários, que não é necessariamente o disco em que você instalou. |
| Uma mensagem dizendo que a ferramenta de extração que vem com o app está danificada e não consegue iniciar | Uma instalação interrompida, ou um antivírus que pôs parte dela em quarentena. A mensagem termina com o que fazer: **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Qualquer outra coisa aparece como **Generation failed:** seguido do motivo por trás. Copie essa linha vermelha antes de sair do passo: o assistente a mostra, mas não a guarda em lugar nenhum. A mesma operação, iniciada depois em **Settings**, aparece como **Failed:**, e essa fica registrada no **Activity log** — **Settings**, **Support**, **View log** abre a pasta com os arquivos para anexar a um relato de bug.

O **Retry** roda o passo inteiro de novo. É seguro rodar mais de uma vez: as imagens que já existem são mantidas e só as que faltam são criadas. Os arquivos temporários são limpos a cada saída, inclusive quando você cancela.

## O que você vê em seguida

Terminar o assistente não joga você dentro de uma carreira. Ele deixa você na tela de abertura, que diz **Not connected to the game** e não mostra aba nenhuma, porque nada da carreira funciona enquanto o app e o Automobilista 2 não estiverem conectados.

As suas carreiras ficam ali, sob **Driver profile**, em três espaços. Um espaço vazio diz **+ NEW CAREER**; aperte e ele vira **Career pace** (o ritmo de carreira), e escolher **Easy**, **Normal** ou **Hard** cria a carreira. Essa escolha é definitiva para aquele save: ela ajusta o dinheiro, o REP e o XP que você ganha, e não mexe na IA da pista. Enquanto nenhum espaço estiver selecionado, o **Play** fica apagado e a linha embaixo dele diz **Pick a career, or create one, to start**.

O **Play** é a única porta de entrada. Ele põe o arquivo do mod na pasta do seu jogo e então abre o AMS2 pela Steam. Um jogo que você mesmo abriu pela Steam é o Automobilista 2 puro, e o app vai oferecer reiniciá-lo.

Depois de conectado e com as abas à mostra, olhe o canto superior direito. Ele mostra o seu nome e, embaixo, a etiqueta **REP** seguida de um número de quatro dígitos. **Esse número é o seu Rating, não os seus pontos de reputação.** A etiqueta está no lugar errado e vai ser corrigida; até lá, leia aquele canto como o seu Rating. Os seus pontos de reputação são o número bem menor em **Market**, sob **REPUTATION**.

## Se algo parecer errado

- **"O assistente voltou depois de eu já ter configurado tudo"** - o app só o pula quando consegue ler a configuração dele direitinho, então um `%LOCALAPPDATA%\ZeroToApex` sumido ou corrompido manda você de volta. O seu save é um arquivo separado e não se perde nisso.
- **"O passo 2 não acha meu jogo e eu tenho o jogo, com certeza"** - a detecção só procura nos dois locais padrão de instalação da Steam. Use **Choose folder…** e aponte para a pasta que contém o jogo.
- **"A linha da pasta de usuário continua vermelha"** - essa linha procura um arquivo que o jogo escreve na primeira vez que abre. Abra o Automobilista 2, chegue aos menus, feche e aperte **Choose folder…** de novo.
- **"O Fix it for me não faz nada"** - o botão fica desativado enquanto o jogo está rodando, com **Close AMS2 first so I can edit the display config.** embaixo dele. Feche o jogo e aperte **Re-check**.
- **"O passo de importação me mostrou um código curto em vez de uma frase"** - quer dizer que a pasta que você escolheu não tem `career.sav`. Escolha a pasta que contém o arquivo, não a pasta acima dela.
- **"A geração das imagens parou logo no começo"** - leia a linha vermelha em vez de tentar de novo no escuro. Runtime faltando, sem espaço temporário e ferramenta de extração danificada dizem cada um o que é, e cada um pede uma solução diferente.
- **"Instalei tudo, mas todos os carros parecem iguais"** - você pulou ou cancelou o passo 4, então está com as imagens provisórias. **Settings**, **Game assets**, **Regenerate**.
- **"Meu antivírus apagou alguma coisa durante a instalação"** - restaure primeiro da quarentena e depois confira o SHA-256 do instalador contra a lista da versão antes de instalar de novo.
- **"Meu antivírus diz que é vírus. É seguro?"** - confira primeiro o hash contra o `SHA256SUMS.txt`: isso diz a você que ninguém trocou o arquivo no caminho. Depois, reporte a detecção ao seu fornecedor como falso positivo e mande para nós o texto e o nome do motor. Só depois disso vale a pena abrir uma exceção, e só para as três pastas listadas acima.

## Veja também

- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Criar o seu piloto](PT-Creating-Your-Driver)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Settings](PT-Settings)
- [Resolvendo problemas](PT-Troubleshooting)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Glossário](PT-Glossary)

---

[English](Installing) · [Español](ES-Installing) · **Português** · [Italiano](IT-Installing) · [Deutsch](DE-Installing) · [Français](FR-Installing) · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
