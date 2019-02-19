TemporalTagger é composta de 3 componentes principais: um grafo para modelar expressões de tempo, uma classe Reductor para remover datas analisadas erroneamente e Parsers (analisadores) para completar datas parciais e formatar os resultados finais.

## 1. O grafo e o Depth-First (Profundidade-Primeira) Traversal

### 1.1 TempoGraph:
A TemporalTagger representa todas as expressões de tempo que ela manipula como nós em um grafo. O grafo em questão poderia ser comparado a um autômato, tornando a biblioteca parte da família de taggers temporais (Temporal Taggers) que dependem da teoria dos autômatos (outras formas famosas de criar taggers temporais incluem o uso da regex e da gramática BNF). A principal diferença entre o TempoGraph e um autômato padrão é que enquanto o segundo processa dados na função de transição, o grafo carrega a lógica de análise em seus nós e usa as transições (ou arestas) para passar os resultados da análise de um nó para outro na forma de um objeto de data composto de dia, mês e ano. Em quase todos os outros aspectos, o grafo geral da TemporalTagger é um autômato com estados de transição (representando as datas ou partes das datas a serem analisadas) e estados finais (significando a conclusão da análise de um formato de data e ocasionalmente tendo alguma lógica de análise próprios).
<br><br>
A construção do TempoGraph baseia-se na idéia de dividir expressões de tempo em entidades ligadas à expressão regex e conectadas em subgrafos para fins organizacionais. Para ilustrar melhor essa lógica, aqui está um resumo de como um grafo escolhendo as expressões mensais se parece:

![monthtree 1](https://user-images.githubusercontent.com/17838639/50580092-0960c000-0e32-11e9-864b-8d353d549bde.png)

Outras expressões ou unidades de tempo seguem a mesma lógica. Aqui está o subgrafo para analisar anos, por exemplo, seguido por o subgrafo de dia:


![yeartree](https://user-images.githubusercontent.com/17838639/50580076-e3d3b680-0e31-11e9-9de2-2cb22fbd21ff.png)

![daytree](https://user-images.githubusercontent.com/17838639/50580087-fea62b00-0e31-11e9-8e61-21ba15ce9346.png)

Agora, a característica interessante dessa implementação é que ela permite várias combinações de nós e subgrafos para analisar datas mais longas e mais complicadas. Acrescentar o sub-grafo do ano nos locais corretos do mês permite que os nós analisem meses de anos específicos. Ao adicionar esse grafo recém-mesclado ao subgrafo do dia, podemos analisar datas compostas de todos os três elementos (dia, mês e ano) com várias expressões e formatos permitidos para cada unidade. Seguindo essa lógica, e adicionando outras unidades de tempo, como trimestre, semestre e semana, acabamos com o grafo geral mostrado abaixo:

![generalgraph](https://user-images.githubusercontent.com/17838639/50580131-547ad300-0e32-11e9-8f08-ca9875a139b4.png)

### 1.2. Percorrimento do grafo: Pesquisa Profundidade-Primeira (Depth-First)
A pesquisa profundidade-primeira (conhecida em suma como DFS) é um algoritmo de passagem de grafo comumente usado. Foi escolhido para percorrer o grafo de TemporalTagger, dada a natureza vertical da análise de data. Depois de encontrar um elemento day, gostaríamos de procurar valores de mês e ano antes de tentar expressões de tempo adicionais no mesmo nível do dia. Na terminologia do grafo/árvore, dizemos que vamos olhar para os filhos dos nós atuais antes de seus vizinhos, portanto, percorrendo o grafo em profundidade primeiro. 
<br><br>
TemporalTagger implementa um DFS recursivo clássico. O pseudocódigo do percurso é detalhado abaixo:
Comece no nó inicial (head) do grafo.
<br>
1. Comece no nó inicial (head) do grafo.
1. Execute a função convert() do nó atual.
1. Se convert() retorna true, encontramos o início duma data, continue a análise. Senão, terminei a execução da função.
1. Se o nó atual tiver filhos / conexões, chame a mesma função DFS recursiva em cada um deles por vez.
1. Se o nó atual for uma folha / estado final (o que significa que não há outros filhos / conexões), verifique se o objeto de data que ele contém não está vazio e anexe-o à lista de resultados.
<br><br>O código descrito acima verifica, portanto, todos os caminhos promissores do grafo (ou seja, cada caminho contendo o início de uma possível expressão de data ou hora) e adiciona todos os resultados encontrados (o valor do objeto de data em cada estado final atingido) a um array comum.
<br><br>A primeira execução do DFS recursivo é capaz de escolher a primeira ocorrência encontrada em todos os tipos de datas. O DFS não recursivo retira as sequências dessas datas do texto original e envia a seqüência restante a ser pesquisada por datas novamente. Esta operação é repetida até que nenhuma outra data seja encontrada.

## 2. O Redutor:
Como mencionado acima, uma expressão de tempo único produz muitos resultados analisados, dos quais apenas um está completo. O DFS sozinho não pode saber se uma data está completa ou não; De fato, seu papel é precisamente o de retornar todas as expressões de datas potenciais a serem avaliadas para completude e correção em um estágio posterior realizado pelo Redutor. Tomando uma matriz de vários objetos de data, o Redutor olharia para qualquer índice de interseção e deixaria aqueles com o maior intervalo (significando a maior expressão de data). 


O Redutor é chamado após uma única execução do DFS recursivo. As datas retornadas pelo redutor são removidas do texto original do usuário (ou seja, as datas corretas e completas encontradas no texto), antes que o restante do texto seja enviado de volta ao DFS recursivo para outra rodada de pesquisa de data.


## 3. Analisadores (Parsers)
Analisadores são os pontos de chamada do cliente para a biblioteca. A ideia por trás dos analisadores é manipular uma camada adicional de processamento para os programas usando o TemporalTagger. Enquanto um programa pode precisar de um período com uma data inicial e uma data final (PeriodParser), outro programa pode desejar receber todas as datas do texto como elas foram encontradas (MainParser). Um terceiro programa pode querer usar outro analisador de período propondo um esquema de resolução diferente para datas parciais (pode ser disponibilizado em versões futuras). Para entender melhor o trabalho dos analisadores, vamos dar uma olhada mais de perto nos dois analisadores do TemporalTagger v1: PeriodParser e MainParser.
<br><br>
### 3.1 Analisador de Período (PeriodParser):
<br><br>No estágio de resolução parcial, o PeriodParser pretende preencher todos os valores ausentes para ano e mês nas datas de início e término do período. O objetivo é lidar com casos em que esses valores estão implícitos em relação à data de referência ou à data de acompanhamento. Em frases como "Como estão minhas vendas no dia 12 deste mês?", O usuário sugere que este mês é o mês atual, sem informar o valor explicitamente. Da mesma forma, em frases como "Como são as compras da empresa de 7 a 19 de maio de 2013", os valores de mês e ano da data de início devem estar implícitos a partir da data final. Mais uma vez no exemplo "Mostre-me minhas transações do 05 até o dia 19 de junho", entende-se que, na ausência de um valor de ano explícito, o valor do ano atual deve ser usado.
PeriodParser trabalha através de sua função principal "parse", e requer instanciação antecipada. A análise espera receber o texto do usuário como uma entrada e, opcionalmente, a data de referência, caso seja diferente da data de hoje. A análise inicia-se chamando a classe DFS para receber a lista final de datas completas. Se a lista retornada contiver uma única data (expressa na forma de um período com as mesmas datas de início e término), esse período será passado para a função de resolução de data relativa. Se a lista contiver duas datas, elas serão mescladas para fornecer um período com a primeira data de início do primeiro período e a data final do segundo. O novo período é então passado para o estágio de resolução também. Se a lista contiver mais de 3 datas, será encontrado um erro e o programa retornará a data padrão (definida como a data de hoje).
<br><br>
Como tal, o algoritmo de resolução parcial funciona da seguinte maneira:
1. Se um valor de mês não for encontrado em nenhuma das datas (datas de início e término de um período), coloque o valor deste mês.
2. Se um valor de mês for encontrado na data de início:
       - Se o valor do dia da data de início for maior que o da data final, forneça à data final o valor de start.mês + 1 (entende-se que a data final é do mês seguinte para intervalos como "de 12 de dezembro ao 2º ")
       - Além disso, dê ao mês da data final os mesmos valores que o início
3. Se um valor de mês for encontrado na data de término:
       - Se o valor do dia da data de início for maior que o da data de término, forneça à data de início o valor de end.month-1.
       - Senão, dê ao mês da data de início os mesmos valores do final.

A mesma lógica acima é aplicada à resolução dos valores do ano, com uma diferença na precedência de verificação da data de início, que neste caso envolve a verificação do valor do mês e do dia (por exemplo: para ambos os exemplos "do dia 12 de março até dia 2 de fevereiro de 2019 "e" de 03 de março a 01 de março de 2019 "=> o ano para a data de início seria 2019 -1 = 2018).

Após a conclusão da resolução parcial, um objeto de data (TempoDate) é retornado ao programa de chamada, contendo funções de formatação para converter seu conteúdo em objetos de data padrão em java (nesse caso, no objeto LocalDate).

### 3.2 Analisador Principal
O trabalho do MainParser é buscar todas as instâncias de data presentes em um texto e reconhecíveis pelo TemporalTagger. A partir da versão 1, o analisador simplesmente retorna as instâncias de data encontradas pelo DFS sem tentar qualquer tipo de resolução parcial. Resolver datas parciais em textos grandes é, na verdade, um negócio complicado. Eles exigem um certo nível de conhecimento do contexto da data para deduzir os parâmetros ausentes. Além de encontrar uma alternativa confiável para encontrar os valores implícitos, o TemporalTagger retorna as datas parciais como elas são e delega a sua conclusão para os seres humanos. Melhores soluções estão sob investigação e podem estar disponíveis em trabalhos futuros.

## 4. Casos Especiais: Quantidade de Datas e  Datas Cardeais
Datas cardinais referem-se a expressões de tempo feitas de unidades de tempo cardinal dentro de uma unidade externa (por exemplo, primeira semana do mês, primeiro dia do segundo semestre de 2016 ... etc). As datas de quantidade são as expressões de tempo que envolvem uma quantidade de tempo (valor numérico + unidade), uma data de referência e uma direção de cálculo (por exemplo, 3 dias e 4 semanas antes, 5 meses após ... etc.). Analisar os dois tipos de séries requer o uso de algum tipo de calculadora para evitar restringir o alcance de tais expressões e a variedade de unidades de tempo que ele pode manipular.
<br><br>Para o propósito mencionado acima, dois novos tipos de estados finais foram criados, com uma função de análise (conversão) na forma de um programa cumulativo para cada tipo de série. Para entender esse padrão de análise e computação, vamos dar uma olhada em um exemplo de análise de uma série cardinal: "o terceiro dia da segunda semana de dezembro". Quando um primeiro número cardinal é encontrado, ele é armazenado em uma variável numérica chamada cardinalNb. Quando a unidade correspondente de tal variável é encontrada, é adicionado também, o valor numérico inicial, a uma lista de cardinais. Este processo é realizado enquanto a série cardinal continua. Quando a string "December" é encontrada, ela é analisada como um valor de data padrão, fornecendo o objeto de data (01-12-2018). Finalmente, cada nó (e unidade de tempo correspondente) que pode fazer parte de uma série cardinal é vinculado a um CardinalFinalState para processamento.
<br><br>
Neste estado final, a resolução das unidades cardeais começa das camadas exteriores para as interiores. Para cada nova camada, sua taxa de conversão em referência ao seu predecessor é calculada. No exemplo dado, a camada externa é semana, o dia interno e sua taxa de conversão é 7 (há 7 dias em uma semana). Essa taxa é usada para garantir um aumento da quantidade de camada externa, se houver necessidade (caso do oitavo dia da semana se torne o primeiro dia da semana seguinte). As funções auxiliares convertem cada quantidade e unidade em um valor de data, e a data de início de cada camada externa é usada como uma data de referência para a segunda.
<br><br>As séries de quantidade seguem o mesmo padrão. Seu processamento é significativamente mais fácil, pois envolvem operações de adição simples, fazendo uso de funções de tempo Java já existentes.

