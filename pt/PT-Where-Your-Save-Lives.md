# Onde fica o seu save

Tudo o que o Zero to Apex escreve sobre você fica numa pasta só do seu PC, e cada uma das suas carreiras é uma pasta própria dentro dela.

## A pasta

`%LOCALAPPDATA%\ZeroToApex`. Cole isso na barra de endereço de qualquer janela do Explorador e ela abre; por extenso, é `C:\Users\<seu nome>\AppData\Local\ZeroToApex`. O atalho de dentro do app é **Ajustes** → **Suporte** → **Ver registro**, que abre a subpasta `logs` desse mesmo lugar. Suba um nível e você está olhando o conjunto todo.

| Dentro | O que guarda |
|---|---|
| `saves\profiles\` | Uma pasta por carreira. Essa é a parte que vale fazer backup. |
| `saves\active_profile.txt` | Qual dessas carreiras carrega na próxima vez que você jogar. |
| `config.json` | Os ajustes que são do app e não de uma carreira: idioma, onde o AMS2 está instalado, o painel do headset, o **Máximo de carros na pista**. |
| `account.json` | A sua ligação com o Patreon, para que **Ajustes** → **Conta** não pergunte de novo a cada abertura. |
| `logs\` | `zta_support.log` e `zta_engine.log` — os dois arquivos para anexar quando você reportar um bug. Eles são reciclados quando ficam grandes, para a pasta não crescer sem fim. Se o próprio app morrer ao abrir, ele deixa um terceiro arquivo aqui, o `app_panic.log`. |
| `data\` | Fotos dos carros, mapas das pistas, calendários, categorias e o catálogo de skins. Também os eventos especiais baixados da internet, guardados aqui para continuarem funcionando sem conexão. O app atualiza sozinho os calendários, as categorias e as pinturas recomendadas daqui na primeira vez que você o abre depois de uma atualização. |
| `cache\` | O que o mod descobriu sobre o conteúdo instalado na sua cópia do AMS2, mais as suas escolhas por pacote em **Ajustes** → **Conteúdo e DLC**. |
| `telemetry_queue.json` | Corridas que não puderam ser enviadas quando terminaram, esperando a sua conexão voltar. Ponha **Dados de corrida** → **Enviar dados da corrida** em **Desligado** e o que estava na fila é apagado em vez de enviado. |

Só a `saves\` é insubstituível. Todo o resto o app reconstrói: apague o `config.json` e o assistente de boas-vindas roda de novo; apague a `data\` e **Ajustes** → **Assets do jogo** → **Regenerar** devolve as imagens. Apagar a `cache\` só custa as suas escolhas por pacote, que voltam para **Auto**.

## Três carreiras, três pastas

A janela Jogar, antes de conectar ao AMS2, mostra **Perfil de piloto** com três slots. Um slot preenchido é uma carreira, a que você está jogando é marcada **Ativo** e **Jogar** fica desativado até uma ser escolhida — *Escolha uma carreira, ou crie uma, para começar*. Um slot vazio é um botão **Nova carreira** com um **+** grande; apertá-lo vira o slot numa escolha de **Ritmo da carreira**, **Fácil**, **Normal** ou **Difícil**, e escolher uma cria a carreira e a nomeia **Save 1**, **Save 2** ou **Save 3**. Você pode mudar o ritmo depois em **Ajustes**. **Fácil** e **Difícil** ficam visíveis como um pequeno selo no slot; **Normal** é o padrão e não mostra nada.

O ✕ no canto de um espaço pergunta **Excluir este perfil?**. Confirme com **Excluir** e a pasta daquela carreira vai junto: dinheiro, contratos, campeonatos, histórico de corridas, tudo. Não tem desfazer e não tem lixeira.

**Ajustes** → **Perfis** faz as mesmas três coisas com o jogo conectado — **Trocar**, **Excluir**, que pergunta **Excluir para sempre?**, e **Criar**, que pede que você digite um nome em vez de numerar por você — e acrescenta uma que a janela do Play não tem: uma carreira pode ser criada no modo **Sandbox**, *everything unlocked from the start plus 10,000,000 CR. No calibration race.*, tudo destravado desde o começo mais 10.000.000 de créditos e nenhuma corrida de calibração. De um jeito ou de outro o teto é o mesmo: **Max 3 profiles — delete one to add another.**

Trocar de carreira reescreve os grids de IA, então a aba **Ajustes** manda reiniciar o AMS2 depois. Os grids na pista são os que o jogo leu quando abriu.

## O que é de uma carreira e o que não é

Uma pasta de carreira guarda o seu dinheiro e os seus carros com as pinturas em que foram comprados, o contrato com objetivos e anos restantes, a caixa de entrada, ofertas, candidaturas e rivalidades, as licenças de piloto, as classificações de todas as temporadas que você fechou e o registro de corridas por trás de **Tempos**. Também guarda o seu Rating e os pontos de reputação, que são dois números diferentes.

O Rating é o número de quatro dígitos ao lado de **RATING** no canto superior direito; os pontos de reputação são mostrados como **REP** em **Resultados**. [Glossário](PT-Glossary) diz qual é qual.

Alguns ajustes também moram dentro da carreira, para poderem ser diferentes entre as três: a dificuldade adaptativa de cada categoria, a sua escolha de **Origem do clima** e a regra de **Safety car / Full Course Yellow**. O resto — idioma, os caminhos até o AMS2, o painel do headset, o **Máximo de carros na pista**, a sua resposta ao **Enviar dados da corrida**, a sua ligação com o Patreon — é do app inteiro e vale para as três carreiras.

As dicas guiadas são um terceiro caso. Elas são lembradas pelo próprio app, não nessa pasta, e por instalação, não por carreira: começar uma carreira nova não as repete, e copiar a sua pasta para outro PC não as leva junto. **Ajustes** → **Tutorial da interface** → **Mostrar novamente** traz todas de volta. O mesmo vale para um punhado de preferências do app que você ajusta fora do assistente, como o **Troca automática de foco**.

## Quando ele é gravado

Não existe botão de salvar. O mod grava sempre que algo muda — uma corrida apurada, um contrato assinado, uma carta comprada, uma dificuldade ajustada — e grava de dentro do AMS2, então a sua carreira só está sendo registrada enquanto o jogo estiver conectado. Antes de conectar, o app só cria a pasta da carreira e anota qual espaço você escolheu.

Cada gravação vai para um arquivo temporário e depois substitui o antigo numa etapa só, de modo que uma gravação interrompida deixa o save anterior inteiro em vez de meio save novo. Um `career.sav.tmp` largado numa pasta de carreira é o sinal visível de que a substituição não passou; o **Registro de atividade** diz isso com todas as letras.

## Fazer backup de uma carreira, ou levá-la para outro PC

Feche o AMS2 e copie a pasta da carreira de dentro de `saves\profiles\`. Aquela pasta é a carreira inteira. Para restaurar, ou para levá-la a outra máquina, devolva a pasta a `saves\profiles\` e ela aparece como um espaço na janela do Play na abertura seguinte. A janela só desenha três espaços, então uma quarta pasta simplesmente não aparece: abra vaga antes.

**Antes de atualizar para a 0.8.3, faça backup de `saves\`.** Uma carreira aberta na 0.8.3 não deve ser aberta de novo com a 0.8.2. O app também guarda a própria cópia das suas carreiras antes de algumas migrações grandes (0.7.0 e 0.8.0); **Ajustes** → **Suporte** diz onde.

Copie só as pastas de carreira quando o destino for outro PC. A pasta `ZeroToApex` inteira carrega o `config.json`, e esse arquivo guarda o caminho até o AMS2 na máquina de onde você copiou; não existe campo de caminho em **Ajustes** para corrigir isso depois. Se você copiou tudo e o app nunca conecta ao jogo, apague o `config.json` e rode o assistente de boas-vindas de novo — as suas carreiras não são afetadas por isso.

## Trazer uma carreira de uma versão antiga

O último passo do assistente de boas-vindas, **Sua carreira**, oferece o **Importar save existente** — *Traga um career.sav de uma build anterior.*, traga um career.sav de uma versão anterior. Ele pede a pasta que contém o `career.sav`, não o arquivo em si; escolha uma pasta sem ele e ele mostra um erro e fica no mesmo passo.

Um save importado é copiado para a pasta `saves\` e aparece na janela do Play como uma carreira chamada **Default**. Na primeira vez que você escolhe esse espaço, ele é arquivado numa pasta de carreira própria dentro de `saves\profiles\`, como qualquer outra. Saves de versões antigas são atualizados conforme carregam, mantendo a dificuldade por categoria, o modo de clima, as bandeiras amarelas e os contratos.

## O que o mod escreve fora da pasta dele

A sua instalação do AMS2 e a sua pasta de usuário do AMS2.

Ele escreve os grids de IA em `UserData\CustomAIDrivers` ali, com backup de qualquer arquivo seu que precise pôr de lado. **Restaurar originais**, na tela **Jogar**, devolve esses e remove os do mod; feche o AMS2 antes e conte que o mod escreva os grids de novo na próxima vez que você jogar. Pacotes de skin que você solta na janela vão para os overrides de pinturas customizadas do jogo, e nunca para a pasta da IA, mesmo quando o pacote traz um próprio.

O mod também carrega por um `dinput8.dll` posto na pasta do jogo. Ele é retirado quando você fecha o app, Alt+F4 incluído, e o desinstalador também o remove — que é o motivo de o desinstalador insistir em fechar o AMS2 antes, já que o jogo mantém esse arquivo aberto enquanto roda.

O único arquivo em que ele mexe fora da instalação é a configuração de vídeo do jogo, e só se você pedir: o **Corrigir para mim** do assistente de boas-vindas põe o AMS2 em janela sem bordas para você e guarda uma cópia do original ao lado.

## Atualizar, desinstalar e o nome antigo da pasta

Instalar uma versão nova não toca em `saves\`. As suas carreiras sobrevivem a atualizações e reinstalações.

O desinstalador apaga as suas carreiras só se você marcar a opção de apagar os dados do aplicativo. Deixe desmarcada e a pasta fica para a próxima instalação. Marque e tanto esta pasta quanto a antiga `AMS2Career` são removidas de vez.

Se você está por aqui desde antes da mudança de nome, a `AMS2Career` no mesmo lugar é aquela casa antiga. Na primeira abertura depois da atualização, o app renomeia aquela pasta inteira para `ZeroToApex`, e só faz isso enquanto ainda não existir uma pasta `ZeroToApex` — ele não junta duas nem escreve por cima de uma. Se a renomeação não puder acontecer, o mod segue lendo a `AMS2Career` onde ela está, então a sua carreira continua carregando de qualquer jeito. Duas pastas lado a lado querem dizer que a renomeação nunca rodou: o mod está usando a `ZeroToApex`, e o que você ainda quiser tirar da `AMS2Career` tem que mover na mão.

## Se algo parecer errado

- **"Abri o app e minha carreira sumiu"** - veja qual slot mostra **Ativo** na janela Jogar; outro pode estar selecionado. Se nenhum slot mostra a sua carreira, procure a pasta dela em `saves\profiles\`. Um save faltando não é erro para o mod: ele simplesmente começa uma carreira nova.
- **"O assistente de boas-vindas voltou depois de uma atualização"** - o app não conseguiu ler o `config.json`, então pergunta de novo. As carreiras estão intactas em `saves\`. Termine o assistente e escolha o seu slot.
- **"Há um career.sav.tmp na minha pasta de carreira"** - o último salvamento não conseguiu substituir o arquivo anterior. O anterior está intacto, e o culpado usual é um antivírus ou uma sincronização na nuvem segurando a pasta aberta. Exclua `%LOCALAPPDATA%\ZeroToApex` dos dois.
- **"Apaguei o slot errado"** - ele foi embora. Só uma cópia que você mesmo fez o traz de volta.
- **"Há duas pastas e uma tem um nome estragado"** - nomes de usuário do Windows com acentos produziam uma segunda pasta com o acento quebrado. O mod a funde de volta na certa quando inicia, e a fusão nunca sobrescreve um arquivo que já existe no lado correto.
- **"Um ajuste que mudei aparece na minha outra carreira"** - idioma, caminhos, o painel do headset, **Máximo de carros na pista** e a resposta a **Enviar dados da corrida** são compartilhados pelas três. Só dificuldade, clima e a bandeira amarela pertencem a uma carreira.
- **"Ainda há uma pasta AMS2Career ao lado da ZeroToApex"** - a renomeação do nome antigo nunca rodou, porque a pasta nova já existia. Nada foi fundido e nada foi perdido. O mod está lendo a `ZeroToApex`; mova à mão o que ainda quiser, com o app fechado.
- **"O app está aberto mas nada está sendo salvo"** - a carreira só é escrita enquanto o AMS2 está conectado. Veja o estado da conexão na tela Jogar: **Sem conexão com o jogo** quer dizer que nada está sendo registrado.

## Veja também

- [Instalação](PT-Installing)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Settings](PT-Settings)
- [Criar o seu piloto](PT-Creating-Your-Driver)
- [Glossário](PT-Glossary)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Where-Your-Save-Lives) · [Español](ES-Where-Your-Save-Lives) · **Português** · [Italiano](IT-Where-Your-Save-Lives) · [Deutsch](DE-Where-Your-Save-Lives) · [Français](FR-Where-Your-Save-Lives) · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
