# Dificuldade e IA adaptativa

O nível de IA com que cada corrida vai para a pista: de onde sai esse número, o que o move sozinho e como retomar o controle dele.

## Um número só, entre 70 e 120

Esta página inteira fala de um único valor: a força da IA que o mod escreve na sua corrida. Vai de 70 a 120 — é a escala da barra de calibração e a mesma escala em que está desenhada cada linha de **Dificuldade por categoria**, o painel que abre a dificuldade categoria por categoria. Fora desse intervalo o mod nunca escreve nada.

Quem decide como esse número é escolhido é você, em **Ajustes** → **Dificuldade**. O subtítulo do bloco diz que ele define o nível de desafio geral, e dentro dele há seis cartões: **Fácil**, **Média**, **Difícil**, **Extreme**, **Adaptive** e **Fixed**.

Com que número uma corrida saiu de verdade você sempre pode conferir, sem precisar acreditar em nenhuma linha desta página. Enquanto o mod prepara a corrida, o painel que ele desenha por cima do jogo mostra **Dificuldade da IA** com o valor e, logo depois, a agressividade como `agr`. E **Ajustes** → **Suporte** → **Registro de atividade** → **Ver registro** abre a pasta onde ficam os registros: toda mudança de dificuldade está anotada ali, com a categoria, o número de antes e o número de depois.

## Os seis modos

| Cartão | Quem fixa o número | Onde ele cai |
|---|---|---|
| **Fácil** | O nível da série em que você entra | de 70 a 80 |
| **Média** | O nível da série em que você entra | de 80 a 90 |
| **Difícil** | O nível da série em que você entra | de 90 a 100 |
| **Extreme** | O nível da série em que você entra | de 100 a 120 |
| **Adaptive** | O seu próprio ritmo, guardado por categoria | de 70 a 120 |
| **Fixed** | Você | de 70 a 120 |

Os quatro presets são uma rampa dentro da própria faixa. Uma série de nível 1 pega o fundo da faixa, uma de nível 7 pega o topo, e os níveis do meio se distribuem por igual. O nível que conta é o da série, não o seu: é o **TIER N** impresso em cada série no **Paddock** e são os níveis de **L1** a **L7** da **Árvore**. O ano do calendário não entra nessa conta, então um preset não fica mais duro porque uma temporada terminou. Ele fica mais duro quando você corre mais acima na escada.

Isso também explica o piso em que muita gente esbarra. O **Média** começa em 80 e não desce dali, porque 80 é o fundo da faixa dele. O preset que anda abaixo de 80 é o **Fácil**. **Adaptive** e **Fixed** chegam aos 70.

**Fixed** é o modo que ignora todo o resto. Selecione-o e o cartão abre uma barra, que começa em 90: o valor em que você deixar é o valor com que toda corrida roda — o mesmo número numa monomarca de estreantes e num protótipo oficial, quaisquer que sejam os seus resultados.

Uma coisa que os cartões prometem demais. As descrições dos presets falam de ajudas, danos e punições — de um lado a IA mansa, com todas as ajudas e sem danos; do outro a IA no máximo, sem ajudas, com danos completos e punições rígidas. O modo só escreve o número da IA. Ajudas, danos e punições ficam exatamente onde você as deixou nas opções do próprio AMS2, em qualquer um dos modos.

## Dificuldade adaptativa

**Adaptive** é o modo em que um perfil novo fica depois da corrida de calibração, e é o único que aprende.

### Não é um número só, é um por categoria

O número grande do cartão **Adaptive** é o seu nível: a média das categorias em que você realmente correu, um voto por categoria, mais o seu **Manual trim** (o ajuste manual). O próprio cartão avisa isso.

O número com que uma corrida roda é o número daquela categoria, mais o mesmo ajuste. Por isso os dois valores quase nunca são iguais, e essa é a razão mais comum de o app e o jogo parecerem discordar.

Passe o mouse pelo número grande e desce **POR CATEGORIA**, com uma linha por categoria: o número dela, a distância até o seu nível e em quantas corridas ela se apoia. **Ver mais** abre **Dificuldade por categoria**, o painel completo, com cada categoria desenhada na mesma escala de 70 a 120 e uma marca no seu nível, para você ver de relance quais estão altas e quais estão baixas.

Uma categoria em que você nunca correu não tem número próprio: ela pega emprestado o seu nível. Na janelinha **POR CATEGORIA**, no lugar da contagem de corridas, a linha dela diz que o valor vem da comunidade e que você ainda não correu ali; em **Dificuldade por categoria** ela aparece marcada como **SEMEADA** e o número dela vem com um `≈`. Corra ali uma vez e ela passa a ter o número dela.

Uma categoria que você corre pela primeira vez parte do seu número habitual mais a maior parte do que outros jogadores precisaram nas primeiras corridas ali, medido a partir de dados de corrida compartilhados. TSI Cup e kart começam 8 pontos acima, Copa Uno 1 acima e os carros TC60S 3 ou 4 abaixo. A sua primeira temporada busca te manter correndo em segundo ou terceiro, perto o bastante para vencer algumas, e nas três primeiras corridas de cada categoria o ajuste é mais rápido, até 16 pontos por corrida em qualquer direção. Da quarta corrida em diante, e a partir da segunda temporada, ele se move até 8 pontos por corrida, e uma corrida atípica só muda o número se você aceitar a oferta.

### O que uma corrida ensina

Só tempo de volta. A referência é a IA que briga pelo pódio na sua própria classe, e o sinal é a distância entre a sua melhor volta e a deles. Onde você terminou, quantos pontos marcou e quanto ganhou não entram na conta.

Uma corrida não ensina nada quando qualquer uma destas coisas é verdade:

- Você não terminou. Abandonar não diz nada sobre ritmo.
- Você não marcou volta válida.
- Menos de três rivais da sua própria classe marcaram volta. Numa corrida multiclasse só a sua classe conta.
- Foi um teste, um **TESTE DE SUPERLICENÇA** ou a corrida de calibração.

- A **Dificuldade da IA** estava em **Herdado** em **Ajustes** → **Configuração da corrida**, então o mod não sabe em que nível a corrida rodou.
- Você não está em **Adaptive**. Presets e **Fixed** congelam todas as categorias onde estão.

Uma corrida na chuva move o número como uma seca, e o número desce tão rápido quanto sobe.

O registro anota qual dos motivos foi. Categoria travada não está nessa lista: a corrida conta e a sua volta é medida do mesmo jeito, só o número é que não sai do lugar.

Uma corrida sozinha também não vira uma categoria do avesso. Cada uma decide olhando as corridas recentes, e não só o último resultado, então uma tarde ruim numa pista que você não conhece acaba voto vencido. A exceção é uma corrida claramente perdida: quando a diferença foi grande, a correção entra direto, sem esperar mais dois fins de semana para confirmar.

### Manual trim

O **Manual trim** fica dentro do cartão **Adaptive** quando o cartão está selecionado: botões de menos e mais ao redor de um número com sinal, de -10 a +10. Ele se aplica por cima de todas as categorias e é um deslocamento deliberado, não uma correção — o mod sabe que você pediu e não tenta desaprendê-lo.

Use quando o modo acertou o número e mesmo assim você quer correr acima ou abaixo dele.

### Travas

**Ver mais** → **Dificuldade por categoria** tem um cadeado em cada linha e uma chave **Bloquear todas** no alto.

Uma categoria travada para de se mexer. As corridas dela continuam contando para todo o resto — dinheiro, XP, o campeonato, o seu rating — e o cadeado não congela o **Manual trim**, que segue valendo por cima. O painel diz isso no rodapé: a trava congela o que o modo aprende; as suas corridas continuam contando, o ajuste manual continua valendo e a categoria continua entrando na conta do seu nível.

Uma categoria **SEMEADA** não pode ser travada sozinha, e o cadeado dela aparece apagado com o motivo: ela não tem número próprio para congelar, já que ainda está seguindo o seu nível. O **Bloquear todas** cobre ela também, e com o **Bloquear todas** ligado uma categoria que você experimenta pela primeira vez começa no seu nível e fica lá.

## Depois da corrida

A tela de resultados (**Resultados**) tem dois cartões sobre dificuldade, e eles fazem coisas diferentes.

**Como foi a corrida** pergunta como estava o ritmo da IA naquela corrida, numa escala de cinco passos que vai de **Fácil demais** a **Difícil demais**, com motivos opcionais embaixo: andavam em pelotão fechado; estavam espalhados, sem briga; dirigiam feito robôs; todo mundo parou na mesma volta; nunca defendem nem ultrapassam; a largada e a primeira volta; o ritmo deles na chuva; foi o meu carro ou o meu dia, não eles. Marcar a escala já é a resposta; o botão **Enviar** só confirma que ela ficou salva.

O efeito disso no seu jogo é pequeno de propósito. Só os dois extremos contam, só quando você dá a mesma resposta duas vezes seguidas na mesma categoria, e aí a categoria anda um único ponto. Qualquer coisa no meio não muda nada localmente, e uma categoria em que você ainda não correu não tem número próprio para empurrar — ali a resposta só viaja. Em preset ou no **Fixed** a resposta não move nada, e o cartão diz para onde ela vai: ou sai junto com esta corrida quando você deixar a tela, ou, com o compartilhamento desligado, fica na sua máquina e só ajusta o seu próprio jogo.

**Diferença incomum** é o cartão objetivo, e só aparece quando a diferença foi grande demais para ser levada a sério. Ele diz que você andou X% mais rápido que a IA que brigava pelo pódio, que é diferença grande demais para tomar ao pé da letra e que pode ser a pista ou a classe, não o seu nível — e oferece o nível que aplicaria se acreditasse na corrida: **Set it to 96** (fixar em 96) contra **Foi só dessa vez** (foi um caso isolado). Funciona também ao contrário: quando quem andou mais rápido foi a IA, o cartão abre dizendo que a IA que brigava pelo pódio andou X% mais rápido que você.

Leia a linha embaixo dele antes de fechar a tela. Quando ela avisa que, se você não responder, esta corrida não vai contar para a dificuldade adaptativa, é porque o mod não aplicou nada e está esperando por você: recusar, ignorar ou fechar o jogo deixam a categoria exatamente onde ela estava. Isso é de propósito, porque a causa habitual de uma diferença absurda é um carro quebrado ou um pneu destruído, e não uma dificuldade errada — e uma batida não deveria custar vários fins de semana limpos de subida.

A oferta nunca é armada para uma categoria travada.

## Agressividade e erros

São ajustes separados, e nenhum dos dois é o número da dificuldade.

**Agressividade da IA**, dentro do bloco **Dificuldade** em **Ajustes**, tem cinco botões: **Auto**, **Baixa**, **Média**, **Alta** e **Máxima**. O **Auto** cai em **Média** em qualquer degrau da escada, e isso não é descuido.

Vale entender o motivo antes de partir para o **Alta**. Cada rival do seu grid carrega a agressividade dele, vinda do perfil dele: uns defendem com unhas e dentes, outros abrem. A barra global de agressividade do AMS2 não soma nada a esses valores, ela sobrescreve. No **Máxima** todo mundo do grid fica cravado na agressividade máxima; no **Alta** todos são espremidos numa faixa estreita perto do topo; e só do **Média** para baixo cada rival mantém o caráter que recebeu. Aumente e você tem um pelotão de atacantes idênticos.

Ou seja, o **Baixa** não desliga o contato. Ele baixa o quanto o pelotão inteiro ataca e defende; o rival que foi escrito agressivo continua sendo o carro mais agressivo da pista. E uma corrida ignora o ajuste por completo: o **TESTE DE SUPERLICENÇA** roda sempre com agressividade máxima, com a IA em 120 e com os erros da IA do jogo desligados, porque ele foi feito para ser difícil de vencer.

Os erros não são seus para ajustar enquanto **Dificuldade da IA** estiver em **Auto**. O mod escreve o ajuste de erros da IA do próprio AMS2 a cada corrida: no máximo nas séries até o nível 4, um degrau abaixo do nível 5 para cima. Os rivais travam roda, saem largo e jogam posições fora com mais frequência nas categorias de base do que na elite, e é em parte isso que faz a base da escada parecer a base da escada. Se você prefere manter o seu valor, ponha **Dificuldade da IA** em **Herdado** em **Ajustes** → **Configuração da corrida** — mas isso entrega o bloco inteiro, dificuldade incluída, e aí a categoria não aprende nada.

Há um número por categoria, chuva incluída. Na chuva você corre no número da categoria, e a diferença entre pilotos vem da habilidade de cada um na chuva; na chuva forte, TSI Cup e kart levam em conta o quanto a IA pilota diferente ali.

## Quanto vale a dificuldade

O nível em que você corre não é ponto de graça. Cada rival vale mais rating quando a IA está alta, então a mesma vitória paga uma subida maior, e a reputação que uma chegada na zona de pontos paga também acompanha o nível da IA. Prêmio em dinheiro e XP não se mexem com isso: esses seguem a série, o pelotão e onde você terminou.

Esse rating é o número no canto superior direito do app, embaixo do seu nome, com o rótulo **RATING**. Os pontos de reputação são um número à parte, no cartão **REP** de **Resultados**.

## Corridas que nunca usam o seu número

| Corrida | Em que nível a IA roda |
|---|---|
| A corrida de calibração | O nível que você deixou no controle deslizante na tela do manager |
| Um teste | O número que uma corrida daquela série teria, pelo seu modo de dificuldade e o nível próprio da classe |
| **TESTE DE SUPERLICENÇA** | 120, agressividade máxima, erros da IA desligados |
| Qualquer coisa com a **Dificuldade da IA** em **Herdado** | O que o seu Custom Race estava configurado da última vez |

Nenhum dos quatro ensina nada às suas categorias. Na dificuldade adaptativa os testes estão um pouco mais difíceis desde a 0.8.3: bater quatro rivais pede mais ou menos o ritmo de brigar na frente de um grid cheio. Com dificuldade fixa o seu número é respeitado.

## Se alguma coisa parecer errada

- **"A primeira temporada é fácil demais, mesmo com a IA em 120"** - confira em que nível a corrida realmente saiu, no painel de configuração que o mod desenha sobre o jogo: ele lista **Dificuldade da IA**. Se você digitou 120 nos menus do próprio AMS2, o mod sobrescreveu na largada, que é para isso que ele serve. Num preset o número vem do nível da série, então uma série de nível 1 recebe o piso da faixa — 100 no **Extreme**, não 120. **Fixed** é o modo que roda exatamente o que você digita, em todo lugar.
- **"Ela sobe depois da primeira temporada?"** - não. Nada na virada do ano mexe nisso. Um preset sobe quando você corre séries de nível mais alto, e o **Adaptive** sobe quando você vira mais rápido que a referência de pódio numa categoria.
- **"Os rivais no meu arquivo de Custom AI Drivers estão em 0.3 — é isso a dificuldade?"** - não. O número de cada rival ali é a fração dele do nível da IA, não um nível próprio: a ponta do pelotão fica perto do topo da faixa e a cauda abaixo, e essa dispersão é o que faz um grid de novatos se esticar e um profissional chegar colado. Subir o nível da IA move o pelotão inteiro; não muda esses números.
- **"O número adaptativo no app não é o que vi no jogo"** - o número grande no cartão é o seu nível, a média das suas categorias, mais o trim. A corrida roda no número próprio da categoria mais o mesmo trim. Passe o mouse por cima, leia **POR CATEGORIA** e compare a linha da categoria que você correu.
- **"Por que não desce abaixo de 80?"** - se você está em **Média**, 80 é o piso da faixa de propósito; **Fácil** é o preset que vai de 70 a 80. Em **Adaptive** ele pode chegar a 70, mas o número grande é uma média, então uma categoria descendo quase não o move — leia as linhas. E confira se está aprendendo: uma categoria não aprende nada de uma corrida que você abandonou, de uma com menos de três rivais na sua classe, enquanto está travada, ou enquanto a **Dificuldade da IA** está em **Herdado**.
- **"Escolhi Fácil ao criar o perfil e a IA não é diferente"** - aquilo era o **Ritmo da carreira**, não a dificuldade. Ele escala o dinheiro, a REP e o XP que você ganha em um quarto para mais ou para menos, e não muda a IA na pista. Você pode mudá-lo em **Ajustes**; a IA é definida pelo bloco **Dificuldade**.
- **"A agressividade está em Baixa e eles continuam mergulhando em cima de mim"** - **Baixa** abaixa o pelotão todo, não desarma os rivais agressivos, que mantêm o próprio caráter. Confira se a corrida não era um **TESTE DE SUPERLICENÇA**, que sempre roda com agressividade máxima, seja qual for o seu ajuste.
- **"Coloquei os erros da IA em baixo no jogo e voltou diferente"** - o mod escreve essa configuração por corrida enquanto a **Dificuldade da IA** está em **Auto**: o máximo até o nível 4, um degrau abaixo acima dele. **Herdado** a devolve para você, junto com a dificuldade.
- **"Uma categoria mostra um número em que nunca corri"** - procure **SEMEADA** e *da comunidade · ainda sem corrida* na linha. Ela está seguindo o seu nível, mais uma correção se a categoria tiver uma. A sua primeira corrida nela substitui as duas.
- **"A dificuldade da categoria não se moveu depois de uma corrida"** - abra **Ajustes** → **Suporte** → **Ver registro** e leia os arquivos da pasta que ele abre. Uma corrida ignorada registra por que foi ignorada, e uma que ensinou algo registra o número antes e o número depois.
- **"Respondi Fácil demais e nada aconteceu"** - são necessárias duas respostas extremas iguais seguidas na mesma categoria. Não faz nada fora do **Adaptive**, nada numa categoria que você ainda não correu e nada numa travada.
- **"Recebi o cartão Diferença incomum, ignorei, e a dificuldade ficou parada"** - é o resultado previsto. Quando o cartão avisa que a corrida não vai contar se você não responder, nada foi aplicado, e o único botão que muda algo é **Set it to**.
- **"Travei uma categoria e o meu nível mudou mesmo assim"** - a trava congela o número daquela categoria. Ele ainda entra na média, o seu trim ainda se aplica por cima e as outras categorias continuam aprendendo.

## Veja também

- [Settings](PT-Settings)
- [A corrida de calibração](PT-The-Calibration-Race)
- [Rivais e grids](PT-Rivals-And-Grids)
- [Como ler os seus resultados](PT-Reading-Your-Results)
- [Superlicenças](PT-Superlicenses)
- [Testes de avaliação](PT-Tryouts)
- [Criar o seu piloto](PT-Creating-Your-Driver)
- [Clima e formato de corrida](PT-Weather-And-Race-Format)
- [Glossário](PT-Glossary)
- [Resolvendo problemas](PT-Troubleshooting)

---

[English](Difficulty-And-Adaptive-AI) · [Español](ES-Difficulty-And-Adaptive-AI) · **Português** · [Italiano](IT-Difficulty-And-Adaptive-AI) · [Deutsch](DE-Difficulty-And-Adaptive-AI) · [Français](FR-Difficulty-And-Adaptive-AI) · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
