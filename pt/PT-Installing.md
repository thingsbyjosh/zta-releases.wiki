# Instalação

O Zero to Apex se instala como qualquer outro programa de Windows e, na primeira vez que você o abre, um assistente de cinco passos encontra o seu jogo, confere um ajuste do jogo e prepara as imagens.

## Antes de baixar

O Zero to Apex 0.8.3 precisa do **Automobilista 2 V1.7.0** (builds 1.7.0.24 e 1.7.0.25). No branch `previousbuild` da Steam, mantenha a 0.8.2. Se você está atualizando, faça backup de `%LocalAppData%\ZeroToApex\saves` primeiro, não abra de novo com a 0.8.2 uma carreira atualizada, e depois de instalar vá em **Ajustes** → **Assets do jogo** → **Regenerar**. Veja [Versões e atualizações](PT-Versions-And-Updates).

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

O cabeçalho conta os passos, de **Passo 1 de 5** a **Passo 5 de 5**, com bolinhas ao lado. O **Continuar** no canto inferior direito fica apagado enquanto o passo em que você está não estiver resolvido, e o **Voltar** volta ao anterior.

**1. Idioma.** Escolha um; o app começa no idioma do seu sistema. O app inteiro muda no momento em que você aperta, assistente incluído. Depois você troca com o botão de bandeira na barra superior.

**2. Procurando Automobilista 2.** Duas linhas, **Instalação do jogo** e **Pasta de usuário do jogo**. Cada uma mostra o caminho que encontrou à esquerda e uma etiqueta de estado à direita; um **Encontrado** verde nas duas quer dizer que você terminou aqui. A detecção só procura a Steam em si nos dois lugares padrão dentro de Arquivos de Programas do disco C:; o jogo pode estar em qualquer disco, porque a partir dali o app segue a sua lista de bibliotecas Steam. Um cliente Steam instalado num lugar incomum é o que faz a busca voltar vazia. Quando uma linha diz **Não encontrado**, aperte **Escolher pasta…** e aponte a pasta você mesmo. O assistente confere o que você escolheu e avisa se for a pasta errada: **Não encontrei o AMS2AVX.exe aí.** para a instalação, e **Não encontrei o graphicsconfigdx11.xml aí. Rode o jogo uma vez e tente de novo.** para a pasta de usuário, que é a mensagem de quando o jogo nunca foi aberto. O **Continuar** fica desligado até as duas linhas ficarem verdes.

**3. Requisito de tela.** Aqui o app se explica: **O app cobre a janela do jogo no modo de gerenciamento, então o AMS2 precisa rodar sem bordas.** Se já estiver certo, você recebe **O modo sem bordas está ativado.** e pode seguir. Se não, recebe **O AMS2 não está no modo sem bordas.** e dois botões. O **Corrigir para mim** muda o ajuste para você, guardando antes uma cópia da sua configuração de vídeo original. O **Verificar de novo** lê o ajuste de novo, e é o que você aperta depois de mudar dentro do jogo por conta própria. O jogo tem que estar fechado para o app mexer nesse arquivo e, enquanto ele estiver aberto, você recebe **Feche o AMS2 primeiro para eu poder editar a config de tela.** e o botão de correção fica desativado. O **Continuar** não acende enquanto o app não ler janela sem bordas, e não há como passar deste passo sem isso.

**4. Preparar assets do jogo.** Aperte **Gerar agora** e ele roda, mostrando uma barra de progresso e uma linha com o que está sendo extraído e convertido, com um **Cancelar** embaixo. Leva mais ou menos de três a seis minutos. As imagens saem da sua própria instalação; nada do jogo é redistribuído. Dá para pular o passo inteiro apertando **Continuar**, e nesse caso o app roda com imagens provisórias e você gera as de verdade depois, em **Ajustes**, na parte de **Assets do jogo**, com **Regenerar**. O que não dá é avançar enquanto ele está rodando.

**5. Sua carreira.** Três cartões, e o cartão é o botão: não há **Continuar** neste passo. Só o **Importar save existente** faz algum trabalho aqui. Ele abre um seletor de pastas para você trazer uma carreira de uma versão antiga: escolha a pasta que contém o `career.sav`, não a pasta acima dela, e o app copia esse arquivo para a pasta dele dentro de `%LOCALAPPDATA%\ZeroToApex`. Se a pasta que você escolheu não tiver save nenhum, o assistente avisa na hora — embora o que ele mostre hoje seja um código curto, não uma frase. Se o save for de uma versão que o motor já não consegue ler, você descobre depois, na hora de carregá-lo. **Nova carreira** e **Só explorar** simplesmente fecham o assistente e deixam você na mesma tela, que é onde a carreira em si é criada.

Tudo o que você escolheu é gravado em `%LOCALAPPDATA%\ZeroToApex`. O assistente não roda de novo, a não ser que essa configuração suma, volte ilegível ou deixe de ter um caminho para o seu jogo.

## Quando o passo 4 falha

As falhas aparecem em vermelho embaixo do passo, e o app troca o despejo técnico bruto por algo com que você possa fazer alguma coisa. Há três que ele reconhece pelo nome.

| O que ele diz | O que fazer |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Instale o .NET Runtime, tomando o cuidado de pegar a versão x64. A mensagem traz o link da página de download. |
| **Espaço temporário insuficiente em disco (~10 GB necessários durante a geração).** | Libere espaço no disco que o Windows usa para arquivos temporários, que não é necessariamente o disco em que você instalou. |
| Uma mensagem dizendo que a ferramenta de extração que vem com o app está danificada e não consegue iniciar | Uma instalação interrompida, ou um antivírus que pôs parte dela em quarentena. A mensagem termina com o que fazer: **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Qualquer outra coisa aparece como **A geração falhou:** seguido do motivo por trás. Copie essa linha vermelha antes de sair do passo: o assistente a mostra, mas não a guarda em lugar nenhum. A mesma operação, iniciada depois em **Ajustes**, aparece como **Falha:**, e essa fica registrada no **Registro de atividade** — **Ajustes**, **Suporte**, **Ver registro** abre a pasta com os arquivos para anexar a um relato de bug.

O **Tentar novamente** roda o passo inteiro de novo. É seguro rodar mais de uma vez: as imagens que já existem são mantidas e só as que faltam são criadas. Os arquivos temporários são limpos a cada saída, inclusive quando você cancela.

## O que você vê em seguida

Terminar o assistente não joga você dentro de uma carreira. Ele deixa você na tela de abertura, que diz **Sem conexão com o jogo** e não mostra aba nenhuma, porque nada da carreira funciona enquanto o app e o Automobilista 2 não estiverem conectados.

As suas carreiras moram aqui, em **Perfil de piloto**, em três slots. Um slot vazio diz **+ Nova carreira**; aperte e o slot vira **Ritmo da carreira**, e escolher **Fácil**, **Normal** ou **Difícil** cria a carreira. Dá para mudar depois em **Ajustes**: ele escala o dinheiro, a REP e o XP que você ganha e não mexe na IA na pista. Até um slot ser selecionado, **Jogar** fica cinza e a linha abaixo diz **Escolha uma carreira, ou crie uma, para começar**.

O **Jogar** é a única porta de entrada. Ele põe o arquivo do mod na pasta do seu jogo e então abre o AMS2 pela Steam. Um jogo que você mesmo abriu pela Steam é o Automobilista 2 puro, e o app vai oferecer reiniciá-lo.

Quando você estiver conectado e o app mostrar as abas, olhe o canto superior direito. Ele mostra o seu nome e, embaixo, **RATING** com um número de quatro dígitos. Os pontos de reputação são um número à parte, mostrado como **REP** em **Resultados**.

## Se algo parecer errado

- **"O assistente voltou depois de eu já ter configurado tudo"** - o app só o pula quando consegue ler a configuração dele direitinho, então um `%LOCALAPPDATA%\ZeroToApex` sumido ou corrompido manda você de volta. O seu save é um arquivo separado e não se perde nisso.
- **"O passo 2 não acha meu jogo e eu tenho o jogo, com certeza"** - a detecção só procura nos dois locais padrão de instalação da Steam. Use **Escolher pasta…** e aponte para a pasta que contém o jogo.
- **"A linha da pasta de usuário continua vermelha"** - essa linha procura um arquivo que o jogo escreve na primeira vez que abre. Abra o Automobilista 2, chegue aos menus, feche e aperte **Escolher pasta…** de novo.
- **"O Fix it for me não faz nada"** - o botão fica desativado enquanto o jogo está rodando, com **Feche o AMS2 primeiro para eu poder editar a config de tela.** embaixo dele. Feche o jogo e aperte **Verificar de novo**.
- **"O passo de importação me mostrou um código curto em vez de uma frase"** - quer dizer que a pasta que você escolheu não tem `career.sav`. Escolha a pasta que contém o arquivo, não a pasta acima dela.
- **"A geração das imagens parou logo no começo"** - leia a linha vermelha em vez de tentar de novo no escuro. Runtime faltando, sem espaço temporário e ferramenta de extração danificada dizem cada um o que é, e cada um pede uma solução diferente.
- **"Instalei tudo, mas todos os carros parecem iguais"** - você pulou ou cancelou o passo 4, então está com as imagens provisórias. **Ajustes**, **Assets do jogo**, **Regenerar**.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
