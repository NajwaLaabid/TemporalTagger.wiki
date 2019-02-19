This tutorial assumes that you are already familiar with the structure and algorithm of TemporalTagger. If you haven't done so already, please read the <a href="https://github.com/NajwaLaabid/TemporalTagger/wiki/How-the-algorithm-works">algorithm tutorial</a> before carrying on with your reading.
<br>Every new case to be added to TemporalTagger is either a new linguistic variation of an existing case (a synonym of some sort, like adding the expression "semana que passou" alongside "semana passada") or a completely new time expression (say for instance a commemorative date like "Dia do Tiradentes"). The main difference between the two is that the first case operates on the regex level alone, while the second one requires creating a new node altogether with its parsing logic and connections throughout the graph.

## 1. Adding a linguistic variation
### 1.1. Modify Regex of State:
Let's consider the example of adding support for "semana que passou" as a synonym of "semana passada". As "semana" is already a valid time expression on its own, the building of the graph requires creating a node for "semana" (meaning this week) another one with regex "passada" only (for last week) (this division is better explained in the <a href="https://github.com/NajwaLaabid/TemporalTagger/wiki/How-the-algorithm-works">algorithm tutorial</a>).
<br><br>Now since "passada" node must already exist in the graph, all we have to do is to add "que passou" to the regex of its node so that the program can recognize both as synonyms of one another. This step is rather simple, as long as you're careful with regex rules and a few tips applying to the regex used in TempoGraph specifically:
1. **Encode white spaces (\s):** encoding white spaces should preferably allow for one or more spaces each time there is one. Use the one-to-many quantifier "+" with any white space regex: \s+.
1. **Use word break (\b):** the word break ensures that the word parsed in the regex is an independent word (there is a space or end-of-line character before and after it) without consuming any white spaces. When a word ends or starts with an accented character, you will need to use the following look-ahead instead of the "\b" character: (?![a-zA-Z\d]) ("\b" fails when preceded or followed by latin accented characters).
1. **Use groups when appropriate:** <a href="https://www.regular-expressions.info/brackets.html">regex groups</a> are used to separate a part of the regex from the rest, either to allow retrieving a particular value later (like the group (\d) inside the regex "de\s+(\d)" allows retrieving the value of the digits alone), or to offer alternative values of more than a single character for a part of the regex (like the group (semana|mes) inside the regex "de\s+(semana|mes)"). For the purpose of adding "que passou" to the regex string, we should use the or operator "|" between "passada" and "que passou", and the group parentheses if we would like to separate both from the rest of the regex (like separating them from a common white space pattern before or after, resulting in the following regex "\s+(passada|que\s+que\+spassou)\s+").
1. **Be mindful of the trailing white spaces in the connection nodes:** as the algorithm completes dates based on index continuity (every part of a date needs to have a start index equal to the end index of its parent), special care should be given to the spaces connecting one string to the other. The convention in TempoGraph is that nodes capture these trailing spaces at their beginning. As such, our regex of "passada|\\s+que\\s+passou" would probably look as follows: "\\s+?(passada|que\\s+passou)\\b".

### 1.2 Test: 
The only way to ensure that your regex is working as intended is to test it independently and then as part of the graph. Testing the regex independently can be done through <a href="https://regex101.com/">regex testes</a> online. Testing the regex within the graph should be done through the <a href="https://smartbear.com/learn/automated-testing/what-is-automated-testing/">automatic testing</a> units in the test package. Do not forget to run the previous testing units as well when you're done (through the AllTests suite. Also add any additional test classes you created to the suite).

## 2. Adding a new time expression
### 2.1. Choose a file
Nodes are defined inside the package "src/model/node" in various classes depending on the category of dates they're attempting to parse. These categories were created to keep the file(s) containing the definition of nodes of a reasonable size. The package contains 3 categories in version 1: cardinal dates, quantity dates, and standard dates. Choose the category best fitting the node you want to create.
### 2.2. Create the node
Inside the correct file, you will need to instantiate a TempoNode variable with a descriptive name. Use the sample code below for your object creation:

<br>Overriding the computeDate function should be done with the aim to provide specific parsing logic to your new date unit. Here is an example of how node x fills in the data it needs from its regex/parsing logic.

Keep in mind the logical breakdown of the date structure adopted by TemporalTagger at this stage. Check if your date is not a sub-graph. Preferably, draw a decision tree of your addition with all its possible cases to see how many nodes you need to define. 

### 2.3. Add the node to the graph
<br>The aim is to identify all the connections that need to be made between the new node(s) and the rest of the graph. Once you're aware of these connections, all you have to do is to call the object you have created and connected to the corresponding nodes as shown below:

<br>The file TempoGraph is divided into various functions, each defining a single sub-graph. Check if your new node belongs to any of these graphs before thinking about creating your own function. The function names are descriptive of the graph they construct. 
<br>If you have created another node category file for your new date, do not forget to instantiate in the constructor of the graph class as follows:


### 2.4. Test
Much like linguistic variation additions, your new nodes should be tested at the level of the regex as well as the parsing logic through automated testing. Make sure to test every possible case of your new date, optionally in a separate test file, including positive and negative cases. If you opt for creating a test file, do not forget to add it to the test suite in AllTests, and run the said suite to make sure the previous dates are still working.




