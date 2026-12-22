# Requisitos e compatibilidade

O que o Zero to Apex precisa no seu PC, contra quais versões do Automobilista 2 ele foi validado e o que ele faz quando a sua configuração não é uma que ele conheça.

## O que você precisa ter

| | |
|---|---|
| Windows 10 ou 11, 64 bits | O app é um programa de Windows. Não existe versão para Linux nem para macOS. |
| Automobilista 2 comprado e instalado pela Steam | O botão **Jogar** abre o jogo pela Steam, então a Steam precisa estar instalada e conseguir abrir o AMS2. |
| O jogo aberto pelo menos uma vez | O AMS2 só cria a pasta de usuário dele na primeira vez que roda, e é de lá que o app lê os seus ajustes de vídeo. |
| Cerca de 10 GB livres no disco que o Windows usa para arquivos temporários, e cerca de 450 MB que ficam depois | A primeira execução gera as fotos dos carros e os mapas das pistas a partir da sua própria instalação. Os 10 GB são temporários e são liberados sozinhos quando o passo termina. |
| O .NET Runtime para Windows 64 bits | Só para esse passo das imagens. Sem ele você recebe uma mensagem com a página de download, e dá para pular o passo e jogar com imagens provisórias. |

Na Steam o seu jogo precisa estar no AMS2 1.7.0 (veja abaixo). Dois ajustes dentro do AMS2 também precisam estar certos: **Shared Memory** em **Project CARS 2** e janela sem bordas. [Ajustes obrigatórios no AMS2](PT-Required-AMS2-Settings) cobre os dois; o assistente de primeira execução confere o de bordas para você.

Tudo o que o mod faz é para um jogador só. Ele escreve a sua corrida no **Custom Race** do próprio jogo e lê o resultado de volta; não tem nada a ver com salas on-line.

Você não precisa de conta. **Conectar Patreon**, em **Ajustes**, serve só para as funções de apoiador. Também não precisa de todos os DLCs: as categorias cujo conteúdo você não tem mostram **Requer DLC** e ficam trancadas, e o resto da carreira segue sem elas.

## Encontrar o seu jogo

O passo 2 do assistente de primeira execução, **Procurando Automobilista 2**, mostra duas linhas: **Instalação do jogo** e **Pasta de usuário do jogo**. Cada uma termina num **Encontrado** verde ou num **Não encontrado** vermelho, com **Escolher pasta…** ao lado. O **Continuar** fica apagado até as duas ficarem verdes.

A busca só conhece as duas pastas padrão da Steam no C:. Onde o *jogo* está não importa: uma biblioteca Steam num segundo disco é encontrada normalmente, porque o app lê a sua lista de bibliotecas e a segue. O que não é encontrado sozinho é um cliente Steam que você moveu para outro lugar — aí **Instalação do jogo** dá **Não encontrado** e você aponta a pasta na mão. As duas linhas são independentes: a pasta de usuário é procurada nos seus Documentos, então ela pode estar verde com a instalação vermelha.

Quando uma linha dá **Não encontrado** na busca automática, a frase embaixo dela diz o que ele estava procurando: **Não encontrei o AMS2AVX.exe aí.** para a instalação, e **Não encontrei o graphicsconfigdx11.xml aí. Rode o jogo uma vez e tente de novo.** para a pasta de usuário. Essa segunda quase sempre é um jogo que foi instalado mas nunca aberto. Se depois disso você escolher uma pasta na mão e for a pasta errada, a linha mostra o caminho que você escolheu e continua vermelha.

## A sua tela

O AMS2 tem que rodar em janela sem bordas. O assistente explica por quê no passo **Requisito de tela**: **O app cobre a janela do jogo no modo de gerenciamento, então o AMS2 precisa rodar sem bordas.** — o app cobre a janela do jogo no modo de administração, então o AMS2 precisa rodar sem bordas. Ele lê o seu ajuste e mostra **O modo sem bordas está ativado.** ou **O AMS2 não está no modo sem bordas.**, e o **Continuar** só acende quando ele lê a primeira.

O **Corrigir para mim** faz a mudança para você e guarda uma cópia da configuração de vídeo original ao lado. Ele precisa do jogo fechado: com o AMS2 aberto você recebe **Feche o AMS2 primeiro para eu poder editar a config de tela.** e o botão fica desativado. Se você preferir mudar dentro do AMS2, mude lá e aperte **Verificar de novo**.

Esse passo é o que costuma travar quem usa três telas, porque esses arranjos em geral ficam em algum modo de tela cheia, e o passo não fica verde enquanto não ler janela sem bordas.

Resolução e proporção de tela, fora isso, são livres. Três telas, ultrawides e proporções incomuns são atendidos: quando o mod percorre os menus do jogo para montar a sua corrida, ele mede a faixa em que o jogo realmente desenha o menu, em vez de supor que o menu ocupa a tela inteira. Assim, uma área de trabalho larga em que o AMS2 centraliza o menu com tarjas pretas nas laterais funciona igual a um monitor 16:9 sozinho.

O app em si é uma janela comum numa das suas telas. Ele lembra onde você o deixou — posição, tamanho, monitor e se estava maximizado — e abre ali na próxima vez; se aquele monitor não estiver mais ligado, ele abre num que esteja. No modo de administração ele ocupa a tela inteira daquela em que está, e o botão ❐ no canto superior direito devolve o formato de janela. Essa escolha fica: o app volta ao que você escolheu por último.

## Quais versões do AMS2 funcionam

Cada versão do mod é validada contra builds específicas do jogo. O Zero to Apex 0.8.3 precisa do **Automobilista 2 V1.7.0**: builds 1.7.0.24 e 1.7.0.25. Se você fica no branch `previousbuild` da Steam, mantenha o Zero to Apex 0.8.2. A lista que vale é a impressa no app.

Quando você aperta **Jogar** numa versão que não está nessa lista, o app para antes de abrir qualquer coisa e mostra um painel âmbar, **Versão do AMS2 não suportada**, com a versão que ele leu do seu jogo e as que esta versão do mod suporta. Você tem duas saídas. **Verificar atualização do mod** procura um Zero to Apex mais novo e vira **Instalar agora** quando existe um. **Continuar mesmo assim (por sua conta e risco)** joga mesmo assim, e o painel diz o que você está aceitando: rodar numa versão não validada pode travar o jogo.

Se a versão não puder ser lida de jeito nenhum, você não fica bloqueado e o jogo abre normalmente.

Um segundo caso, mais silencioso: o jogo abre e conecta, mas o mod não consegue se acoplar àquela versão. O **Início** então mostra em âmbar **Modo seguro: esta versão do AMS2 não é compatível; as ações no jogo estão desativadas.** — modo seguro, esta versão do AMS2 não é suportada e as ações de jogo estão desativadas. Você pode passear pela sua carreira, mas nada que dependa do jogo vai funcionar enquanto o mod não alcançar.

## Drivers de vídeo e overlays

Se outro programa se meter entre o AMS2 e a sua tela, o painel do mod dentro do jogo pode acabar sem lugar para desenhar: as corridas são montadas certinho, mas você não vê nada acontecendo no jogo.

O mod detecta essa interferência quando o jogo abre e escreve uma linha no registro de suporte com o nome do programa responsável. Quando ele reconhece o NVIDIA Smooth Motion, a linha já traz a solução: NVIDIA App > Graphics > Automobilista 2 > Smooth Motion desligado e, depois, reiniciar o jogo. Para qualquer outro caso, ele manda fechar as suas ferramentas de captura e overlay, ou desligar o hook de DirectX delas para o AMS2, e reiniciar o jogo. O registro se lê em **Ajustes**, **Suporte**, **Ver registro**.

## Memória

Algumas máquinas congelam por um bom tempo quando você aperta **Corridas**, com o uso de memória do jogo subindo e nada acontecendo. A chave para isso fica no canto inferior esquerdo da tela **Jogar**: **Low RAM (experimental)**. A própria dica dele diz a troca que você está fazendo: ele deixa de fazer uma busca pesada na memória inteira enquanto a corrida carrega. Vale a partir da próxima vez que você abrir o jogo.

## Conviver com outros mods

Para entrar no jogo, o mod põe um arquivo chamado `dinput8.dll` na sua pasta do AMS2 antes de abrir, e o jogo o carrega ao iniciar. Três consequências que vale conhecer.

O arquivo é removido quando você fecha o app — se o AMS2 ainda estiver aberto, o app espera um pouco pelo fechamento do jogo, porque o Windows não apaga um arquivo que o jogo carregou — e, se não deu para removê-lo naquele momento, ele é limpo na próxima vez que o app abrir. Então o AMS2 aberto direto pela Steam, com o Zero to Apex fechado, é o seu jogo comum, sem mod.

Se outro programa colocou o próprio `dinput8.dll` na pasta do AMS2 (ferramentas de volante e force feedback fazem isso), ele é posto de lado, nunca sobrescrito, e volta quando o nosso é removido. Enquanto o nosso está no lugar, o mod repassa tudo pelo arquivo daquele programa, então ele continua funcionando.

O Windows só lê esse arquivo quando o jogo começa. É por isso que, se você abrir o AMS2 por conta própria e depois abrir o app, você recebe **AMS2 is running but not linked to the app.** — o AMS2 está rodando, mas não está conectado ao app — e o botão principal vira **Reiniciar o AMS2**. Apertá-lo ainda não fecha nada: ele se explica com **O AMS2 já está aberto. O Windows só lê o arquivo do overlay quando o jogo inicia, então é preciso reiniciá-lo. Qualquer corrida em andamento será perdida.** e espera um segundo toque, em **Sim, fechar e reiniciar**.

O resto da sua instalação fica intocado. O mod escreve os grids de IA dele na pasta de pilotos de IA do próprio jogo, guardando uma cópia de qualquer arquivo que você já tivesse. O **Restaurar originais** devolve os seus e apaga o que o mod escreveu. Ele fica no canto inferior esquerdo da tela **Jogar**, ao lado do número da versão, e pede dois toques: o segundo diz **Confirmar restauração**. Só funciona com o jogo fechado — caso contrário você recebe **Feche o Automobilista 2 primeiro — os arquivos dele estão em uso enquanto o jogo roda.** O mod escreve os grids dele de novo na próxima vez que você apertar **Jogar**.

As pinturas reais opcionais são instaladas na pasta `Overrides` do jogo, o mesmo lugar de uma instalação manual de skin.

## Antivírus

Programas de segurança às vezes se interessam pelo arquivo acima, ou pelo próprio app. Se ele for para a quarentena, o **Jogar** falha com o painel **Ponte do AMS2 não iniciada** e uma linha dizendo o que está faltando, seguida de três passos: conferir o histórico de proteção da Segurança do Windows atrás de algo do Zero to Apex em quarentena, reinstalar apenas a partir da versão oficial e conferir o SHA-256 publicado, e enviar o arquivo ao seu fornecedor de segurança como falso positivo se ele tiver sido bloqueado. O passo de geração de imagens pode sofrer do mesmo jeito, e avisa: **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** — a ferramenta de extração que vem com o app está danificada e não consegue iniciar.

## Linux, Proton e o Steam Deck

Não são suportados. O que se publica é um instalador de Windows, e o único ambiente testado é Windows 10 ou 11 em 64 bits. Um Steam Deck roda a mesma base Linux e recebe a mesma resposta.

O Proton roda programas de Windows, então a pergunta sempre volta. O detalhe é que o Zero to Apex não roda ao lado do seu jogo. Ele lê a sua biblioteca Steam, põe um arquivo dentro da pasta do jogo, abre o jogo pela Steam, se acopla a ele enquanto roda, e lê e escreve na pasta de usuário do jogo o tempo todo. Cada uma dessas coisas atravessa a fronteira entre o app e o jogo e, dentro de uma camada de compatibilidade, os dois são mundos separados a não ser que alguém os faça compartilhar um só. Nada no app tenta arranjar isso, e nenhuma parte dele é testada ali. Se você conseguir fazer parte funcionar, não temos como ajudar com as partes que não funcionarem.

## VR

VR é suportado e tem páginas próprias. Em resumo: a linha na tela **Jogar** alterna entre **Tela plana** e **VR**, e em **VR** a escolha de runtime é **SteamVR**, **Oculus VR** ou **Escolher no Steam** para tudo que precisa do seletor da própria Steam. O painel flutuante dentro do headset funciona no SteamVR e no Oculus. OpenComposite (com VDXR, PimaxXR, WMR ou o OpenXR da Meta) é detectado sozinho, e o painel aparece no headset também.

## Se algo parecer errado

- **"Diz Não encontrado e o jogo está bem ali no meu drive D:"** - o drive não é o problema. O app acha qualquer biblioteca da Steam; o que ele só procura no lugar padrão é o próprio cliente Steam. Use **Escolher pasta…** na linha **Instalação do jogo** e aponte para a pasta com AMS2AVX.exe ou AMS2.exe.
- **"Continuar está cinza e não passo do assistente"** - uma das duas linhas do passo de detecção não está verde, ou o passo de tela ainda não leu sem bordas. As duas travas estão no passo que você está vendo.
- **"Com três telas não começa"** - triple screen é suportado. Confira primeiro o passo **Requisito de tela**: esses rigs costumam ficar em tela cheia, e o assistente não continua até ele dizer **O modo sem bordas está ativado.** Depois veja se a janela do app abriu numa tela que você não está olhando; ela reabre onde você a deixou.
- **"O AMS2 não iniciou a tempo."** - o app espera dois minutos o jogo aparecer. Steam se atualizando, uma recompilação de shaders ou um disco lento podem passar disso. Aperte **Jogar** de novo quando o jogo estiver aberto.
- **"O painel âmbar diz que minha versão do AMS2 não é suportada"** - o jogo não está na 1.7.0, ou se atualizou antes do mod. Veja a versão que ele nomeia e use **Verificar atualização do mod**. **Continuar mesmo assim (por sua conta e risco)** está lá se você aceita o risco de travamento.
- **"Início diz Safe mode e nada do jogo funciona"** - o mod está conectado mas não consegue se acoplar àquela build do AMS2. Mesma causa, mesma solução: atualize o mod.
- **"A geração falhou e fala em .NET"** - a ferramenta que lê os arquivos do jogo precisa do .NET Runtime de 64 bits. Instale e aperte **Tentar novamente**, ou aperte **Continuar** e gere as imagens depois em **Ajustes**.
- **"Not enough temporary disk space (~10 GB needed during generation)."** - o espaço é preciso no drive onde o Windows guarda arquivos temporários, geralmente o do próprio Windows, não o do jogo.
- **"O AMS2 roda mas nunca vejo a tela do mod no jogo"** - algo provavelmente envolve o renderizador. Leia antes o log de suporte: ele nomeia o programa. O Smooth Motion e os ajustes do NVIDIA App para o Automobilista 2 são o caso comum; ferramentas de captura e overlay são o outro. Desligue o culpado e reinicie o jogo.
- **"Abri o AMS2 pela Steam e o app não se conecta"** - o jogo só lê o arquivo do mod na inicialização, então precisa ser reiniciado. O botão oferece exatamente isso.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
