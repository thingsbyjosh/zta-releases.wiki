# Requisitos e compatibilidade

O que o Zero to Apex precisa no seu PC, contra quais versões do Automobilista 2 ele foi validado e o que ele faz quando a sua configuração não é uma que ele conheça.

## O que você precisa ter

| | |
|---|---|
| Windows 10 ou 11, 64 bits | O app é um programa de Windows. Não existe versão para Linux nem para macOS. |
| Automobilista 2 comprado e instalado pela Steam | O botão **Play** abre o jogo pela Steam, então a Steam precisa estar instalada e conseguir abrir o AMS2. |
| O jogo aberto pelo menos uma vez | O AMS2 só cria a pasta de usuário dele na primeira vez que roda, e é de lá que o app lê os seus ajustes de vídeo. |
| Cerca de 10 GB livres no disco que o Windows usa para arquivos temporários, e cerca de 450 MB que ficam depois | A primeira execução gera as fotos dos carros e os mapas das pistas a partir da sua própria instalação. Os 10 GB são temporários e são liberados sozinhos quando o passo termina. |
| O .NET Runtime para Windows 64 bits | Só para esse passo das imagens. Sem ele você recebe uma mensagem com a página de download, e dá para pular o passo e jogar com imagens provisórias. |

Dois ajustes dentro do AMS2 também precisam estar certos: o **Shared Memory** em **Project CARS 2**, e a janela sem bordas. [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) cobre os dois; o assistente de primeira execução confere o das bordas para você.

Tudo o que o mod faz é para um jogador só. Ele escreve a sua corrida no **Custom Race** do próprio jogo e lê o resultado de volta; não tem nada a ver com salas on-line.

Você não precisa de conta. **Connect Patreon**, em **Settings**, serve só para as funções de apoiador. Também não precisa de todos os DLCs: as categorias cujo conteúdo você não tem mostram **Requires DLC** e ficam trancadas, e o resto da carreira segue sem elas.

## Encontrar o seu jogo

O passo 2 do assistente de primeira execução, **Finding Automobilista 2**, mostra duas linhas: **Game installation** (a instalação do jogo) e **Game user folder** (a pasta de usuário do jogo). Cada uma termina num **Found** verde ou num **Not found** vermelho, com **Choose folder…** ao lado. O **Continue** fica apagado até as duas ficarem verdes.

A busca só conhece as duas pastas padrão da Steam no C:. Onde o *jogo* está não importa: uma biblioteca Steam num segundo disco é encontrada normalmente, porque o app lê a sua lista de bibliotecas e a segue. O que não é encontrado sozinho é um cliente Steam que você moveu para outro lugar — aí **Game installation** dá **Not found** e você aponta a pasta na mão. As duas linhas são independentes: a pasta de usuário é procurada nos seus Documentos, então ela pode estar verde com a instalação vermelha.

Quando uma linha dá **Not found** na busca automática, a frase embaixo dela diz o que ele estava procurando: **Couldn't find AMS2AVX.exe there.** para a instalação, e **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** para a pasta de usuário. Essa segunda quase sempre é um jogo que foi instalado mas nunca aberto. Se depois disso você escolher uma pasta na mão e for a pasta errada, a linha mostra o caminho que você escolheu e continua vermelha.

## A sua tela

O AMS2 tem que rodar em janela sem bordas. O assistente explica por quê no passo **Display requirement**: **The app covers the game window in management mode, so AMS2 must run in borderless.** — o app cobre a janela do jogo no modo de administração, então o AMS2 precisa rodar sem bordas. Ele lê o seu ajuste e mostra **Borderless is enabled.** ou **AMS2 is not in borderless mode.**, e o **Continue** só acende quando ele lê a primeira.

O **Fix it for me** faz a mudança para você e guarda uma cópia da configuração de vídeo original ao lado. Ele precisa do jogo fechado: com o AMS2 aberto você recebe **Close AMS2 first so I can edit the display config.** e o botão fica desativado. Se você preferir mudar dentro do AMS2, mude lá e aperte **Re-check**.

Esse passo é o que costuma travar quem usa três telas, porque esses arranjos em geral ficam em algum modo de tela cheia, e o passo não fica verde enquanto não ler janela sem bordas.

Resolução e proporção de tela, fora isso, são livres. Três telas, ultrawides e proporções incomuns são atendidos: quando o mod percorre os menus do jogo para montar a sua corrida, ele mede a faixa em que o jogo realmente desenha o menu, em vez de supor que o menu ocupa a tela inteira. Assim, uma área de trabalho larga em que o AMS2 centraliza o menu com tarjas pretas nas laterais funciona igual a um monitor 16:9 sozinho.

O app em si é uma janela comum numa das suas telas. Ele lembra onde você o deixou — posição, tamanho, monitor e se estava maximizado — e abre ali na próxima vez; se aquele monitor não estiver mais ligado, ele abre num que esteja. No modo de administração ele ocupa a tela inteira daquela em que está, e o botão ❐ no canto superior direito devolve o formato de janela. Essa escolha fica: o app volta ao que você escolheu por último.

## Quais versões do AMS2 funcionam

Cada versão do mod é validada contra versões específicas do jogo, hoje a 1.6.9.9 e a 1.6.9.91. A lista que vale é a que está escrita dentro do app, não uma anotada em qualquer outro lugar.

Quando você aperta **Play** numa versão que não está nessa lista, o app para antes de abrir qualquer coisa e mostra um painel âmbar, **AMS2 version not supported**, com a versão que ele leu do seu jogo e as que esta versão do mod suporta. Você tem duas saídas. **Check for a mod update** procura um Zero to Apex mais novo e vira **Install now** quando existe um. **Continue anyway (at your own risk)** joga mesmo assim, e o painel diz o que você está aceitando: rodar numa versão não validada pode travar o jogo.

Se a versão não puder ser lida de jeito nenhum, você não fica bloqueado e o jogo abre normalmente.

Um segundo caso, mais silencioso: o jogo abre e conecta, mas o mod não consegue se acoplar àquela versão. O **Hub** então mostra em âmbar **Safe mode: this AMS2 build is not supported; game actions are disabled.** — modo seguro, esta versão do AMS2 não é suportada e as ações de jogo estão desativadas. Você pode passear pela sua carreira, mas nada que dependa do jogo vai funcionar enquanto o mod não alcançar.

## Drivers de vídeo e overlays

Se outro programa se meter entre o AMS2 e a sua tela, o painel do mod dentro do jogo pode acabar sem lugar para desenhar: as corridas são montadas certinho, mas você não vê nada acontecendo no jogo.

O mod detecta essa interferência quando o jogo abre e escreve uma linha no registro de suporte com o nome do programa responsável. Quando ele reconhece o NVIDIA Smooth Motion, a linha já traz a solução: NVIDIA App > Graphics > Automobilista 2 > Smooth Motion desligado e, depois, reiniciar o jogo. Para qualquer outro caso, ele manda fechar as suas ferramentas de captura e overlay, ou desligar o hook de DirectX delas para o AMS2, e reiniciar o jogo. O registro se lê em **Settings**, **Support**, **View log**.

## Memória

Algumas máquinas congelam por um bom tempo quando você aperta **Race**, com o uso de memória do jogo subindo e nada acontecendo. A chave para isso fica no canto inferior esquerdo da tela do **Play**: **Low RAM (experimental)**. A própria dica dele diz a troca que você está fazendo: ele deixa de fazer uma busca pesada na memória inteira enquanto a corrida carrega. Vale a partir da próxima vez que você abrir o jogo.

## Conviver com outros mods

Para entrar no jogo, o mod põe um arquivo chamado `dinput8.dll` na sua pasta do AMS2 antes de abrir, e o jogo o carrega ao iniciar. Três consequências que vale conhecer.

O arquivo é removido quando você fecha o app — se o AMS2 ainda estiver aberto, o app espera um pouco pelo fechamento do jogo, porque o Windows não apaga um arquivo que o jogo carregou — e, se não deu para removê-lo naquele momento, ele é limpo na próxima vez que o app abrir. Então o AMS2 aberto direto pela Steam, com o Zero to Apex fechado, é o seu jogo comum, sem mod.

Se você já tinha um arquivo com esse nome, de outro mod, ele é movido para o lado e nunca sobrescrito, e volta ao lugar quando o nosso sai. Enquanto o nosso está lá, porém, é o outro mod que não carrega. Qualquer coisa que se acople ao jogo de outra forma não é afetada, e a entrada de volante e pedais passa direto, sem ser tocada.

O Windows só lê esse arquivo quando o jogo começa. É por isso que, se você abrir o AMS2 por conta própria e depois abrir o app, você recebe **AMS2 is running but not linked to the app.** — o AMS2 está rodando, mas não está conectado ao app — e o botão principal vira **Restart AMS2**. Apertá-lo ainda não fecha nada: ele se explica com **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** e espera um segundo toque, em **Yes, close and restart**.

O resto da sua instalação fica intocado. O mod escreve os grids de IA dele na pasta de pilotos de IA do próprio jogo, guardando uma cópia de qualquer arquivo que você já tivesse. O **Restore originals** devolve os seus e apaga o que o mod escreveu. Ele fica no canto inferior esquerdo da tela do **Play**, ao lado do número da versão, e pede dois toques: o segundo diz **Confirm restore**. Só funciona com o jogo fechado — caso contrário você recebe **Close Automobilista 2 first — its files are in use while the game runs.** O mod escreve os grids dele de novo na próxima vez que você apertar **Play**.

As pinturas reais opcionais são instaladas na pasta `Overrides` do jogo, o mesmo lugar de uma instalação manual de skin.

## Antivírus

Programas de segurança às vezes se interessam pelo arquivo acima, ou pelo próprio app. Se ele for para a quarentena, o **Play** falha com o painel **AMS2 bridge could not start** e uma linha dizendo o que está faltando, seguida de três passos: conferir o histórico de proteção da Segurança do Windows atrás de algo do Zero to Apex em quarentena, reinstalar apenas a partir da versão oficial e conferir o SHA-256 publicado, e enviar o arquivo ao seu fornecedor de segurança como falso positivo se ele tiver sido bloqueado. O passo de geração de imagens pode sofrer do mesmo jeito, e avisa: **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** — a ferramenta de extração que vem com o app está danificada e não consegue iniciar.

## Linux, Proton e o Steam Deck

Não são suportados. O que se publica é um instalador de Windows, e o único ambiente testado é Windows 10 ou 11 em 64 bits. Um Steam Deck roda a mesma base Linux e recebe a mesma resposta.

O Proton roda programas de Windows, então a pergunta sempre volta. O detalhe é que o Zero to Apex não roda ao lado do seu jogo. Ele lê a sua biblioteca Steam, põe um arquivo dentro da pasta do jogo, abre o jogo pela Steam, se acopla a ele enquanto roda, e lê e escreve na pasta de usuário do jogo o tempo todo. Cada uma dessas coisas atravessa a fronteira entre o app e o jogo e, dentro de uma camada de compatibilidade, os dois são mundos separados a não ser que alguém os faça compartilhar um só. Nada no app tenta arranjar isso, e nenhuma parte dele é testada ali. Se você conseguir fazer parte funcionar, não temos como ajudar com as partes que não funcionarem.

## VR

VR é suportado e tem páginas próprias. Em resumo: a linha na tela do **Play** alterna entre **Flat** e **VR**, e em **VR** a escolha de runtime é **SteamVR**, **Oculus VR** ou **Choose in Steam**, para qualquer caso que precise do seletor de execução da própria Steam. O painel flutuante dentro do headset funciona no SteamVR e no Oculus. Com o OpenComposite como runtime ativo, esse painel não inicia: o jogo continua rodando em VR, o app fica no seu monitor e o registro de suporte anota o motivo.

## Se algo parecer errado

- **"Diz Not found e meu jogo está bem ali, no meu disco D:"** - o disco não é o problema. O app encontra qualquer biblioteca Steam; o que ele só procura no lugar padrão é o cliente da Steam em si. Use **Choose folder…** na linha **Game installation** e aponte para a pasta que tem o AMS2AVX.exe.
- **"O Continue está apagado e não consigo passar do assistente"** - uma das duas linhas do passo de detecção não está verde, ou o passo de vídeo ainda não leu janela sem bordas. As duas travas estão no passo que você está vendo.
- **"Com três telas não inicia"** - três telas são suportadas. Confira primeiro o passo **Display requirement**: esses arranjos costumam ficar em algum modo de tela cheia, e o assistente não avança enquanto não ler **Borderless is enabled.** Depois, veja se a janela do app não abriu numa tela para a qual você não está olhando; ela reabre onde você a deixou.
- **"AMS2 didn't start in time."** - o app espera dois minutos pelo jogo aparecer. A Steam se atualizando, uma reconstrução de shaders ou um disco lento passam disso. Aperte **Play** de novo assim que o jogo estiver de pé.
- **"O painel âmbar diz que a minha versão do AMS2 não é suportada"** - o seu jogo foi atualizado antes do mod. Use **Check for a mod update** primeiro. O **Continue anyway (at your own risk)** está ali se você aceitar o risco de travar.
- **"O Hub diz Safe mode e nada ligado ao jogo funciona"** - o mod está conectado mas não consegue se acoplar àquela versão do AMS2. Mesma causa, mesma solução: atualizar o mod.
- **"A geração falhou e fala em .NET"** - a ferramenta que lê os arquivos do jogo precisa do .NET Runtime de 64 bits. Instale e aperte **Retry**, ou aperte **Continue** e gere as imagens depois, em **Settings**.
- **"Not enough temporary disk space (~10 GB needed during generation)."** - o espaço é preciso no disco em que o Windows guarda os arquivos temporários, normalmente aquele em que o próprio Windows está instalado, não o que tem o jogo.
- **"O AMS2 roda, mas nunca vejo a tela do mod dentro do jogo"** - provavelmente tem algo envolvendo o renderizador. Leia primeiro o registro de suporte: ele diz o nome do programa. O NVIDIA Smooth Motion e os ajustes do NVIDIA App para o Automobilista 2 são o caso mais comum; ferramentas de captura e overlay são o outro. Desligue o culpado e reinicie o jogo.
- **"Abri o AMS2 pela Steam e o app não conecta"** - o jogo lê o arquivo do mod só ao iniciar, então ele precisa ser reiniciado. O botão oferece exatamente isso.

## Veja também

- [Instalação](PT-Installing)
- [Conectar com o AMS2](PT-Linking-With-AMS2)
- [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Jogando em VR](PT-Playing-In-VR)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Versões e atualizações](PT-Versions-And-Updates)
- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)

---

[English](Requirements-And-Compatibility) · [Español](ES-Requirements-And-Compatibility) · **Português** · [Italiano](IT-Requirements-And-Compatibility) · [Deutsch](DE-Requirements-And-Compatibility) · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
