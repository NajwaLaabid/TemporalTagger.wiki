Este tutorial contém ideias que não chegaram ao TemporalTagger v1, mas que expandiriam o trabalho da biblioteca em versões futuras.

## 1. Novas Expressões de Data/Hora
Aqui estão algumas outras expressões de tempo que podem ser adicionadas ao TempoGraph (ou à biblioteca em geral, se elas forem impróprias para o grafo):
<br>
<table>
      <thead>
            <tr>
                  <th>Expressões de Data/Hora</th>
                  <th>Exemplo</th>
                  <th>Notas de Implementação</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>Dia da semana</td>
                  <td>Segunda-feira, terça-feira ... etc</td>
                  <td>Elas devem ser adicionadas como datas independentes (referente ao dia correspondente da semana atual) e vinculadas a "último" e "próximo" para as datas da semana anterior e da próxima, respectivamente.</td>
            </tr>
            <tr>
                  <td>Freqüência</td>
                  <td>Todos os dias, uma vez por mês, toda terceira sexta-feira do mês ...</td>
                  <td>As referências de tempo de frequência são constituídas por uma data de início, uma data de término e um intervalo a ser repetido (valor numérico + unidade). Por exemplo: uma vez por mês durante um ano => (início: hoje, fim: hoje + 1 ano, quantidade: (1, mês)), todas as segundas-feiras => (início: segunda-feira mais próxima até hoje, fim: final padrão um ano), quantidade: (7, dia)).</td>
            </tr>
            <tr>
                  <td>Tempo</td>
                  <td>1 hora, às 2h30min, 24 horas a partir de agora...</td>
                  <td>Os valores de tempo podem ser mesclados com analisadores de data ou tratados como valores de análise independentes.</td>
            </tr>
            <tr>
                  <td>Datas especiais adicionais</td>
                  <td>Feriados religiosos e nacionais, referências especiais de dias / horários na cultura popular (happy hour) ...</td>
                  <td>Este tipo de expressões de tempo deve ser adicionado diretamente ao TempoGraph junto com sua lógica de análise.</td>
            </tr>
      </tbody>
</table>

## 2. Novos Analisadores
Analisadores são o que faz o TemporalTagger se destacar entre outros marcadores temporais. A primeira versão da biblioteca propõe dois analisadores (PeriodParser e MainParser). Abaixo estão ideias para outros analisadores e os propósitos que eles podem servir:
<br>
<table>
      <thead>
            <tr>
                  <th>Analisador</th>
                  <th>Propósito</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>Analisador Temporal</td>
                  <td>Tentaria analisar entidades de data e hora. Onde apenas uma data é encontrada, "00h00" seria anexada às datas iniciais e "23h59" às datas finais. Um algoritmo de resolução será desenvolvido para quando o tempo estiver disponível sem datas.</td>
            </tr>
            <tr>
                  <td>Analisador de Frequência</td>
                  <td>Expressões de horário com um parâmetro de frequência (por exemplo, toda segunda-feira por 4 semanas, todas as outras quintas, uma vez por ano, etc.) podem exigir um analisador próprio, pois não se traduzem em um período ou objeto de data. Alternativamente, sua representação pode ser unificada com os outros tipos de datas, de modo que o analisador principal possa ser completo e capaz de recuperar todas as instâncias de data de um texto por conta própria.</td>
            </tr>
            <tr>
                  <td>Analisador de Período Alternativo</td>
                  <td>Outros algoritmos de mesclagem de período a período podem ser desenvolvidos (por exemplo, mesclando todas as datas encontradas em um texto em um único período, em vez de retornar um erro quando mais de duas datas são encontradas, como faz atualmente o PeriodParser). Para cada algoritmo, um analisador diferente poderia ser criado para fornecer mais opções aos usuários do TemporalTagger.</td>
            </tr>
      </tbody>
</table>

## 3. Melhorias no algoritmo

### Resolução parcial para o MainParser:

Quando um texto tem duas datas no máximo, a resolução dos componentes de data parcial ou inferida é simples: os valores omissos podem ser inferidos da data de acompanhamento e / ou da data de referência geral do texto. Quanto maior o texto cresce, mais expressões de tempo é provável que ele contenha e mais complexas e entrelaçadas seriam as suas implicações. Para ilustrar essa complexidade, vamos considerar o seguinte exemplo:
<br> <br> "Na noite de 15 de dezembro de 1856, o viajante começou sua jornada para o norte, através de um caminho que foi descoberto em outubro de 1365 e usado desde então. No dia 20 do mesmo mês, ele chegou a sua primeira parada em uma aldeia perto do mar ". Um algoritmo de resolução que não conheça o contexto das datas pode erroneamente resolver a data parcial "20 do mesmo mês" para "20 de outubro de 1365". Exemplos como esses são abundantes e, até o momento, nenhuma solução consistente para extrair os valores implicados foi encontrada. Futuras versões da TemporalTagger devem ter como objetivo adicionar este recurso para tornar o trabalho da biblioteca completo em seu domínio.

### Melhorando as complexidades do tempo e do espaço da TemporalTagger

Como mencionado no tutorial de algoritmo, a TemporalTagger se baseia-se em grafos e usa um DFS simples para o seu percurso. Melhorias no algoritmo do TemporalTagger devem investigar a possibilidade de acelerar o percurso do grafo e reduzir o uso de memória em toda a biblioteca.


