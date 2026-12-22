# Settings

A tela atrás da engrenagem: o quão forte é a IA, o que é escrito em cada corrida, quais carreiras existem e tudo o que o app lembra sobre o seu PC.

## Como chegar lá

**Ajustes** é o ícone de engrenagem ao lado dos seus créditos, não uma aba da fileira, e só existe enquanto o app está conectado ao Automobilista 2. Antes disso há só a tela Jogar, então um controle que você não acha pode estar simplesmente uma tela atrás — veja [Conectar com o AMS2](PT-Linking-With-AMS2).

A tela é uma coluna só, longa e rolável, encabeçada por **Ajustes** com o rótulo **Dificuldade** e a linha *Sets the overall challenge* (define o desafio geral). Não há botão de salvar em lugar nenhum: cada botão grava no instante em que você o aperta.

## Os blocos, em ordem

| Bloco | O que decide | Pertence a |
|---|---|---|
| **Dificuldade** | O nível da IA das suas corridas | à carreira |
| **Agressividade da IA** | Com que força os rivais atacam e defendem | à carreira |
| **Configuração da corrida** | O que o mod escreve na Custom Race para cada corrida | à carreira |
| **Dados de corrida** | Se os resultados das corridas saem do seu PC | à carreira |
| **Preferências do app** | Foco, modo de lançamento, argumentos de inicialização, tamanho da interface, simulação, tutorial | à instalação |
| **Perfil de piloto** | Nome, sexo, nacionalidade, data de nascimento | à carreira |
| **Perfis** | As suas três carreiras | — |
| **Conteúdo e DLC** | Quais pacotes o mod trata como se você tivesse | à instalação |
| **Controle / volante** | Navegar pelo app sem mouse | à instalação |
| **Desempenho** | **Máximo de carros na pista** | à instalação |
| **Assets do jogo** | Fotos de carros e mapas de pistas | à instalação |
| **Suporte** | **Ver registro** | — |
| **Atualizações** | A sua versão e a instalação da próxima | — |
| **Conta** | A sua conexão com o Patreon | à instalação |

Tudo o que está marcado como *carreira* faz parte do save, então as suas três carreiras podem ter cada uma o seu. Tudo o que está marcado como *instalação* é compartilhado por todas e sobrevive a você apagar todas as carreiras que tiver. [Onde fica o seu save](PT-Where-Your-Save-Lives) mostra em que arquivo cada coisa cai.

Dois blocos podem sumir por completo: **Dados de corrida** e **Conteúdo e DLC** só aparecem quando o mod rodando dentro do jogo é tão novo quanto o app. Se você atualizou o app mas o AMS2 ainda está com uma versão anterior carregada, feche o jogo e abra de novo.

## Difficulty

Seis cartas — **Fácil**, **Média**, **Difícil**, **Extreme**, **Adaptive** e **Fixed** — e você escolhe uma. A carta selecionada cresce com o que precisa: **Adaptive** cria um **Manual trim** com botões de menos e mais e um link **Ver mais**, e **Fixed** cria um controle deslizante. As duas mostram o número da IA em corpo grande ao lado de um `/ 120`.

Passar o mouse sobre esse número em **Adaptive** abre **POR CATEGORIA**, uma linha por categoria. O **Ver mais** abre **Dificuldade por categoria**, um painel lateral com a trilha de 70 a 120, um cadeado em cada linha e uma chave **Bloquear todas** no topo. Escape ou um clique fora fecham.

Todo esse bloco é assunto de [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI): qual modo aterrissa onde, o que uma corrida ensina ao modo adaptativo e o que um cadeado congela e o que ele não congela.

As descrições das cartas mencionam ajudas, danos e punições. Ignore essa parte: o mod nunca as escreve, em modo nenhum. Elas ficam exatamente onde você as deixou nas opções do próprio AMS2.

## AI aggression

Cinco botões: **Auto**, **Baixa**, **Média**, **Alta** e **Máxima**, sob a linha *Com que intensidade os rivais atacam e defendem*.

O **Auto** nunca passa de **Média**, em nenhum nível da escada, e isso é de propósito: acima de **Média** o jogo troca o caráter próprio de cada rival por um valor único para o pelotão inteiro, e o grid deixa de se comportar como um grid de indivíduos. Os Superlicense Tests são a exceção, e o app diz isso — *gate qualifiers always run at maximum*, as provas de acesso sempre rodam no máximo. O raciocínio está em [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI).

## Race setup

Uma linha só, com um botão **Abrir** que toma a tela. Dentro há quatro blocos: **Auto ou Herdado** campo a campo (**Horário de início**, **Progressão do tempo**, **Tipo de largada**, **Regras de boxes**, **Dificuldade da IA**, **Treino e quali**), **Multiplicadores automáticos** para desgaste de pneus e consumo, **Safety car / Full Course Yellow** como **Ligado**, **Desligado** ou **Herdado**, e **Clima** com a sua **Origem do clima** e a grade de imagens do clima que você permite. **← SETTINGS**, no canto superior esquerdo, traz você de volta.

Tudo o que há ali dentro é [Clima e formato de corrida](PT-Weather-And-Race-Format). A linha que vale levar é a nota sob o primeiro bloco: *Vale para as corridas do calendário. A corrida de medição, os testes de contrato e os eventos especiais sempre usam a própria configuração. Herdado significa que o jogo mantém o que aquele campo tinha configurado por último no Custom Race.* — vale para corridas do calendário; a corrida de calibração, os testes de contrato e os eventos especiais sempre usam a configuração própria deles; e **Herdado** quer dizer que o jogo mantém o que quer que aquele campo tenha sido ajustado por último no Custom Race.

### Ritmo da carreira

Sob a linha **Configuração da corrida** fica o **Ritmo da carreira**: **Fácil**, **Normal** ou **Difícil**, com uma porcentagem. Você o escolhe ao criar a carreira e pode mudá-lo aqui quando quiser; vale a partir do próximo resultado.

O que ele faz está escrito ao lado: *Escala o dinheiro, o REP e o XP que você ganha. Você pode mudar isso em Configurações quando quiser; o que você já ganhou continua como está. Não muda a IA na pista: essa se ajusta sozinha ao seu ritmo.*

A REP dessa frase são os seus pontos de reputação, mostrados em **Resultados**. O número de quatro dígitos embaixo do seu nome, com o rótulo **RATING**, é outra coisa. [Glossário](PT-Glossary) explica os dois.

## Share race data

Dois botões, **Ligado** e **Desligado**, na linha **Enviar dados da corrida**: *Classe, circuito, configurações de lançamento, resultado e tempos de volta de cada corrida. Nunca seu nome nem nada sobre o seu PC.* — classe, pista, ajustes de lançamento, resultado e tempos de volta de cada corrida; nunca o seu nome nem nada sobre o seu PC.

Esta é a mesma pergunta que o app fez uma vez, antes do seu primeiro **Jogar**. Mudar aqui é mudar aquela resposta. Desligue e as corridas que estavam na fila esperando conexão são apagadas em vez de enviadas; deixe ligado e uma corrida que você rodou offline sai sozinha quando a conexão voltar.

## App preferences

Essas linhas são lembradas entre sessões e compartilhadas por todas as carreiras. **Argumentos de inicialização** permite passar os seus próprios argumentos ao AMS2 quando o app o abre, por exemplo `-vrnomirror`; valem para aberturas em tela plana, e o VR e o diálogo da Steam os ignoram.

| Linha | Opções | O que muda |
|---|---|---|
| **Troca automática de foco** | **Automático** / **Manual** | Se o AMS2 é trazido para a frente quando uma corrida começa e se o app volta quando ela termina. Em **Manual** você mesmo conduz as janelas, com os botões do canto superior direito. |
| **Aviso antes da corrida** | **Ligado** / **Desligado** | O painel âmbar de "mãos fora" que faz a contagem enquanto o mod percorre os menus do jogo. Este é o único lugar de onde trazê-lo de volta depois de marcar *Não mostrar de novo* no próprio painel. |
| **Modo de lançamento** | **Tela plana** / **SteamVR** / **Oculus VR** / **Escolher no Steam** | Como o **Jogar** abre o jogo. As duas opções de VR estão marcadas como **Experimental**. Só vale quando é o app que abre o AMS2; se o jogo já estiver rodando, o **Jogar** apenas se conecta a ele. |
| **Tamanho da interface** | 90% / 100% / 110% / 125% / 150% | Aproxima o conteúdo dentro da mesma janela. Vale na hora. Ctrl + e Ctrl - fazem o mesmo, e Ctrl 0 volta para 100%. |
| **Simulação de corrida (debug)** | **Ligado** / **Desligado** | Veja abaixo. |
| **Tutorial da interface** | **Mostrar novamente** | Reproduz do zero todos os balões guiados, em todas as telas. Eles são lembrados por instalação, então uma carreira nova não os repete por si só. |

**SteamVR** e **Oculus VR** não são dois nomes para a mesma coisa: um abre o modo OpenVR do jogo e o outro o modo nativo Meta/Oculus, e qual serve para você depende de como o seu headset se conecta. O **Escolher no Steam** abre o seletor de lançamento da própria Steam, a única via para a entrada OpenXR do jogo. O painel dentro do headset, o tamanho dele, a distância e a tecla de confirmação não estão aqui — moram ao lado do botão **Jogar**. Veja [Jogando em VR](PT-Playing-In-VR).

### Race simulation (debug)

É esta a chave por trás de resultados que você não dirigiu.

Com ela ligada, apertar **Corridas** não abre nada no jogo. O mod inventa o resultado em poucos segundos — quase sempre uma vitória ou um pódio, de vez em quando meio do pelotão, o fundo ou um abandono — e o acerta pelo caminho normal, então o dinheiro, o REP, o XP, os pontos de campeonato, a classificação e a entrada em **Tempos** são todos escritos na sua carreira exatamente como uma corrida de verdade escreveria. A descrição da própria linha diz isso: *the race is not launched in the game: the mod fabricates the result in a few seconds (almost always a podium, it can fail) so you can test career progress.* — a corrida não é aberta no jogo; o mod fabrica o resultado em poucos segundos (quase sempre um pódio, e pode dar errado) para você testar o progresso da carreira.

Três coisas na tela dizem que ela está ligada, e estão ali justamente para ninguém jogar uma temporada inteira sem perceber:

- A própria linha fica âmbar, título incluído.
- Um selo âmbar **SIM** fica na barra do topo, à esquerda dos seus créditos, em todas as telas.
- A tela de espera depois do lançamento diz **Simulando corrida…** — *O modo de simulação está ativo: não é preciso pilotar. O resultado será gerado em poucos segundos.*, o modo de simulação está ligado, não é preciso dirigir e o resultado vem em poucos segundos — em vez da mensagem de sempre, e o app não sai da frente para o jogo tomar a tela.

Ela existe para testar o progresso de carreira sem gastar uma hora por corrida. Vem desligada, e é a mesma chave do botão **Race simulation: ON / OFF** da tela de Play — desligar uma desliga a outra. O app lembra a escolha e a empurra para o jogo toda vez que se conecta, que é por que uma carreira em que você a ligou semanas atrás continua simulando hoje.

Desligá-la impede que a próxima corrida seja inventada. Ela não volta atrás para remover as que já foram acertadas: essas ficam no save como qualquer outro resultado, e o campeonato em torno delas também se moveu. Se você quer uma corrida limpa, comece um perfil novo.

## Driver profile

Uma linha e um botão **Editar ficha**, que abre a mesma ficha que você preencheu ao criar o piloto: nome, sexo, nacionalidade e data de nascimento. O campo de nacionalidade é uma busca que aceita o código do país ou o nome em inglês ou em espanhol.

Editar não é destrutivo — *Your credits, calendar and career progress are untouched.*, os seus créditos, o calendário e o progresso da carreira ficam intocados. Um nome que já pertence a um piloto do grid é recusado, com **Esse nome já é de um piloto no grid. Escolha outro.** Veja [Criar o seu piloto](PT-Creating-Your-Driver).

## Profiles

As suas carreiras, até três, com a nota *Várias carreiras ao mesmo tempo: cada perfil guarda seu próprio save* — várias carreiras ao mesmo tempo, cada perfil com o seu próprio save.

Cada linha é uma carreira. A que você está jogando traz um ponto e **Ativo** e não tem botões; as outras oferecem **Trocar** e **Excluir**. Apagar exige dois toques: o primeiro deixa o botão vermelho e o muda para **Excluir para sempre?**, e só o segundo apaga de fato. Deixe alguns segundos e ele se desarma sozinho, e armar outra linha desarma a primeira. Não há como desfazer.

A linha tracejada no fim cria uma carreira: um nome, depois **Carreira** ou **Sandbox**, depois **Criar**.

- **Carreira** — *Carreira normal: você começa como novato, com o tutorial completo.*, a carreira comum: você começa como estreante, com toda a introdução.
- **Sandbox** — *Sandbox: tudo desbloqueado desde o início, mais 10.000.000 CR. Sem corrida de medição.*, tudo destravado desde o começo mais 10.000.000 CR, e sem corrida de calibração. Uma carreira sandbox leva o selo **SANDBOX** na linha dela pelo resto da vida.

Com três carreiras, o botão **Criar** fica esmaecido e a linha embaixo dele fica âmbar: **Max 3 profiles — delete one to add another.**

Trocar de perfil ou criar um reescreve os grids de IA, então aparece um aviso âmbar **Reiniciar o AMS2**: *Os grids foram regenerados para este perfil. Reinicie o AMS2 para aplicá-los.* — os grids foram gerados de novo para este perfil; reinicie o AMS2 para aplicá-los. Os grids que estão em pista são os que o jogo leu quando iniciou, então até você reiniciá-lo estará correndo contra os rivais da carreira anterior. O **Entendi** dispensa o aviso. Apagar uma carreira não faz o aviso aparecer: nada mudou no grid em que você está correndo.

## Content & DLC

Uma linha com um botão **Gerenciar** que abre uma lista de todos os pacotes do AMS2, cada um marcado como **Pacote de pistas**, **Pacote de carros** ou **Carros e pistas**, e cada um com três botões: **Auto**, **Ligado** e **Desligado**.

O **Auto** segue o que o mod encontra na sua instalação, e a linha sob o nome do pacote diz no que isso deu — **Detectado** ou **Não detectado**, e depois **ativado pela detecção** ou **desativado pela detecção**. **Ligado** e **Desligado** são decisão sua e ficam de pé através de atualizações do jogo e novas detecções.

Deixar um pacote em **Não** faz o mod inteiro se comportar como se você não o tivesse: os carros dele param de aparecer nos grids, as categorias dele travam e as rodadas nas pistas dele são movidas para um circuito substituto. É para isso que serve — conferir o que um amigo sem aquele pacote vê, ou forçar uma substituição que você prefere. [DLC e conteúdo que falta](PT-DLC-And-Missing-Content) cobre como essas substituições aparecem a partir do calendário.

Um pacote que a sua conta Steam não tem carrega um **Não está na sua conta Steam** âmbar, e o botão **Sim** dele não pode ser apertado: o mod não vai correr conteúdo que a conta não comprou. **Não** e **Auto** continuam funcionando nele.

Se o mod ainda não leu os catálogos do jogo, uma linha âmbar diz isso: **Esperando o catálogo do jogo — abra o AMS2 uma vez para detectar seu conteúdo.** A posse leva alguns segundos para assentar depois que o jogo inicia, então se a lista parecer errada logo após o lançamento, feche-a e aperte **Gerenciar** de novo — ela relê a cada vez que você a abre.

## Controller / wheel

O subtítulo é o resumo: *Navegue pelo app com o D-pad ou o analógico; A para selecionar, B para voltar, LB/RB trocam de aba.* — navegue pelo app com o direcional ou o analógico; A seleciona, B volta, LB/RB trocam de aba.

**Dispositivos detectados** lista o que o app de fato enxerga, uma linha por dispositivo, com a contagem de botões e eixos e o rótulo ao vivo do que você estiver apertando naquele instante — **Button 3**, **Axis 9 (-0.71)**. Essa coluna ao vivo é o diagnóstico: se ela se mexe, o dispositivo está chegando ao app.

Uma lista vazia não quer dizer que o seu controle está quebrado, e o app diz isso: *Ainda não foi detectado nenhum dispositivo. Aperte um botão do seu controle ou volante com esta janela em primeiro plano: o navegador não revela um dispositivo até você fazer isso.* — nenhum dispositivo detectado ainda; aperte um botão do controle ou do volante com esta janela à frente, porque o navegador não revela um dispositivo antes disso. O contador no canto superior direito do bloco diz **Sem controle** até então, e **Controle conectado** depois.

O **Navegação por controle** **Ativado** / **Desativado** habilita a navegação por foco. Ligue e selecione um dispositivo na lista, e oito ações reconfiguráveis aparecem embaixo: **Cima**, **Baixo**, **Esquerda**, **Direita**, **Selecionar / confirmar**, **Voltar**, **Aba anterior** e **Próxima aba**. Aperte uma e ela mostra **Aperte um botão…** até você apertar algo naquele dispositivo; aperte a mesma linha de novo para cancelar. O direcional de um volante chega como eixo e é aceito.

Cada dispositivo guarda os próprios comandos e todos funcionam ao mesmo tempo, então um volante e um controle no mesmo PC não brigam por quem está ativo. Um dispositivo com comandos próprios é marcado como **personalizado** na lista, e o **Restaurar padrão** só reinicia o que você tiver selecionado.

O teclado é separado e está sempre ligado, com chave ou sem ela: as setas movem o foco, Enter ativa, Escape volta, e Q e E trocam de aba. As abas de propósito não são alcançáveis pelas setas. Veja [Navegando sem mouse](PT-Navigating-Without-A-Mouse).

## Performance

Um ajuste só: **Máximo de carros na pista**, com **Sem limite**, **32**, **24**, **20** e **16**.

*Grids maiores são reduzidos a esse número. Os menores ficam como estão, e um fim de semana multiclasse divide o limite entre suas classes.* — grids maiores são aparados até esse número; os menores ficam como estão, e um fim de semana multiclasse reparte o limite entre as classes. É um ajuste sobre o seu PC, não sobre uma carreira, então as três carreiras o compartilham.

Ele não vale no ar. As letras miúdas dizem **Aplica-se na próxima vez que você iniciar o jogo**, e no instante em que você o muda a linha fica âmbar e explica a armadilha: **Novo limite salvo. O AMS2 lê isso ao iniciar — se o jogo já estiver aberto agora, reinicie para correr com esse limite.** Como o grid é completado até esse número é assunto de [Rivais e grids](PT-Rivals-And-Grids).

## Game assets

As fotos de carro e os mapas de pista que o app mostra são gerados a partir da sua própria instalação do AMS2 na primeira execução. O **Regenerar** roda isso de novo: *Regenere após uma atualização do AMS2 para pegar carros e pistas novos. As imagens existentes continuam; só as que faltam são criadas.* — gere de novo depois de uma atualização do AMS2 para pegar carros e pistas novos; as imagens existentes são mantidas e só as que faltam são criadas.

**Faça isso depois de atualizar para o AMS2 1.7.0.** Sem isso as fotos dos carros e pistas novos não aparecem. Quando as fotos e os dados do jogo vêm de uma versão mais antiga do AMS2, um aviso fixo com um botão **Regenerar** aparece no Início e em **Ajustes**.

Ele informa **Generating… 12/340** enquanto trabalha e termina com uma contagem de imagens novas, de falhas e das que já existiam. Duas falhas se explicam sozinhas em vez de imprimir um código de erro: o passo de extração precisa do .NET Runtime de 64 bits e diz onde consegui-lo se ele faltar, e ele avisa que é preciso reinstalar se a ferramenta de extração que vem com o app foi danificada ou colocada em quarentena por um antivírus.

## Support

**Registro de atividade**, e um botão **Ver registro** que abre `%LOCALAPPDATA%\ZeroToApex\logs` no Explorer. Essa pasta guarda os arquivos que devem ser anexados quando você reporta um problema: corridas, compras, mudanças de dificuldade, ações do app e o caminho exato de qualquer imagem que não tenha carregado.

O botão abre a pasta mesmo que ainda nada tenha sido escrito nela. O mesmo botão **Ver registro** está na tela **Jogar**, para quando o AMS2 não conecta e **Ajustes** não pode ser aberto. [Reportando um bug](PT-Reporting-A-Bug) diz qual arquivo é qual e o que enviar.

## Updates

**Current version:** com o número da sua versão, e um botão que muda conforme o estado.

| O que a linha diz | O que o botão é |
|---|---|
| **Verificando…** | **Buscar atualizações**, desativado |
| **Você está atualizado** | **Buscar atualizações** |
| **Version 0.8.3 available** | **Instalar agora** |
| **Downloading… 47%** | **Buscar atualizações**, desativado |
| **Reiniciando para aplicar a atualização…** | **Buscar atualizações**, desativado |
| **Update error:** com o motivo | **Buscar atualizações** |

Quando há atualização disponível, um resumo **Novidades** abre embaixo, com um título por mudança e um contador de mudanças; o **Ver os detalhes** expande o parágrafo por trás de cada título e o **Só os títulos** os fecha de novo. É o mesmo resumo que o app mostra ao iniciar. O **Instalar agora** baixa e reinicia o app para aplicar. Veja [Atualizar e desinstalar](PT-Updating-And-Uninstalling).

## Account

Se o seu Patreon está vinculado, e o botão para mudar isso. A linha mostra um entre **Não conectado**, **Aguardando o Patreon no seu navegador…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Sessão expirada — reconectar**, ou **Account error:** com o motivo em vermelho.

O **Conectar Patreon** abre o Patreon no seu navegador e a linha passa a esperar, com **Cancelar** ao lado. Uma vez conectado, o botão vira **Desconectar**. O vínculo é mantido entre aberturas, então isso é perguntado uma vez, não toda vez que você abre o app.

Se você é apoiador de um nível superior, a 0.8.3 o reconhece: **Desconectar** e conecte de novo para atualizar o nível. O nível é o que decide se um evento especial de apoiador é jogável ou só um teaser travado, e conectar ou desconectar o destrava ou retrava na hora, sem reiniciar o app. Uma sessão que expira te devolve a **Free** sozinha, e o evento trava junto. Veja [Eventos especiais](PT-Special-Events).

## O que não está em Settings

- **O idioma da interface.** É o botão de bandeira na barra superior, com treze idiomas. Veja [Ajudando com o seu idioma](PT-Helping-With-Your-Language).
- **O painel do headset** — se aparece, o tamanho, a distância e qual tecla clica. Ficam ao lado do botão **Jogar**, porque é o momento em que valem.
- **A duração da corrida.** É escolhida por corrida, na tela de pré-corrida.
- **Assistências, danos e punições.** O mod nunca os escreve, em nenhum modo de dificuldade. Ficam onde você os pôs nas opções do próprio AMS2.
- **Low RAM** e **Restaurar originais**, o botão que devolve os seus arquivos de pilotos de IA. Os dois estão na tela Jogar.

## Se algo parecer errado

- **"Ganho tudo sem pilotar e os resultados parecem falsos"** - **Simulação de corrida (debug)** está ligada. Procure o selo âmbar **SIM** na barra superior, ao lado dos créditos; a chave fica em **Ajustes** → **Preferências do app**, com uma cópia na tela Jogar. Desligue e a próxima corrida vai de verdade para o jogo. Os resultados inventados que já estão no save ficam.
- **"Toda corrida é pódio e nunca toco no volante"** - a mesma chave. A tela de espera diz **Simulando corrida…** em vez de pedir que você pilote; é o indício antes mesmo de o resultado chegar.
- **"Não acho Ajustes de jeito nenhum"** - as abas só aparecem depois de o app se conectar ao AMS2. Até lá há só a tela Jogar.
- **"Dados de corrida e Conteúdo e DLC não estão na tela"** - o mod carregado no jogo é mais antigo que o app. Feche o AMS2 e abra de novo por **Jogar**.
- **"Meu controle diz No controller mas funciona no jogo"** - aperte um botão nele com a janela do app na frente. Nada aparece em **Dispositivos detectados** até você fazer isso.
- **"As oito linhas de botões não aparecem"** - **Navegação por controle** precisa estar em **Ativado** e um dispositivo precisa estar selecionado em **Dispositivos detectados**: as linhas são do dispositivo selecionado.
- **"Remapeei os botões e o outro volante perdeu a configuração"** - não perdeu. Os mapeamentos são por dispositivo, e **Restaurar padrão** só mexe no selecionado na lista.
- **"Ajustei Máximo de carros na pista e o grid é do mesmo tamanho"** - vale na próxima abertura. Se o AMS2 já estava aberto quando você mudou, feche e reabra o jogo.
- **"Um DLC que tenho mostra Not detected"** - veja se está em **Auto**, **Sim** ou **Não**. Em **Auto** a linha sob o pacote diz o que a detecção concluiu; ponha **Sim** para sobrepor, e a escolha sobrevive às atualizações do jogo.
- **"O botão Ligado de um pacote não faz nada"** - a linha diz **Não está na sua conta Steam**. O mod não libera conteúdo que a conta não tem; **Não** e **Auto** continuam funcionando.
- **"Quero mudar o Ritmo da carreira"** - mude aqui. Vale a partir do próximo resultado.
- **"Troquei de perfil e os rivais na pista estão errados"** - reinicie o AMS2. A faixa âmbar **Reiniciar o AMS2** em **Perfis** está dizendo exatamente isso: o jogo leu os grids quando iniciou.
- **"Apaguei uma carreira sem querer"** - são precisos dois toques e não há desfazer. Só uma cópia da pasta que você mesmo tenha feito a traz de volta.
- **"Regenerar as imagens falha na hora"** - leia a mensagem. A falta do .NET Runtime de 64 bits e uma ferramenta de extração danificada dizem isso e o que fazer; qualquer outra coisa vai para o log.

## Veja também

- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [DLC e conteúdo que falta](PT-DLC-And-Missing-Content)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Navegando sem mouse](PT-Navigating-Without-A-Mouse)
- [Jogando em VR](PT-Playing-In-VR)
- [Eventos especiais](PT-Special-Events)
- [Atualizar e desinstalar](PT-Updating-And-Uninstalling)
- [Reportando um bug](PT-Reporting-A-Bug)
- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Settings) · [Español](ES-Settings) · **Português** · [Italiano](IT-Settings) · [Deutsch](DE-Settings) · [Français](FR-Settings) · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
