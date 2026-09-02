# Dificuldade e IA adaptativa

O nível de IA com que cada corrida vai para a pista: de onde sai esse número, o que o move sozinho e como retomar o controle dele.

## Um número só, entre 70 e 120

Esta página inteira fala de um único valor: a força da IA que o mod escreve na sua corrida. Vai de 70 a 120 — é a escala da barra de calibração e a mesma escala em que está desenhada cada linha de **Difficulty by category**, o painel que abre a dificuldade categoria por categoria. Fora desse intervalo o mod nunca escreve nada.

Quem decide como esse número é escolhido é você, em **Settings** (os ajustes) → **Difficulty** (a dificuldade). O subtítulo do bloco diz que ele define o nível de desafio geral, e dentro dele há seis cartões: **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** e **Fixed**.

Com que número uma corrida saiu de verdade você sempre pode conferir, sem precisar acreditar em nenhuma linha desta página. Enquanto o mod prepara a corrida, o painel que ele desenha por cima do jogo mostra **AI DIFFICULTY** com o valor e, logo depois, a agressividade como `agr`. E **Settings** → **Support** (o suporte) → **Activity log** (o registro de atividade) → **View log** abre a pasta onde ficam os registros: toda mudança de dificuldade está anotada ali, com a categoria, o número de antes e o número de depois.

## Os seis modos

| Cartão | Quem fixa o número | Onde ele cai |
|---|---|---|
| **Easy** | O nível da série em que você entra | de 70 a 80 |
| **Medium** | O nível da série em que você entra | de 80 a 90 |
| **Hard** | O nível da série em que você entra | de 90 a 100 |
| **Extreme** | O nível da série em que você entra | de 100 a 120 |
| **Adaptive** | O seu próprio ritmo, guardado por categoria | de 70 a 120 |
| **Fixed** | Você | de 70 a 120 |

Os quatro presets são uma rampa dentro da própria faixa. Uma série de nível 1 pega o fundo da faixa, uma de nível 7 pega o topo, e os níveis do meio se distribuem por igual. O nível que conta é o da série, não o seu: é o **TIER N** impresso em cada série no **Paddock** (a tela das equipes e dos assentos) e são os níveis de **L1** a **L7** do **Tree** (o mapa das categorias). O ano do calendário não entra nessa conta, então um preset não fica mais duro porque uma temporada terminou. Ele fica mais duro quando você corre mais acima na escada.

Isso também explica o piso em que muita gente esbarra. O **Medium** começa em 80 e não desce dali, porque 80 é o fundo da faixa dele. O preset que anda abaixo de 80 é o **Easy**. **Adaptive** e **Fixed** chegam aos 70.

**Fixed** é o modo que ignora todo o resto. Selecione-o e o cartão abre uma barra, que começa em 90: o valor em que você deixar é o valor com que toda corrida roda — o mesmo número numa monomarca de estreantes e num protótipo oficial, quaisquer que sejam os seus resultados.

Uma coisa que os cartões prometem demais. As descrições dos presets falam de ajudas, danos e punições — de um lado a IA mansa, com todas as ajudas e sem danos; do outro a IA no máximo, sem ajudas, com danos completos e punições rígidas. O modo só escreve o número da IA. Ajudas, danos e punições ficam exatamente onde você as deixou nas opções do próprio AMS2, em qualquer um dos modos.

## Dificuldade adaptativa

**Adaptive** é o modo em que um perfil novo fica depois da corrida de calibração, e é o único que aprende.

### Não é um número só, é um por categoria

O número grande do cartão **Adaptive** é o seu nível: a média das categorias em que você realmente correu, um voto por categoria, mais o seu **Manual trim** (o ajuste manual). O próprio cartão avisa isso.

O número com que uma corrida roda é o número daquela categoria, mais o mesmo ajuste. Por isso os dois valores quase nunca são iguais, e essa é a razão mais comum de o app e o jogo parecerem discordar.

Passe o mouse pelo número grande e desce **BY CATEGORY**, com uma linha por categoria: o número dela, a distância até o seu nível e em quantas corridas ela se apoia. **See more** abre **Difficulty by category**, o painel completo, com cada categoria desenhada na mesma escala de 70 a 120 e uma marca no seu nível, para você ver de relance quais estão altas e quais estão baixas.

Uma categoria em que você nunca correu não tem número próprio: ela pega emprestado o seu nível. Na janelinha **BY CATEGORY**, no lugar da contagem de corridas, a linha dela diz que o valor vem da comunidade e que você ainda não correu ali; em **Difficulty by category** ela aparece marcada como **SEEDED** e o número dela vem com um `≈`. Corra ali uma vez e ela passa a ter o número dela.

Algumas categorias começam deslocadas de propósito, porque a IA do próprio jogo é reconhecidamente mole ou dura nelas e já há corridas compartilhadas suficientes para mostrar isso. Hoje existe exatamente uma: a TSI Cup começa dois pontos mais difícil que o seu nível, o que você vê como um `+2` na linha **SEEDED** dela antes mesmo de entrar. Na primeira corrida ali o seu próprio resultado assume e a correção deixa de valer.

### O que uma corrida ensina

Só tempo de volta. A referência é a IA que briga pelo pódio na sua própria classe, e o sinal é a distância entre a sua melhor volta e a deles. Onde você terminou, quantos pontos marcou e quanto ganhou não entram na conta.

Uma corrida não ensina nada quando qualquer uma destas coisas é verdade:

- Você não terminou. Abandonar não diz nada sobre ritmo.
- Você não marcou nenhuma volta válida.
- Menos de três rivais da sua própria classe marcaram volta. Em corrida multiclasse só conta a sua classe.
- Foi um teste de contratação, um **Superlicense Test** (a prova que concede a superlicença) ou a corrida de calibração.
- **AI difficulty** estava em **Inherited** em **Settings** → **Race setup** (a configuração de corrida), e aí o mod não sabe com que número a corrida rodou.
- Você não está no **Adaptive**. Os presets e o **Fixed** congelam todas as categorias onde elas estiverem.

O registro anota qual dos motivos foi. Categoria travada não está nessa lista: a corrida conta e a sua volta é medida do mesmo jeito, só o número é que não sai do lugar.

Uma corrida sozinha também não vira uma categoria do avesso. Cada uma decide olhando as corridas recentes, e não só o último resultado, então uma tarde ruim numa pista que você não conhece acaba voto vencido. A exceção é uma corrida claramente perdida: quando a diferença foi grande, a correção entra direto, sem esperar mais dois fins de semana para confirmar.

### Manual trim

O **Manual trim** fica dentro do cartão **Adaptive** assim que o cartão está selecionado: botões de menos e de mais em torno de um número com sinal, de -5 a +5. Ele se aplica por cima de todas as categorias, e é um deslocamento deliberado, não uma correção — o mod sabe que você pediu aquilo e não tenta desaprender.

Use quando o modo acertou o número e mesmo assim você quer correr acima ou abaixo dele.

### Travas

**See more** → **Difficulty by category** tem um cadeado em cada linha e uma chave **Lock all** no alto.

Uma categoria travada para de se mexer. As corridas dela continuam contando para todo o resto — dinheiro, XP, o campeonato, o seu rating — e o cadeado não congela o **Manual trim**, que segue valendo por cima. O painel diz isso no rodapé: a trava congela o que o modo aprende; as suas corridas continuam contando, o ajuste manual continua valendo e a categoria continua entrando na conta do seu nível.

Uma categoria **SEEDED** não pode ser travada sozinha, e o cadeado dela aparece apagado com o motivo: ela não tem número próprio para congelar, já que ainda está seguindo o seu nível. O **Lock all** cobre ela também, e com o **Lock all** ligado uma categoria que você experimenta pela primeira vez começa no seu nível e fica lá.

## Depois da corrida

A tela de resultados (**Results**) tem dois cartões sobre dificuldade, e eles fazem coisas diferentes.

**How did it feel** pergunta como estava o ritmo da IA naquela corrida, numa escala de cinco passos que vai de **Way too easy** (fácil demais) a **Way too hard** (difícil demais), com motivos opcionais embaixo: andavam em pelotão fechado; estavam espalhados, sem briga; dirigiam feito robôs; todo mundo parou na mesma volta; nunca defendem nem ultrapassam; a largada e a primeira volta; o ritmo deles na chuva; foi o meu carro ou o meu dia, não eles. Marcar a escala já é a resposta; o botão **Send** só confirma que ela ficou salva.

O efeito disso no seu jogo é pequeno de propósito. Só os dois extremos contam, só quando você dá a mesma resposta duas vezes seguidas na mesma categoria, e aí a categoria anda um único ponto. Qualquer coisa no meio não muda nada localmente, e uma categoria em que você ainda não correu não tem número próprio para empurrar — ali a resposta só viaja. Em preset ou no **Fixed** a resposta não move nada, e o cartão diz para onde ela vai: ou sai junto com esta corrida quando você deixar a tela, ou, com o compartilhamento desligado, fica na sua máquina e só ajusta o seu próprio jogo.

**Unusual gap** é o cartão objetivo, e só aparece quando a diferença foi grande demais para ser levada a sério. Ele diz que você andou X% mais rápido que a IA que brigava pelo pódio, que é diferença grande demais para tomar ao pé da letra e que pode ser a pista ou a classe, não o seu nível — e oferece o nível que aplicaria se acreditasse na corrida: **Set it to 96** (fixar em 96) contra **It was a one off** (foi um caso isolado). Funciona também ao contrário: quando quem andou mais rápido foi a IA, o cartão abre dizendo que a IA que brigava pelo pódio andou X% mais rápido que você.

Leia a linha embaixo dele antes de fechar a tela. Quando ela avisa que, se você não responder, esta corrida não vai contar para a dificuldade adaptativa, é porque o mod não aplicou nada e está esperando por você: recusar, ignorar ou fechar o jogo deixam a categoria exatamente onde ela estava. Isso é de propósito, porque a causa habitual de uma diferença absurda é um carro quebrado ou um pneu destruído, e não uma dificuldade errada — e uma batida não deveria custar vários fins de semana limpos de subida.

A oferta nunca é armada para uma categoria travada.

## Agressividade e erros

São ajustes separados, e nenhum dos dois é o número da dificuldade.

**AI aggression**, dentro do bloco **Difficulty** em **Settings**, tem cinco botões: **Auto**, **Low**, **Medium**, **High** e **Max**. O **Auto** cai em **Medium** em qualquer degrau da escada, e isso não é descuido.

Vale entender o motivo antes de partir para o **High**. Cada rival do seu grid carrega a agressividade dele, vinda do perfil dele: uns defendem com unhas e dentes, outros abrem. A barra global de agressividade do AMS2 não soma nada a esses valores, ela sobrescreve. No **Max** todo mundo do grid fica cravado na agressividade máxima; no **High** todos são espremidos numa faixa estreita perto do topo; e só do **Medium** para baixo cada rival mantém o caráter que recebeu. Aumente e você tem um pelotão de atacantes idênticos.

Ou seja, o **Low** não desliga o contato. Ele baixa o quanto o pelotão inteiro ataca e defende; o rival que foi escrito agressivo continua sendo o carro mais agressivo da pista. E uma corrida ignora o ajuste por completo: o **Superlicense Test** roda sempre com agressividade máxima, com a IA em 120 e com os erros da IA do jogo desligados, porque ele foi feito para ser difícil de vencer.

Os erros não são seus para ajustar enquanto **AI difficulty** estiver em **Auto**. O mod escreve o ajuste de erros da IA do próprio AMS2 a cada corrida: no máximo nas séries até o nível 4, um degrau abaixo do nível 5 para cima. Os rivais travam roda, saem largo e jogam posições fora com mais frequência nas categorias de base do que na elite, e é em parte isso que faz a base da escada parecer a base da escada. Se você prefere manter o seu valor, ponha **AI difficulty** em **Inherited** em **Settings** → **Race setup** — mas isso entrega o bloco inteiro, dificuldade incluída, e aí a categoria não aprende nada.

A chuva é tratada à parte. Se qualquer sessão do fim de semana for com pista molhada, o ajuste de IA para chuva desce, e desce mais quanto mais forte for a chuva. O número de pista seca não é tocado.

## Quanto vale a dificuldade

O nível em que você corre não é ponto de graça. Cada rival vale mais rating quando a IA está alta, então a mesma vitória paga uma subida maior, e a reputação que uma chegada na zona de pontos paga também acompanha o nível da IA. Prêmio em dinheiro e XP não se mexem com isso: esses seguem a série, o pelotão e onde você terminou.

Esse rating é o número no canto superior direito do app, embaixo do seu nome, o que vem com a etiqueta **REP** e quatro dígitos. Essa etiqueta está no lugar errado. **Aquele número é o seu Rating, não os seus pontos de reputação** — os pontos de reputação são o número pequeno em **Market** (o mercado), embaixo de **REPUTATION**. A etiqueta vai ser corrigida; até lá, leia o canto como o seu Rating.

## Corridas que nunca usam o seu número

| Corrida | Com que IA ela roda |
|---|---|
| A corrida de calibração | O nível em que você deixou a barra na tela do empresário |
| Um teste de contratação | Fixo em 80, igual para todo mundo |
| **Superlicense Test** | 120, agressividade máxima, erros da IA desligados |
| Qualquer coisa com **AI difficulty** em **Inherited** | O que a sua Custom Race tiver sido configurada por último |

Nenhuma das quatro ensina nada às suas categorias.

## Se alguma coisa parecer errada

- **“A primeira temporada é fácil demais, mesmo com a IA em 120”** - confira com que número a corrida realmente saiu, no painel de preparação que o mod desenha por cima do jogo: ele mostra **AI DIFFICULTY**. Se você digitou 120 nos menus do próprio AMS2, o mod sobrescreveu na hora de lançar, que é para isso que ele serve. Em preset o valor vem do nível da série, então uma série de nível 1 pega o fundo da faixa: 100 no **Extreme**, não 120. O **Fixed** é o modo que roda exatamente o que você digita, em qualquer lugar.
- **“Ela sobe depois da primeira temporada?”** - não. A virada de ano não toca em nada disso. Um preset sobe conforme você corre séries de nível mais alto, e o **Adaptive** sobe quando você roda mais rápido que a referência do pódio numa categoria.
- **“Os rivais no meu arquivo de Custom AI Drivers estão em 0,3 — essa é a dificuldade?”** - não. O número de cada rival ali é a fatia dele dentro do nível da IA, não um nível próprio: a ponta do pelotão fica perto do teto da faixa e a cola fica abaixo, e é esse espalhamento que faz um grid de estreantes se esticar e um profissional chegar colado. Subir o nível da IA desloca o pelotão inteiro para cima; não muda esses números.
- **“O número adaptativo do app não é o que eu vi no jogo”** - o número grande do cartão é o seu nível, a média das suas categorias, mais o ajuste. A corrida roda com o número da própria categoria, mais o mesmo ajuste. Passe o mouse por cima, leia **BY CATEGORY** e compare a linha da categoria em que você correu.
- **“Por que ela não desce de 80?”** - se você está no **Medium**, 80 é o fundo da faixa dele, por desenho; o preset que roda de 70 a 80 é o **Easy**. No **Adaptive** ela chega aos 70, mas o número grande é uma média, então uma categoria descendo quase não move o conjunto — leia as linhas em vez do número grande. E confira se ela está aprendendo: uma categoria não aprende nada com uma corrida que você abandonou, com uma que teve menos de três rivais na sua classe, enquanto está travada, ou enquanto **AI difficulty** está em **Inherited**.
- **“Escolhi Easy quando criei o perfil e a IA não mudou nada”** - isso era o **Career pace** (o ritmo de carreira), não a dificuldade. Ele escala o dinheiro, o REP e o XP que você ganha em um quarto para mais ou para menos, é fixo pelo resto daquele save, e **Settings** o mostra só para leitura, com a observação de que ele não muda a IA na pista, porque essa se ajusta sozinha ao seu ritmo. A IA é o bloco **Difficulty**, logo acima.
- **“A agressividade está em Low e eles continuam me dando dive bomb”** - o **Low** baixa o pelotão inteiro, não desarma os rivais agressivos, que mantêm o caráter deles. Confira se a corrida não era um **Superlicense Test**, que roda sempre com agressividade máxima, seja lá o que você tenha ajustado.
- **“Coloquei os erros da IA no mínimo no jogo e eles voltam mudados”** - o mod escreve esse ajuste a cada corrida enquanto **AI difficulty** está em **Auto**: no máximo até o nível 4, um degrau abaixo acima disso. O **Inherited** devolve o ajuste para você, junto com a dificuldade.
- **“Uma categoria mostra um número que eu nunca corri”** - procure o **SEEDED** na linha e o aviso de que o valor vem da comunidade e que você ainda não correu ali. Ela está seguindo o seu nível, mais uma correção se aquela categoria tiver uma. A sua primeira corrida ali substitui as duas coisas.
- **“A dificuldade da categoria não se mexeu depois de uma corrida”** - abra **Settings** → **Support** → **View log** e leia os arquivos na pasta que ele abre. Uma corrida ignorada registra por que foi ignorada, e uma corrida que ensinou alguma coisa registra o número de antes e o número de depois.
- **“Respondi Way too easy e não aconteceu nada”** - é preciso dar a mesma resposta extrema duas vezes seguidas na mesma categoria. Fora do **Adaptive** ela não faz nada, numa categoria em que você ainda não correu também não, e numa categoria travada tampouco.
- **“Recebi o cartão Unusual gap, ignorei e a dificuldade ficou parada”** - esse é o resultado previsto. Quando o cartão avisa que a corrida não vai contar se você não responder, nada foi aplicado, e o único botão que muda alguma coisa é o **Set it to**.
- **“Travei uma categoria e mesmo assim o meu nível mudou”** - a trava congela o número daquela categoria. Ela continua entrando na média, o seu ajuste continua valendo por cima e as outras categorias continuam aprendendo.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
