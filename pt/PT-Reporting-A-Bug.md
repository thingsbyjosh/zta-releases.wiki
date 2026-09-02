# Reportando um bug

Um relato que acaba virando correção tem quatro partes: o que você esperava, o que aconteceu no lugar, mais ou menos quando aconteceu, e os dois arquivos de log que o mod guarda exatamente para isso.

## As quatro partes

Três delas só você pode escrever. Nada no log diz isso.

1. **O que você esperava.** "Eu esperava conseguir assinar a oferta."
2. **O que aconteceu no lugar.** "O botão não fez nada."
3. **Quando, e com que frequência.** O horário faz a sua linha ser encontrada em segundos. Se acontece sempre ou aconteceu uma vez só decide como o caso vai ser caçado.
4. **Os logs.** Anexados como arquivos, não como fotos de arquivos.

Depois, o contexto que estreita a busca: qual carreira, a sua versão em **Settings** (as configurações) → **Updates** → **Current version:**, e se o AMS2 estava aberto ou se você estava só no app. Se for sobre uma corrida, diga a série, a etapa, a classe e a pista. Se for sobre uma vaga, diga a equipe.

A coisa mais útil que você pode fazer antes de mandar qualquer coisa é reproduzir a falha uma vez, limpa: reinicie o app, faça a sequência mais curta que dispara o problema, pare, copie os logs. Um arquivo cobrindo uma tentativa vale mais que um arquivo cobrindo uma noite inteira.

## Os dois arquivos

**Settings** → **Support** tem um cartão, **Activity log**: *um arquivo único com tudo o que aconteceu: corridas, compras, mudanças de dificuldade, ações do app. Se algo der errado, compartilhe este arquivo junto com o seu relato.* O botão **View log** ao lado abre `%LOCALAPPDATA%\ZeroToApex\logs` no Explorador.

Dois arquivos ficam ali, e você quer os dois.

| Arquivo | O que é |
|---|---|
| `zta_support.log` | A sua sessão escrita em frases: o que você abriu, o que o mod fez, o que falhou e por quê. Leia este você mesmo antes de escrever qualquer coisa. |
| `zta_engine.log` | O detalhe de dentro do AMS2. Muito mais longo e muito mais técnico. Anexe assim mesmo, porque uma queda é explicada aqui e em nenhum outro lugar. |

Os dois são texto puro, e os dois carimbam cada linha com a data e a hora até o milésimo de segundo. É assim que uma linha de um se casa com uma linha do outro, e com o momento de que você se lembra.

Nenhum dos dois cresce para sempre. Quando um fica muito grande, o mod começa outro do zero na abertura seguinte e escreve uma linha dizendo que fez isso, então copie os arquivos logo depois do problema, e não três sessões depois.

## O que já está lá dentro, para você não ter que digitar

- A versão do app e o idioma da interface, na primeira linha da sessão.
- Cada pasta que o app procurou na inicialização, marcada como encontrada ou faltando.
- Cada tela que você abriu, em ordem, e, para ofertas, negociações e eventos, o id da que você estava vendo.
- Cada ação que o app mandou ao jogo e o que voltou, recusas incluídas, com o motivo escrito por extenso. Uma ordem que nunca chegou ao jogo é registrada exatamente como isso.
- Cada corrida: a sua posição final, o tamanho do pelotão, a série, a classe e a pista, e a sua melhor volta.
- Se cada valor da preparação da corrida entrou no jogo, ou quais não entraram.
- Toda movimentação de dinheiro, com o que a causou.
- Mudanças de dificuldade, uma linha por categoria, incluindo o que a corrida de calibração mediu e qualquer corrida que o mod decidiu não contar.
- Fotos de carro, mapas de pista e imagens de pacote que não carregaram, com o caminho exato que falhou.
- Saves que não puderam ser escritos, e se o seu save anterior sobreviveu.
- Quedas de interface. A tela **Something went wrong** escreve a falha no log *antes* de aparecer, então ela já está registrada quando você aperta **Restart the app**.

Esse último tem um teto. Depois de uma sequência de erros de interface numa mesma sessão, o log para de registrá-los e escreve uma linha dizendo isso, e erros idênticos em sequência são colapsados em um só. Os dois limites existem para que uma tela quebrada não soterre todo o resto, e os dois são motivo para reiniciar e reproduzir a falha uma vez em vez de seguir jogando por uma hora.

## Leia o log primeiro, porque algumas falhas nomeiam a própria solução

Ele é escrito para ser lido por você, não só por nós.

Quando o AMS2 joga fora o nosso grid e você acaba correndo contra pilotos genéricos, o log diz isso, lista os pilotos que não reconheceu e dá a solução: remover ou desativar o pacote de pinturas, ou regenerar os grids em **Settings** e reiniciar o AMS2. Quando uma pista roda uma variante de kit aerodinâmico de uma classe que o mod ainda não cobre, o log diz que o pacote de pinturas *não* tem culpa e pede que você reporte o nome da classe, que ele imprime. Quando outro programa está envolvendo o renderizador do jogo e a sobreposição de dentro do jogo não consegue desenhar, ele nomeia esse programa e o ajuste a desligar. Quando a preparação da corrida não pôde ser aplicada a tempo, ele diz quais partes ficaram como o jogo tinha. Quando a memória compartilhada emudece durante uma corrida, ele avisa que a corrida não pode ser pontuada e aponta para **Options** → **System** → **Shared Memory** = **"Project CARS 2"** no AMS2.

Onde uma linha traz a solução, pode ser que você nem precise reportar. Onde ela não traz, colar a linha vale mais do que descrevê-la.

## Depois de o AMS2 se fechar sozinho

Abra o app e conecte de novo. O log de suporte inicia a sessão nova com uma linha dizendo que a sessão anterior do jogo terminou em queda, e nomeia o componente que derrubou o jogo. Essa linha sozinha costuma ser o relato inteiro.

Um arquivo chamado `zta_crash_<data>_<hora>.dmp` também pode aparecer ao lado dos logs. Ele é um retrato do jogo no momento em que morreu, e só os três mais recentes são guardados para não encherem o seu disco. É um arquivo grande, então mande só se pedirem. A linha do log é o que se lê primeiro.

## Coisas que já são conhecidas

Reportar de novo custa o seu tempo e não nos diz nada de novo.

**O número REP do canto superior direito.** Embaixo do seu nome, o app mostra o rótulo **REP** seguido de um número de quatro dígitos. Esse número é o seu Rating, não os seus pontos de reputação. São duas coisas diferentes: o Rating é o seu nível esportivo e tem sempre quatro dígitos, enquanto os pontos de reputação começam em zero e ficam pequenos por muito tempo. O rótulo está no lugar errado e vai ser corrigido. Até lá, leia aquele canto como o seu Rating, e leia os seus pontos de reputação em **Market** (o mercado), embaixo de **REPUTATION**. A página [Glossário](PT-Glossary) explica qual número é qual e onde cada um aparece.

**Safe mode: this AMS2 build is not supported; game actions are disabled.** e o aviso **AMS2 version not supported** são o mod se recusando a rodar contra uma versão do AMS2 com a qual ele não foi verificado. Isso é proteção, não falha. O que vale nos contar é em qual versão do AMS2 você está.

**Requires DLC** numa série, e uma etapa travada num circuito que você não tem, são conteúdo que você não possui, e não defeito. O log nomeia o pacote.

A página [Limitações conhecidas](PT-Known-Limitations) traz o resto da lista.

## Para onde mandar

**Join the Discord** é o botão no pé da coluna da direita no **Hub** (o início), e também na janela de Play antes de o jogo estar conectado. Ele abre no seu navegador normal.

Compartilhar dados de corrida é outra coisa. **Settings** → **Send race data** manda a classe, a pista, os ajustes de largada, o resultado e os tempos de volta de cada corrida para a dificuldade da IA poder ser calibrada, e isso nunca leva log nem mensagem. Ligar essa opção não reporta nada, e desligar não impede você de reportar.

## Se algo parecer errado

- **"O View log abriu uma pasta vazia"** - o app cria a pasta tenha ou não escrito algo nela. Se o `zta_support.log` está ali e o `zta_engine.log` não, o mod nunca carregou dentro do AMS2. É isso que se reporta, e o primeiro arquivo explica.
- **"O app não abre de jeito nenhum, então não tem log"** - a pasta ainda guarda a última sessão que rodou. As linhas finais dela são a melhor evidência que existe. Mande, e diga que essa é a execução anterior à que falhou.
- **"O log para no meio da minha sessão"** - ele para de registrar erros de interface depois de uma sequência deles, e escreve uma linha dizendo isso. Reinicie, reproduza uma vez e mande esse arquivo mais curto.
- **"A noite inteira está no arquivo e eu não sei o que importa"** - vá pelo horário. Cada linha carrega um, até o milésimo de segundo.
- **"O arquivo é grande demais para anexar"** - compacte, ou corte para os minutos ao redor da falha e avise que você cortou.
- **"Não quero os caminhos das minhas pastas publicados"** - as linhas de inicialização listam os caminhos que o app conferiu, e eles contêm o seu nome de usuário do Windows. O nome do seu piloto também está ali. Edite antes de postar. Nada mais sobre o seu PC é registrado.
- **"Não acho o número da minha versão"** - **Settings** → **Updates**, na linha **Current version:**.
- **"Recebi o Something went wrong e reiniciei antes de copiar qualquer coisa"** - a falha foi escrita antes de a tela aparecer, e reiniciar não apaga o arquivo. Ela continua ali.
- **"Minha corrida não foi pontuada e eu quero reportar"** - procure primeiro a linha da memória compartilhada. Se ela estiver lá, a solução está nas opções do AMS2, e aquela corrida está perdida de qualquer jeito.

## Veja também

- [Resolvendo problemas](PT-Troubleshooting)
- [Limitações conhecidas](PT-Known-Limitations)
- [Onde fica o seu save](PT-Where-Your-Save-Lives)
- [Settings](PT-Settings)
- [Glossário](PT-Glossary)
- [Versões e atualizações](PT-Versions-And-Updates)
- [Resolvendo problemas em VR](PT-VR-Troubleshooting)

---

[English](Reporting-A-Bug) · [Español](ES-Reporting-A-Bug) · **Português** · [Italiano](IT-Reporting-A-Bug) · [Deutsch](DE-Reporting-A-Bug) · [Français](FR-Reporting-A-Bug) · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
