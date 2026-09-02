# Race Times

O registro de todas as corridas que você fez e, atrás de cada linha, o grid completo com os tempos de volta.

## O registro

A aba **Times** abre no **Race Times**, uma linha por corrida, a mais recente no topo. A frase embaixo do título diz o que dá para fazer ali: **Your best lap and race time per race** — a sua melhor volta e o seu tempo de corrida em cada prova — enquanto as linhas são só um histórico, e **Open a race for the full grid** — abra uma corrida para ver o grid completo — assim que pelo menos uma delas puder ser aberta.

| Coluna | O que mostra |
|---|---|
| **DATE** | A data da carreira em que você correu: dia e mês, depois o ano. |
| **TRACK** | O circuito e o traçado, com os nomes que o Automobilista 2 dá a eles. |
| **CLASS** | A classe que você guiou, com um ponto colorido para a disciplina dela. |
| **RESULT** | **P{posição} / {pelotão}**, dourado para vitória e ciano para pódio, ou **DNF**. |
| **BEST LAP** | A sua volta mais rápida naquela corrida, até o milésimo. |
| **RACE TIME** | O seu total, que é a soma das suas voltas. |

O roxo do **BEST LAP** é a cor daquela coluna, não uma afirmação de que a volta foi a mais rápida da corrida. O roxo só quer dizer "volta mais rápida" dentro de um grid aberto.

Uma corrida entra aqui quando o app a pontua, então o que você vê nesta lista é o mesmo resultado que viu na tela de resultados. Sair de uma corrida antes de a sua própria prova terminar não escreve nada, então nunca chega ao registro. Recolher aos boxes é outra coisa: isso é pontuado, e entra aqui como **DNF**.

O registro atravessa temporadas e séries: o ano na coluna **DATE** é o que separa 2026 de 2027, e não há filtro. Ele guarda as últimas 80 corridas e descarta a mais antiga quando uma corrida nova passa do limite, então uma primeira temporada acaba caindo pelo fundo. Ele mora no seu save, então cada perfil de piloto tem o seu.

Sem nada registrado, a tela diz **No races yet. Run a race to log your times.**

## Abrir uma corrida

Uma linha que pode ser aberta traz um **›** à direita, e o ponteiro vira uma mãozinha em cima dela. Clique, ou vá até ela e aperte Enter. As linhas sem a seta não têm grid guardado: ou a corrida aconteceu antes de o app guardar linhas por piloto, ou o app não conseguiu ler o pelotão quando pontuou aquela corrida. De um jeito ou de outro, elas ficam como linha única para sempre.

O detalhe abre com a classe, o circuito, a data, o seu resultado e o seu tempo de corrida ao longo do topo, e um **← BACK** à direita. Embaixo vem o pelotão inteiro.

| Coluna | O que mostra |
|---|---|
| **POS** | A posição de chegada, ou **DNF** para um carro que não se classificou. |
| **DRIVER** | O nome do piloto. A sua linha é a tingida. |
| **CLASS** | A classe em que aquele carro correu, com o ponto da disciplina. É a mesma em todas as linhas numa corrida de classe única. |
| **LAPS** | Voltas completadas. |
| **BEST LAP** | A volta mais rápida daquele piloto. A mais rápida de toda a corrida vem impressa em roxo. |
| **RACE TIME** | A soma das voltas daquele piloto. |
| **GAP** | A distância até o vencedor. |

As linhas ficam na ordem em que o jogo classificou os carros, abandonos incluídos, então um carro que parou na terceira volta continua onde o jogo o colocou, em vez de ser empurrado para o fim.

Duas coisas sobre o **RACE TIME** nesta tabela. Ele é uma soma de voltas, não um cronômetro, e é por isso que um carro que rodou menos voltas pode mostrar um número menor que o do vencedor: compare linhas pelo **GAP**, nunca pelo **RACE TIME**. E um travessão ali quer dizer que o app não tem total para aquele carro, porque nunca contou uma volta completa dele. Um abandono na volta de abertura tem essa cara, e uma corrida antiga registrada antes de o app guardar totais da IA também.

A sua linha leva o nome que está no seu cartão de piloto agora. Renomeie o seu piloto e todas as corridas antigas do registro são renomeadas com você, porque o registro é o seu histórico, e não uma transcrição.

## A coluna GAP, e as linhas que dizem —

O **GAP** se lê de três jeitos: um tempo para um carro na mesma volta do vencedor, **+N L** para um carro N voltas atrás e **—** quando não há número confiável. A linha do próprio vencedor é um travessão, e todo abandono também. O rodapé repete a regra: tempo de corrida = soma das voltas · diferença para o vencedor (voltas atrás aparecem como +N L).

O travessão nas outras linhas precisa da história por trás. A sua corrida é pontuada no momento em que duas coisas são verdade ao mesmo tempo: você está fora do carro e o vencedor cruzou a linha. Normalmente esse é o momento em que você cruza a linha, com parte do pelotão ainda rodando a última volta. Esses carros são registrados uma volta aquém de onde vão terminar.

Contando voltas de forma ingênua naquele instante, todo mundo atrás de você parece uma volta atrás, o que é um absurdo. Então o app também registra se cada linha era um resultado terminado ou um carro ainda em movimento, e ele se recusa a chamar um carro de retardatário com base numa volta que aquele carro ainda não tinha completado. Um carro ainda rodando e uma volta atrás do vencedor no papel recebe um travessão, porque na corrida real ele estava na mesma volta do vencedor. Um carro ainda rodando e duas voltas atrás recebe **+1 L**, o número honesto. Os carros que já tinham recebido a bandeirada são contados direto.

Ou seja, um travessão quer dizer "não há diferença confiável aqui", nunca "levou uma volta". As corridas registradas antes de o app começar a anotar essa distinção são lidas com a mesma cautela, então atualizar corrige também as linhas antigas do seu registro, transformando um **+1 L** errado num travessão.

## Corridas multiclasse

Numa corrida multiclasse, o **RESULT** da lista é a sua posição dentro da sua própria classe, sobre o tamanho da sua própria classe. O grid que você abre é o pelotão inteiro, todas as classes juntas, classificadas no geral. Os dois números deveriam mesmo discordar: quarto na classe pode ser décimo segundo na pista.

Cada linha do grid traz a classe dela, com o ponto colorido dela, então é fácil separar as classes. O **GAP** mede contra o vencedor geral da corrida, não contra o vencedor de cada classe, então o carro líder de uma classe mais lenta mostra um atraso real em vez de um travessão.

## O que esta tela não carrega

Pontos de campeonato, dinheiro, pagamentos de patrocinador e variações de rating não estão aqui. Isso fica na tela de resultados daquela corrida e em **Championships** para a temporada. Aqui só está o histórico esportivo: quem terminou onde, com o quê e em que ritmo.

Não há detalhamento volta a volta. O **BEST LAP** é a volta mais rápida que cada piloto marcou, e o registro não vai mais fundo que isso.

Se uma corrida aberta em algum momento disser **No per-driver data for this race.**, aquela corrida foi registrada sem o grid dela e só a linha de resumo sobreviveu.

## O número do canto superior direito

Nesta tela, como em todas as outras, o canto superior direito mostra o seu nome com a etiqueta **REP** e um número de quatro dígitos embaixo. Esse número é o seu **Rating**, não os seus pontos de reputação. A etiqueta está no lugar errado e vai ser corrigida. Até lá, leia aquele canto como o seu Rating.

O **Times** não mostra nenhum dos dois números. O seu rating corrida a corrida é desenhado no **Profile**, embaixo de **Career arc**, a partir do mesmo registro que esta tela lista.

## Se alguma coisa parecer errada

- **“Todo mundo atrás de mim está marcado como retardatário.”** Não deveria estar, e um travessão no **GAP** não é essa afirmação: ele quer dizer que o app não conseguiu medir a diferença com segurança. Um **+1 L** de verdade em carros que terminaram logo atrás de você é comportamento antigo; atualize, e as linhas antigas do seu registro passam a ser lidas corretamente também.
- **“Esta linha não abre.”** Sem seta quer dizer que nenhum grid foi guardado para aquela corrida, ou porque ela aconteceu antes de o app guardar linhas por piloto, ou porque o pelotão não pôde ser lido na hora da pontuação. Não há como recuperá-las naquele caso.
- **“Diz No races yet e eu já corri.”** Essa mensagem cobre tanto um registro vazio quanto um save que o app não conseguiu ler. Confira se o perfil certo está carregado e se o **Hub** mostra a sua carreira; se mostrar e o **Times** continuar vazio, **Settings** → **Support** → **Activity log** diz por quê.
- **“Um carro abaixo de mim tem um RACE TIME menor que o meu.”** Ele rodou menos voltas. O tempo de corrida é a soma das voltas de um piloto, então ele só compara carros que cobriram a mesma distância. A coluna que compara é o **GAP**.
- **“A minha melhor volta aqui não é a que eu lembro de ter feito.”** O app não cronometra as suas voltas. Ele registra a volta mais rápida que o Automobilista 2 credita a cada piloto, então o que o jogo considera volta válida é o que chega aqui. Só contam voltas da corrida: uma volta mais rápida que você fez no treino ou na classificação fica de fora.
- **“As minhas corridas mais antigas sumiram.”** O registro guarda as últimas 80. As mais velhas caem conforme as novas chegam.
- **“O nome da pista está estranho.”** Circuito e traçado vêm direto do Automobilista 2, então um traçado com um ano no nome chega com o ano junto.
- **“O BEST LAP de um piloto aparece como —.”** O jogo nunca creditou aquele carro com uma volta de corrida válida, e é assim que um abandono cedo aparece aqui.
- **“As minhas corridas antigas mostram o novo nome do meu piloto.”** Isso é de propósito. O registro segue a sua identidade atual, em vez de congelar o nome que você usava na época.

## Veja também

- [Como ler os seus resultados](PT-Reading-Your-Results)
- [Championships](PT-Championships)
- [O Hub](PT-Hub)
- [Profile](PT-Profile)
- [Glossário](PT-Glossary)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)

---

[English](Times) · [Español](ES-Times) · **Português** · [Italiano](IT-Times) · [Deutsch](DE-Times) · [Français](FR-Times) · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
