# Como ler os seus resultados

A tela que fecha a conta de uma corrida: onde você terminou, quanto aquilo pagou e o que mudou na sua carreira.

## O resultado espera você sair da corrida

Cruzar a linha não abre **Resultados**. Terminar uma corrida e sair de uma corrida são dois passos separados no Automobilista 2, e o aplicativo espera pelo segundo.

Enquanto você dirige, o aplicativo fica em **Corrida lançada** com **Esperando a corrida terminar…** logo abaixo. No momento em que a sua corrida é contabilizada, esse título fica verde e passa a dizer **Corrida registrada**, com a linha *Seu resultado já está pronto. Saia da corrida no Automobilista 2 para voltar ao menu principal, e ele abre aqui.* Saia da sessão até o AMS2 estar de volta ao menu principal dele, e o aplicativo vem para a frente com **Resultados** aberto. Se você o tinha deixado em janela em vez de maximizado, ele volta em janela, no mesmo lugar e do mesmo tamanho. Se você desligou **Troca automática de foco** em **Ajustes**, o aplicativo abre **Resultados** onde está e espera que você o traga para a frente.

Uma única coisa pula a espera. Se o AMS2 parar de responder — porque você o fechou, ou porque ele travou na saída —, o aplicativo dá alguns segundos e depois abre o resultado assim mesmo, em vez de deixar você olhando para uma tela que pede para sair de uma corrida que já não existe.

Se você voltar ao menu principal do AMS2 sem resultado, porque abandonou a corrida antes do fim, o aplicativo desiste da espera e devolve você à aba de onde partiu, sem gravar nada. Isso também não custa nada: a taxa de inscrição, a inscrição no campeonato e a própria etapa só são cobradas quando o resultado chega, então uma corrida lançada e abandonada deixa a etapa parada em **Corridas**, exatamente onde estava. Para isso funcionar, a corrida precisa ter começado ao menos uma vez. Se você desistiu enquanto o AMS2 ainda estava nos menus, o aplicativo não tem o que perceber e continua esperando: use **Voltar** para sair.

## Quando o resultado é registrado

A sua corrida é contada no momento em que duas coisas são verdadeiras ao mesmo tempo: você está fora do carro, e a corrida acabou para todos — o vencedor cruzou a linha e todos os carros ainda na corrida a cruzaram depois dele, ou abandonaram.

Isso quer dizer que o resultado costuma chegar até uma volta depois de você mesmo cruzar a linha. O aplicativo espera o resto do pelotão terminar a última volta, então todo carro entra na classificação com as voltas, o tempo e a posição reais.

Se você sair do carro com a corrida ainda em andamento, o aplicativo segura o resultado em vez de gravá-lo cedo demais, e vai atualizando até o vencedor cruzar. Se você abandonar a sessão antes disso, ele fecha a conta pelo último retrato que tinha, então abandonar e voltar direto ao menu ainda registra uma corrida na sua ficha em vez de perder a etapa — com os carros que ainda estavam na pista apanhados no meio da volta (veja a seção sobre voltas de atraso mais abaixo).

Três regras decidem o que entra na classificação.

- **Voltar aos boxes e encerrar conta como não ter terminado.** Recolher o carro e encerrar a sua corrida não pontua nada no campeonato, ativa qualquer cláusula de patrocinador que multe abandono e marca a sua linha como **DNF** no grid completo em **Tempos**. A mesma regra vale para a IA: um rival que estaciona o carro não leva os pontos da posição em que estava.
- **O safety car e as vagas vazias do grid nunca aparecem.** Não são pilotos, então não se classificam nem pontuam.
- **O aplicativo só contabiliza a corrida que ele lançou.** Se a corrida que termina for em outra pista ou em outra classe, diferente da que o aplicativo montou — você mudou algo no jogo, ou começou uma Custom Race sua com o aplicativo ainda armado —, ela é ignorada e nada é gravado.

Numa corrida multiclasse, o número grande é a sua posição **na sua própria classe**. A posição geral aparece abaixo, no formato **P7 of 30 overall**. O abandono é a exceção: ele é registrado como a sua posição geral, e a linha da classe não aparece.

## A sua chegada

O topo da tela é a sua posição em corpo bem grande, com **Posição**, **Grid** e o tamanho do pelotão embaixo. Numa corrida multiclasse, esse tamanho é o número de carros da sua classe. Ao lado ficam a sua classe, o seu carro e a pista.

## Timing

**Tempo total** é a soma das suas voltas. **Melhor volta** é a sua volta mais rápida da corrida. **Diferença para o líder** é a diferença final para o vencedor da sua classe, e aparece de três formas: um tempo quando você terminou na mesma volta, **+N L** quando você estava voltas atrás, e **—** quando não há um valor confiável. A linha some por completo quando você vence, porque não há contra o que medir.

## Dinheiro

Toda linha diferente de zero é listada, e as linhas que você vê sempre somam o **Líquido**.

| Linha | O que é |
|---|---|
| **Prêmio** | Pago pela sua posição de chegada. Sempre mostrado, mesmo quando é zero. |
| **Corrida limpa** | Um bônus sobre o prêmio, só quando a corrida foi limpa. |
| **Bônus de resultado** | Pago pelo seu contrato por cumprir os termos de resultado. |
| **Salário** | O pagamento do contrato pela corrida. |
| **Pagamento de patrocínio** | Um objetivo de patrocínio que pagou nesta corrida. |
| **Cobertura** | A parte dos custos da corrida que a equipe assumiu. |
| **Inscrição** | O custo de entrar na etapa. |
| **Taxa de inscrição na temporada** | Em linha própria, marcada **já pago**: foi cobrada antes e não entra no líquido. |
| **Multa por trocar de equipe ou carro no meio da temporada** | Em linha própria, marcada **já pago** e fora do líquido, com uma nota de reputação. |
| **Custos** | Pneus, combustível, fluidos e seguro da corrida. |
| **Deductible** | A sua parte da conta de danos. Uma corrida limpa mal aparece aqui. |
| **Viagem** | Ir do último circuito até este. |

O detalhamento também diz quem cobre cada custo: você, a sua **equipe** ou o patrocinador. Os valores são escritos em Cr. Cartas de patrocinador acrescentam as próprias linhas, com o nome da marca ou o desconto aplicado. **Líquido** é o que de fato se moveu no seu saldo.

## Sponsors

O painel **Patrocinadores** só desenha as cartas que fizeram alguma coisa. Uma carta que disparou aparece em cores plenas, uma carta que se esgotou vem carimbada com **Expirada**, e uma carta cuja cláusula custou o acordo vem carimbada com **Perdida**. As cartas que estavam simplesmente ali não são desenhadas, então um painel ausente significa que nenhuma das suas cartas teve gatilho nesta corrida.

## ELO, REP, EXP e Balance

Quatro cartões, cada um com o valor antes da corrida, o valor depois e a variação. **ELO** traz a letra da sua faixa ao lado do rótulo. **REP** vem tingido com a cor do seu nível de reputação.

Numa corrida multiclasse o seu Rating conta só os pilotos da sua classe. Os dois primeiros são os números que todo mundo confunde, e esta é a única tela que os põe lado a lado para você ver que não são a mesma coisa. **ELO** é o seu nível esportivo: quatro dígitos, e se move conforme quem você terminou à frente. **REP** são pontos de reputação: começa em zero e se move conforme a sua posição.

**Sobre o canto superior direito.** Em todas as telas o app mostra o seu nome com o rótulo **RATING** e um número. É o seu Rating, o mesmo valor do **depois** no cartão **ELO**. O cartão **REP** é a sua reputação, um número diferente.

**EXP** é a experiência que esta corrida rendeu rumo ao seu próximo nível de carreira, e o painel **Próximo nível** desenha a mesma coisa como uma barra, com o seu nível atual, o seguinte e quanto XP você tem em relação ao limite. **Saldo** são os seus créditos.

## Campeonato, ou corrida avulsa

Se a corrida foi uma etapa de campeonato, a coluna da direita traz o nome da série, uma etiqueta verde **+N pts**, a sua posição na tabela sob o rótulo **Posição**, e os cinco primeiros da tabela com a sua linha destacada quando você está entre eles. A tabela é o registro oficial: ela é pontuada pelo sistema de pontos daquela série, e uma corrida que você não terminou não pontua nela.

Se a corrida não fazia parte de um campeonato, a tela tem uma coluna só e termina com **Corrida avulsa**.

## Os dois cartões que pedem algo de você

**Como foi a corrida** pergunta *Como estava o ritmo da IA nesta corrida?* numa escala de cinco passos, de **Fácil demais** a **Difícil demais**. Escolher um passo já é a resposta inteira, e o cartão é registrado no instante em que você escolhe. Só então o resto se abre: **Algo em especial? (opcional)** com os seus motivos, e uma linha dizendo para onde vai a resposta — *Sua resposta é enviada com esta corrida quando você sair desta tela* se o compartilhamento estiver ligado, ou *O compartilhamento está desligado, então isso fica na sua máquina e só ajusta o seu jogo* se não estiver. O botão **Enviar** confirma que a resposta já está registrada; não é ele que registra.

**Diferença incomum** só aparece quando a diferença de ritmo foi extrema demais para ser levada ao pé da letra. Ele informa quanto você foi mais rápido ou mais lento por volta do que a IA que brigava pelo pódio, e oferece o nível de IA que teria definido se tivesse acreditado no número. O primeiro botão traz esse nível — **Set it to 95**, por exemplo — e dá o salto, depois do que o cartão passa a dizer **AI level set to 95.** Já **Foi só dessa vez** deixa o seu nível onde está, e avisa: **Left at 90. That race does not count toward the difficulty.** Recusar não é o mesmo que a corrida contar normalmente — de um jeito ou de outro, a medição estranha é descartada.

Quando o cartão também diz *Se você não responder, esta corrida não vai contar para a dificuldade adaptativa*, é literalmente verdade: a medição ficou retida, e sair sem apertar um dos dois botões joga a corrida fora junto.

Os dois cartões somem assim que você deixa a tela. A classificação e a barra de nível você vê de novo em **Campeonatos** e no **Início**; esses dois, não.

## Para onde a corrida vai depois

A única saída da tela é **← Voltar**, no canto superior esquerdo. Apesar do nome, ela te leva adiante: para a **Loja de Patrocinadores** se você subiu ao pódio, direto para **Corridas** se não. Terminar no top 3 da sua classe é o que abre a loja, e uma corrida que você não terminou nunca conta, seja qual for a posição em que foi classificado. Licenças novas conquistadas por um resultado são mostradas na tela (**New licence**).

Depois disso, a corrida passa a viver em três lugares. **Tempos** guarda o registro — data, pista, classe, o seu resultado, a melhor volta e o tempo de corrida — e abrir uma linha mostra o grid inteiro. **Início** lista as mais recentes em **Últimos resultados**. **Campeonatos** carrega a classificação adiante.

Os nomes de circuito aqui batem com os do calendário.

Se a corrida era um teste de admissão, você não recebe esta tela. Você recebe o veredito, **Passed** ou **Failed**, com a sua posição comparada à meta.

## Voltas de atraso e a coluna GAP

Abra uma corrida em **Tempos** e a coluna **GAP** mostra a diferença para o vencedor, com **+N L** para os carros que tomaram volta. O rodapé explica: *Race time = sum of laps · gap to the winner (laps down shown as +N L)*.

Se você saiu da sessão antes de o pelotão inteiro terminar, os carros que ainda estavam na última volta ficam registrados com uma volta a menos do que teriam no fim. O aplicativo sabe quais linhas eram resultados finais e quais não eram, e não vai dizer que um carro tomou volta com base nessa volta inacabada: um carro que ainda estava na pista e no papel está uma volta atrás mostra **—**, não **+1 L**. O traço significa "sem diferença confiável", não "tomou volta".

As linhas de abandono mostram **DNF** no lugar da posição e um traço na diferença. O tempo em roxo em **Melhor volta** é a volta mais rápida da corrida.

## Punições

O mod não mexe nas regras de punição do AMS2. Limites de pista, velocidade nos boxes, drive-throughs e o rigor com que tudo isso é aplicado são o que o seu próprio jogo estiver configurado, e o aplicativo nunca acrescenta, remove nem suaviza nenhuma punição.

O que ele faz é copiar a classificação que o jogo está reportando no momento em que a corrida é fechada. Uma punição cumprida durante a corrida já está naquela ordem, então entra no seu resultado. Qualquer coisa que o jogo aplique à classificação depois desse momento não é vista, e a sua posição no aplicativo continua sendo a que você tinha ao cruzar a linha.

Uma punição, por si só, também não torna a corrida suja. A linha **Corrida limpa** é decidida por contato, volta invalidada, bandeira preta ou dano aerodinâmico pesado, e uma punição por excesso de velocidade no pit lane não é nada disso.

## Se algo parecer errado

- **"Terminei e o aplicativo continua esperando."** Leia o título da tela de espera. **Corrida registrada** significa que o resultado existe e o aplicativo está esperando que você saia da corrida no AMS2 e volte ao menu principal dele. **Corrida lançada** significa que a corrida ainda não foi contabilizada: confira se o vencedor de fato cruzou a linha e olhe o topo do aplicativo em busca da faixa laranja **Shared Memory desativada no AMS2**.
- **"A corrida não contou de jeito nenhum."** Duas causas de sempre. O Shared Memory estava desligado ou parou de atualizar, e o mod não conseguiu ver a corrida começar ou terminar; ou a corrida que rodou não era a que o aplicativo montou, porque a pista ou a classe mudou. **Ajustes** → **Suporte** → **Registro de atividade** diz qual dos dois foi.
- **"Voltei aos boxes, pulei para o fim e o resultado saiu errado."** Voltar aos boxes conta como não ter terminado, então a posição na tela não é uma posição de chegada: não pontua no campeonato e não paga bônus de corrida limpa. Se você quer que a chegada conte, leve o carro até a bandeirada. Se terminou cedo, use o **Simulate to end** do próprio jogo *em vez de* recolher o carro — é para isso que serve a dica de carregamento *Finished early? Press 'Simulate to end' to settle the race*. O que o aplicativo anota é o estado que o jogo entrega quando a corrida é fechada, e recolher o carro é abandono do ponto de vista do jogo.
- **"Todo mundo atrás de mim está marcado como tendo tomado volta."** Não deveria estar. O resultado espera todos os carros terminarem, então os carros atrás de você são registrados com as voltas que de fato deram. Um traço é o aplicativo dizendo que não conseguiu medir aquela diferença, não que o carro estava uma volta atrás, e só aparece quando você saiu da sessão antes de o pelotão terminar. Se você está vendo **+1 L** em carros que estavam logo atrás, esse é o comportamento antigo: atualize.
- **"Levei punição por excesso de velocidade no pit lane e o aplicativo ignorou."** O aplicativo registra a ordem que o jogo reporta no momento em que a corrida é fechada. Punições cumpridas na pista já estão nela; o que for aplicado à classificação depois, não.
- **"A etiqueta de pontos e a tabela do campeonato não batem."** A tabela é o registro oficial. Ela pontua pelo sistema daquela série e daquela época, impresso acima da tabela em **Campeonatos**, e uma corrida que você não terminou não pontua nela.
- **"Nunca saí dos menus do AMS2 e o aplicativo ficou travado esperando."** O aplicativo só desiste de uma corrida que viu começar. Aperte **Voltar** na tela de espera para sair; nada é gravado e a etapa continua onde estava.
- **"Results diz No result yet."** A tela abriu sem nenhuma corrida fechada por trás. Corra uma; se uma acabou de terminar e isso persiste, o registro em **Ajustes** → **Suporte** tem o motivo.
- **"Não há tabela de campeonato."** A corrida não era etapa de um campeonato. O rodapé da tela diz isso: **Corrida avulsa**.
- **"Minhas corridas antigas sumiram de Times."** O registro guarda as últimas 80 corridas, não a carreira inteira.

## Veja também

- [Race Times](PT-Times)
- [Championships](PT-Championships)
- [Dinheiro](PT-Money)
- [Cartas de patrocinador](PT-Sponsor-Cards)
- [A loja de patrocínio](PT-Card-Shop)
- [Dificuldade e IA adaptativa](PT-Difficulty-And-Adaptive-AI)
- [Glossário](PT-Glossary)
- [Sua primeira corrida, do início ao fim](PT-Your-First-Race-Start-To-Finish)
- [Testes de avaliação](PT-Tryouts)
- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)

---

[English](Reading-Your-Results) · [Español](ES-Reading-Your-Results) · **Português** · [Italiano](IT-Reading-Your-Results) · [Deutsch](DE-Reading-Your-Results) · [Français](FR-Reading-Your-Results) · [Русский](RU-Reading-Your-Results) · [한국어](KO-Reading-Your-Results)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
