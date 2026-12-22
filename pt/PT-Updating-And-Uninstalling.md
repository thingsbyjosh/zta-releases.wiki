# Atualizar e desinstalar

Como o app se atualiza, o que ele escreve na sua pasta do Automobilista 2 e como recuperar cada um desses arquivos.

## Atualizar para a 0.8.3

Faça antes um backup de `%LocalAppData%\ZeroToApex\saves`. Esta versão funciona só com o AMS2 V1.7.0; se você fica no branch `previousbuild` da Steam, mantenha a 0.8.2. Depois de instalar, vá em **Ajustes** → **Assets do jogo** → **Regenerar**, e não abra de novo com a 0.8.2 uma carreira atualizada. [Versões e atualizações](PT-Versions-And-Updates) tem os passos.

## Atualizar o app

O app procura uma versão nova toda vez que abre. Se houver uma, aparece um painel com o título **Atualização disponível** trazendo o número da versão, uma lista de **Novidades** e dois botões.

O **Novidades** é uma manchete por mudança, com a quantidade de mudanças ao lado. O **Ver os detalhes** abre o parágrafo embaixo de cada manchete e o **Só os títulos** volta a fechá-los. Quando as notas de uma versão não estão escritas nesse formato, o bloco simplesmente não é desenhado, e o resto do painel funciona normalmente.

O **Mais tarde** guarda o painel até a próxima vez que você abrir o app. Ele nunca aparece por cima de uma corrida que você já lançou.

Você também pode ir atrás. **Ajustes** → **Atualizações** mostra a **Current version** e um botão **Buscar atualizações**, e responde com **Você está atualizado** ou com a versão disponível, seguida do mesmo bloco **Novidades** e de um botão **Instalar agora**. A tela com o botão **Jogar** mostra a versão instalada no canto inferior esquerdo, com essa mesma linha de estado ao lado.

O **Instalar agora** baixa a versão, mostrando **Baixando…** com uma porcentagem, depois diz **Reiniciando para aplicar a atualização…** e reinicia o app para você. Se algo falhar, a linha vira **Update error** com o motivo, e nada é instalado. O painel de abertura passa a deixar só o **Mais tarde**; **Ajustes** → **Atualizações** volta a mostrar **Buscar atualizações**, e é ali que você tenta de novo. O app só aceita atualizações vindas das versões oficiais, que é o que diz a linha embaixo daquele título.

Feche o Automobilista 2 antes de instalar uma atualização. Ela não fecha o jogo por você e não mexe nos seus arquivos de IA, mas o app reinicia para terminar, e um jogo que já está rodando continua com a versão com que abriu. O próprio app põe isso em palavras quando você tenta se acoplar a um jogo já aberto: *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## O que uma atualização faz com a sua carreira

Carreiras, perfis, ajustes e logs moram em `%LOCALAPPDATA%\ZeroToApex`, e instalar uma versão não toca nessa pasta. Uma carreira aberta numa versão mais nova é atualizada, e voltar a uma mais antiga não é suportado. Um save escrito por uma build antiga abre depois de atualizar com a dificuldade por categoria, o modo de clima, a bandeira amarela, a escolha de telemetria e os contratos como estavam. Se a sua carreira veio de uma build que guardava os arquivos sob o nome de pasta antigo, o app ainda a acha. Uma carreira solta fora da pasta de saves é arquivada nela na próxima abertura, temporada e classificações incluídas, e nunca sobrescreve uma mais nova que esteja ali.

O que uma atualização muda mesmo são os dados do próprio mod: calendários, categorias e a lista de pinturas recomendadas. O app confere esses dados toda vez que abre e copia a versão nova quando ela mudou, então isso entra na primeira abertura depois da instalação — que é justamente o reinício que o atualizador faz por você.

## Depois de uma atualização do Automobilista 2

Vale fazer duas coisas quando é o jogo que atualiza.

Carros e pistas novos precisam das imagens deles. **Ajustes** → **Assets do jogo** → **Regenerar**, que já diz o que vai fazer: *Regenere após uma atualização do AMS2 para pegar carros e pistas novos. As imagens existentes continuam; só as que faltam são criadas.* — regere depois de uma atualização do AMS2 para pegar os carros e as pistas novos; as imagens existentes são mantidas e só as que faltam são criadas.

Se o mod ainda não tiver alcançado o jogo, você recebe a tela **Versão do AMS2 não suportada**, que informa a versão que você tem e as versões que esta build suporta, e oferece **Verificar atualização do mod** e **Continuar mesmo assim (por sua conta e risco)**. Vá pela primeira antes da segunda.

## O que o mod escreve na pasta do seu jogo

Três coisas, e elas voltam de três jeitos diferentes.

| O quê | Onde | Quem devolve |
|---|---|---|
| Grids de IA das classes que você corre | `UserData\CustomAIDrivers` | o app quando você o fecha, **Restaurar originais** e o desinstalador |
| `dinput8.dll`, o arquivo pelo qual o jogo carrega o mod | ao lado do executável do jogo | o app quando você o fecha e o desinstalador |
| Pacotes de pinturas que você instalou pela **Skins** | `Vehicles\Textures\CustomLiveries\Overrides` | ninguém |

Antes de escrever um grid, o mod põe de lado o seu próprio arquivo daquela classe e o guarda. Um arquivo que ele nunca sobrescreveu não é dele para mexer, e fica onde está.

O `dinput8.dll` é removido quando você fecha o app, Alt+F4 incluído, e é limpo na abertura seguinte se o app tiver sido encerrado à força em vez de fechado. O Windows não apaga um arquivo que o jogo tem aberto, então, se o Automobilista 2 ainda estiver rodando, o app espera o jogo sair antes de removê-lo; se o jogo durar mais que essa espera, a próxima abertura do app faz o serviço. Se você já tinha um `dinput8.dll` seu ali, ele é movido para o lado com o mesmo nome mais `.ztobak` no fim, e volta ao lugar quando a cópia do mod sai.

## Recuperar os seus arquivos de IA originais

O botão fica na tela **Jogar**, no canto inferior esquerdo, na mesma linha da versão: **Restaurar originais**. Ele vira **Confirmar restauração** e **Cancelar**, dois cliques, porque ele sobrescreve arquivos. Passar o mouse por cima mostra a regra inteira: *O mod de carreira escreve seus próprios grids de IA em UserData\CustomAIDrivers, fazendo backup de qualquer arquivo que você já tinha. Isso restaura seus originais e remove os arquivos do mod. Feche o AMS2 antes; o mod vai reescrever os grids na próxima vez que você jogar.* — o mod de carreira escreve os grids de IA dele em UserData\CustomAIDrivers, guardando uma cópia de qualquer arquivo que você já tivesse; isto restaura os seus originais e remove os arquivos do mod; feche o AMS2 antes, e o mod vai escrever os grids dele de novo na próxima vez que você jogar.

O Automobilista 2 tem que estar fechado. Com o jogo rodando você recebe **Feche o Automobilista 2 primeiro — os arquivos dele estão em uso enquanto o jogo roda.** e nada é tocado. Se o app não conseguir determinar se o jogo está rodando, ele se recusa do mesmo jeito e mostra o erro que encontrou: fechado é o único estado em que ele age. O botão também fica apagado enquanto o app está abrindo o jogo ou ainda conectando, então deixe aquela tela se acomodar primeiro.

Quando funciona, ele responde **Done — {n} of your files restored, {n} mod files removed.** São duas contagens diferentes. Restaurados são os seus próprios arquivos postos de volta. Removidos são os grids do mod nas classes em que você nunca teve arquivo próprio. Se o primeiro número for menor do que você esperava, é assim mesmo: ele só devolve o que tirou.

A restauração vale até a próxima abertura. Apertar **Jogar** escreve os grids do mod de novo antes de o jogo iniciar, então os rivais com nome voltam e os seus arquivos vão de novo para o lado. Se você quer aquela pasta em paz para sempre, desinstale ou pare de abrir o jogo pelo app.

Se você prefere olhar com os seus próprios olhos, as cópias estão nessa mesma pasta, ao lado dos arquivos de onde saíram: o seu original mantém o nome que tinha, com `.careerbak` no fim. Procurar por essa palavra dentro da pasta encontra todos os arquivos que o mod pôs de lado. Pôr um de volta na mão é fechar o jogo, apagar a versão do mod e tirar esse pedaço do nome — o botão faz exatamente isso, com todos de uma vez.

O botão mexe naquela pasta e em mais nada. O `dinput8.dll` não faz parte disso, e sai quando você fecha o app.

As duas contagens vão para o registro, em **Ajustes** → **Suporte** → **Ver registro**, então dá para conferir depois que a operação rodou.

**Nenhuma configuração encontrada — complete primeiro o assistente de primeira execução.** quer dizer que o app não sabe onde o Automobilista 2 está instalado. Termine o assistente de boas-vindas, que é com o que o app abre quando não tem configuração, e tente de novo.

## Desinstalar

Desinstale o **Zero to Apex** pelo Windows do mesmo jeito que você desinstala qualquer coisa.

A tela de confirmação dele tem uma caixa de seleção própria, **Delete the application data** (apagar os dados do aplicativo), e ela começa desmarcada.

- Desmarcada, `%LOCALAPPDATA%\ZeroToApex` fica onde está, com as suas carreiras, perfis, ajustes e registros. Instale o app de novo depois e ele os retoma na hora.
- Marcada, essa pasta é apagada, carreiras incluídas. O app não guarda cópia em lugar nenhum. Na dúvida, copie a pasta para outro lugar antes.

Depois ele limpa a pasta do jogo, e vai conversando com você enquanto faz isso:

1. Se o Automobilista 2 estiver aberto: *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* — o Automobilista 2 está rodando e precisa ser fechado para restaurar os seus arquivos de IA e tirar o dinput8.dll da pasta do jogo; o que você tiver na pista se perde; clique em OK para fechá-lo ou em Cancel para parar a desinstalação. O Cancel interrompe a desinstalação sem mudar nada.
2. Se o fechamento não pegar: *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.* — não foi possível confirmar que o Automobilista 2 foi fechado; se ele ainda estiver rodando, o passo seguinte pode oferecer uma nova tentativa.
3. Ele restaura os arquivos de IA exatamente como o botão faz, e tira o `dinput8.dll` da pasta do jogo.
4. Se esse arquivo ainda estiver travado: *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* — o dinput8.dll pode ainda estar em uso, ou o passo de restauração não rodou; feche o Automobilista 2 e tente de novo, ou cancele e remova o arquivo na mão depois. Tente de novo quando o jogo tiver realmente saído.
5. Se qualquer outra coisa der errado: *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* — a limpeza terminou com avisos (código N); se o Automobilista 2 se comportar mal, procure um dinput8.dll esquecido na pasta do jogo. A desinstalação termina mesmo assim. Vale citar o número num relato de bug.

Os seus dados são apagados por último, depois dessa limpeza. Cancele em qualquer um dos dois primeiros avisos e a desinstalação para ali, sem nada alterado e com as suas carreiras intactas. Cancele no aviso do arquivo travado e a desinstalação segue até o fim: o arquivo fica na pasta do jogo para você apagar na mão, e um **Delete the application data** marcado leva os seus dados do mesmo jeito.

## O que a desinstalação deixa para trás

As suas pinturas. A aba **Skins** instala os pacotes dentro do próprio Automobilista 2, uma pasta por carro em `Vehicles\Textures\CustomLiveries\Overrides`, e isso é conteúdo do jogo, não conteúdo do mod: o jogo lê essas pinturas esteja este mod instalado ou não, pacotes que você pegou em outro lugar moram no mesmo lugar, e esvaziar a pasta levaria junto o trabalho de outras pessoas. Por isso o desinstalador nunca abre essa pasta. Para se livrar de uma pintura, feche o jogo, apague a pasta do carro que você não quer mais e abra o AMS2 de novo.

O seu ajuste de vídeo. Se você deixou o assistente de boas-vindas pôr o jogo em janela sem bordas com o **Corrigir para mim**, essa mudança foi para a configuração de vídeo do próprio jogo, e desinstalar não a desfaz. Uma cópia do arquivo como ele estava antes da mudança está ali do lado. Escolha o modo de janela que você quiser nas opções de vídeo do jogo.

Os seus próprios arquivos de IA, que é o objetivo do passo de restauração. Depois de uma desinstalação, aquela pasta tem o que você pôs lá e mais nada.

## Recomeçar do zero

Às vezes a resposta para um defeito que sobrevive a todo o resto é devolver o mod ao estado do
primeiro dia. A ordem importa, e há uma pegadinha nela.

1. **Copie as suas carreiras para fora antes de mais nada.** `%LOCALAPPDATA%\ZeroToApex\saves\profiles`
   é a pasta que guarda elas. Copie para outro lugar — a área de trabalho serve. Nada do que vem
   depois nesta lista pergunta antes de apagar.
2. **Desinstale pelo Windows**, não apagando pastas. É o desinstalador que restaura os seus próprios
   arquivos de IA e tira o `dinput8.dll` da pasta do jogo, e apagar na mão pula as duas coisas.
   Responda aos avisos dele; a seção acima passa por cada um.
3. **Só então apague as duas pastas que sobraram.** A pegadinha é esta: são duas, no mesmo lugar, e
   os nomes só se diferenciam pelos espaços.

   | Pasta | O que guarda |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | O aplicativo em si, onde o instalador o colocou |
   | `%LOCALAPPDATA%\ZeroToApex` | As suas carreiras, os seus ajustes, os registros e os dados baixados |

   Apague também, se encontrar, uma pasta que esteja ali desde antes da mudança de nome:
   `%LOCALAPPDATA%\AMS2Career`. As carreiras saíram de lá automaticamente, então a esta altura ela
   não guarda nada de que você precise.
4. **Instale de novo** e aponte o assistente de boas-vindas para o seu jogo, como você fez da
   primeira vez.
5. **Traga as suas carreiras de volta** com o **Importar save existente** (importar um save que você já
   tem) do assistente, ou pondo de volta no lugar a pasta que você copiou no passo 1.

Duas coisas uma reinstalação limpa não toca, porque nenhuma das duas é do mod: as pinturas que você
instalou no Automobilista 2 e o ajuste de janela sem bordas, se você deixou o assistente mudá-lo. As
duas estão na seção sobre o que a desinstalação deixa para trás, acima.

## Se algo parecer errado

- **"Desinstalei e as skins do mod continuam no jogo"** - são pinturas que você instalou dentro do Automobilista 2, não arquivos do mod, e o desinstalador deixa a pasta de pinturas do jogo em paz de propósito. Feche o jogo e apague as pastas dos carros que você não quer mais, em `Vehicles\Textures\CustomLiveries\Overrides`.
- **"O Restore originals manda fechar o AMS2 e o jogo está fechado"** - um processo esquecido ainda conta. Procure o AMS2AVX.exe no Gerenciador de Tarefas e tente de novo. Se a mensagem for um erro estranho em vez daquela linha, a própria verificação falhou e nada foi tocado, o que é proposital.
- **"Restaurei meus arquivos e os pilotos do mod voltaram para o grid"** - o **Jogar** reescreve os grids antes de cada abertura. A restauração dura até lá.
- **"A restauração devolveu menos arquivos do que existem na pasta"** - ela só devolve os arquivos que pôs de lado. Os outros nunca foram sobrescritos.
- **"Desinstalei e o jogo continua se comportando como se o mod estivesse lá"** - um `dinput8.dll` esquecido na pasta do jogo, que é exatamente o que o aviso da limpeza aponta. Apague com o jogo fechado. Se você tinha um seu, a cópia dele está ao lado, com `.ztobak` no fim; tire isso do nome para pô-lo de volta.
- **"Atualizei e um calendário ou uma categoria continua com cara de antiga"** - os dados novos entram na primeira abertura do app depois da atualização. Feche o app por completo, abra de novo e depois reinicie o AMS2 para ele reler os grids.
- **"O painel de atualização fica voltando"** - o **Mais tarde** só o esconde naquela sessão, não para sempre.
- **"Marquei o Delete the application data e quero a minha carreira de volta"** - nada guardou cópia. Se você tiver um `career.sav` de antes, o **Importar save existente** do assistente de boas-vindas traz de volta.

## Veja também

- [Instalação](PT-Installing)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Requisitos e compatibilidade](PT-Requirements-And-Compatibility)
- [Pinturas e pacotes de skins](PT-Skins-And-Liveries)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Versões e atualizações](PT-Versions-And-Updates)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Updating-And-Uninstalling) · [Español](ES-Updating-And-Uninstalling) · **Português** · [Italiano](IT-Updating-And-Uninstalling) · [Deutsch](DE-Updating-And-Uninstalling) · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
