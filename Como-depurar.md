Este tutorial oferece algumas dicas sobre onde procurar por bugs se eles ocorrerem no TemporalTagger, bem como uma apresentação de alguns recursos da biblioteca para facilitar a depuração.

# 1. Declarações de impressão

A biblioteca oferece a possibilidade de rastrear toda a sua execução, fornecendo instruções de impressão prontas em partes importantes do programa. Para ativar a declaração, altere o valor da variável correspondente mostrada na tabela abaixo (as variáveis ​​são definidas em Constant.java). As funções de impressão são tratadas pela classe TempoLogger.
<br>
<table>
      <thead>
            <tr>
                  <th>Variável</th>
                  <th>Localização das impressões</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>DEBUG_NODE</td>
                  <td>Dentro dos nós do grafo. Imprime informações sobre o nó atual que passou pela análise de regex.</td>
            </tr>
            <tr>
                  <td>DEBUG_DFS</td>
                  <td>Imprime a execução passo a passo do DFS. As declarações incluem o nó atual, se o nó é um estado final e o número de filhos que devem ser visitados em seguida.</td>
            </tr>
            <tr>
                  <td>DEBUG_REDUCTOR</td>
                  <td>Imprime a lista de datas recebidas pelo Redutor em vários estágios do algoritmo.</td>
            </tr>
            <tr>
                  <td>DEBUG_PERIOD_PARSER</td>
                  <td>Imprime a lista de datas em vários estágios de formatação e resolução parcial no analisador.</td>
            </tr>
            <tr>
                  <td>DEBUG_FINAL_STATES</td>
                  <td>Imprime as principais variáveis ​​recebidas em um estado final junto com suas alterações, se o estado contiver uma lógica de análise.</td>
            </tr>
      </tbody>
</table>

# 2. Principais lugares onde procurar por bugs

Os locais mais prováveis ​​para erros ocorrem são os seguintes:
<br><br>
1. ** Regex, especialmente quando se trata de espaços em pontos de transição **: a primeira coisa a verificar, através das instruções de impressão mencionadas acima, é se o programa está localizando as strings corretas no texto fornecido. Se não for, tenha cuidado com os espaços no final do regex atual, o anterior e o próximo. Lembre-se de que a análise de regex verifica a continuidade da string de datas com base em índices.
1. * * ** Lógica de análise dentro dos nós **: o código dado à sua função converter faz exatamente o que você espera que faça? Se você está retirando algum dado da regex, está trabalhando com o grupo certo? Você lidou com casos importantes no desenvolvimento dessa lógica de análise? Use instruções de impressão ou intervalos de depuração para investigar claramente o que seus nós estão fazendo. Se você precisa lidar com casos complexos, pense em criar / usar funções auxiliares no TempoUtil.
1. ** As conexões dos nós no grafo **: certifique-se de conectar seus nós nos lugares certos. Esteja ciente das cópias profundas e superficiais em java (mais informações <a href=""> aqui </a>). Copiar um objeto atribuindo seu valor a uma variável do mesmo tipo criaria apenas um link adicional para a variável original. Em outras palavras, não há nós duplicados no grafo; Se você deseja ter um, você deve criar outra nova variável.
1. * * ** O DFS e o Redutor **: estes são os menos propensos a ter erros, porque sua lógica é bastante simples e eles foram testados exaustivamente e usados ​​em vários níveis do desenvolvimento do TemporalTagger. Ainda assim, não faria mal dar uma olhada em ambos: classes e nas declarações impressas, especialmente se você estiver trabalhando para adicionar novos casos ou expandir os recursos da biblioteca de alguma forma.

# 2. Teste Automático

TemporalTagger vem com um conjunto de casos de teste automáticos cobrindo os casos de teste de cada tipo de data por si só e misturado com outros formatos de data. Esta suíte deve ser mantida sempre que novos casos e / ou recursos forem adicionados à biblioteca. Se a biblioteca falhar em um texto específico, criar um caso de teste correspondente, talvez com um conteúdo de depuração mais simples / fácil, pode ser um bom começo. Depois de resolver o problema, o caso de teste seria salvo para novas execuções. Executar o conjunto de testes inteiro da classe AllTests após cada sessão de depuração também é aconselhável.


