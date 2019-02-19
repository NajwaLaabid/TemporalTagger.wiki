This tutorial offers some tips on where to look for bugs if they were to occur in TemporalTagger, as well as a presentation of a few features of the library meant to facilitate debugging.

# 1. Print Statements

The library offers the possibility of tracing its entire execution, by providing ready print statements in key parts of the program. To turn the said statement on, change the value of the corresponding variable shown in the table below (the variables are defined in Constant.java). The printing functions are handled by the TempoLogger class. 

<table>
      <thead>
            <tr>
                  <th>Variable</th>
                  <th>Location of Print Statements</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>DEBUG_NODE</td>
                  <td>Inside the nodes of the graph. Prints information about the current node that passed the regex parsing.</td>
            </tr>
            <tr>
                  <td>DEBUG_DFS</td>
                  <td>Prints the step-by-step execution of the DFS. Statements include the current node, whether the node is a final state, and the number of children expected to be visited next.</td>
            </tr>
            <tr>
                  <td>DEBUG_REDUCTOR</td>
                  <td>Prints the list of dates received by the reductor at various stages of the algorithm.</td>
            </tr>
            <tr>
                  <td>DEBUG_PERIOD_PARSER</td>
                  <td>Prints the list of dates at various stages of formatting and partial-resolution within the parser</td>
            </tr>
            <tr>
                  <td>DEBUG_FINAL_STATES</td>
                  <td>Prints the key variables received in a final state along with their changes if the state contains a parsing logic.</td>
            </tr>
      </tbody>
</table>

# 2. Key places where to look for bugs

The most likely places for bugs to occur are the following:
1. **Regex, especially when involving spaces at transition points**: the very first thing to check, through the print statements mentioned above, is if the program is locating the right strings in the given text. If it is not, be careful with the spaces at the end of the current regex, the previous one, and the next one. Remember that the regex parsing checks for the continuity of the date string based on indices. 
1. **Parsing logic within the nodes**: Is the code given to your convert function doing exactly what you expect it to do? If you are taking any data from the regex, are you working with the right group? Did you handle corner cases in your development of this parsing logic? Use print statements, or a debugger's breaks, to investigate clearly what your nodes are doing. If you need to handle complex corner cases, think about creating/using helper functions in TempoUtil.
1. **The nodes' connections in the graph**: make sure you connected your nodes in all the right places. Be specifically aware of deep vs shallow copying in java (more info <a href="">here</a>). Copying an object by assigning its value to a variable of the same type would only create an additional link to the original variable. In other words, there are no duplicate nodes in the graph; if you wish to have one, you should create another variable altogether. 
1. **The DFS and The Reductor**: these are the least likely to have bugs, because their logic is rather simple and they have been tested thoroughly and used at various levels of the development of TempoTime. Still, it wouldn't hurt to have a look at both classes and their print statements, especially if you're working on adding new cases or expanding the library features in any way.

# 3. Automatic Testing

TempoTime comes with a suite of automatic test cases covering usages of every date type alone and mixed with other date formats. This suite should be kept to date whenever new cases and/or features are added to the library. If the library fails on a specific text, creating a corresponding test case, maybe with a simpler/easier to debug content, could be a good start. After resolving the problem, the test case would be saved for further runs. Running the entire test suite from the AllTests class after every debugging session is also advisable.
