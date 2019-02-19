TemporalTagger is made of 3 major components: a graph to model time expressions, a Reductor class to remove wrongly parsed dates, and Parsers to complete partial dates and format the output. 

## 1. The Graph and Depth-First Traversal:

### 1.1 TempoGraph:
TemporalTagger represents all the time expressions it handles as nodes in a graph. The graph in question could be likened to an automaton, making the library part of the family of temporal taggers relying on automata theory (other famous fashions of creating temporal taggers include using regex and BNF-grammar). The main difference between TempoGraph and a standard automaton is that while the latter processes data in the transition function, the graph carries the parsing logic in its nodes, and uses the transitions (or edges) to pass the results of parsing from one node to another in the form of a date object composed of day, month and year. In almost every other aspect, the general graph of TemporalTagger is an automaton with transitional states (representing the dates or parts of the dates to be parsed) and final states (signifying the completion of parsing of a date format, and occasionally having some parsing logic of their own). 

Constructing TempoGraph relies on the idea of splitting time expressions into logical regex-bound entities connected in sub-graphs for organisational purposes. To better illustrate this logic, here is a break-down of what a graph picking out month time expressions looks like: 

![monthtree 1](https://user-images.githubusercontent.com/17838639/50580092-0960c000-0e32-11e9-864b-8d353d549bde.png)

Other time expressions or units follow much of the same logic. Here is the sub-graph for parsing years for instance, followed by that of days:

![yeartree](https://user-images.githubusercontent.com/17838639/50580076-e3d3b680-0e31-11e9-9de2-2cb22fbd21ff.png)

![daytree](https://user-images.githubusercontent.com/17838639/50580087-fea62b00-0e31-11e9-8e61-21ba15ce9346.png)

Now the interesting feature of this implementation is that it allows various combinations of the nodes and sub-graphs to parse longer, more complicated dates. Appending the year sub-graph in the correct places of the month nodes would allow to parse months of specific years. When adding this newly merged graph to the day sub-graph, we are able to parse dates composed of all three elements (day, month and year) with various expressions and formats allowed for each unit. Following this logic, and adding other time units such as trimester, semester and week, we end up with the general graph shown below.

![generalgraph](https://user-images.githubusercontent.com/17838639/50580131-547ad300-0e32-11e9-8f08-ca9875a139b4.png)

### 1.2. Graph Traversal: Depth First Search
Depth First Search (known in short as DFS) is a commonly-used graph traversal algorithm. It was chosen to traverse Tempo's graph given the vertical nature of date parsing. After finding a day element, we would like to look for month and year values before trying additional time expressions at the same level as day. In graph/tree terminology, we say that we will look at the children of the current node before its neighbors, hence traversing the graph in depth-first. 

TemporalTagger implements a classic recursive DFS. The pseudo-code of the traversal is detailed below:
1. Start at the initial node (the head) of the graph.
1. Run the convert function of the current node.
1. If convert returns true, we have found the start element of a date, continue parsing. Else, return.
1. If the current node has children/connections, call the same recursive DFS function on every one of them in turn.
1. If the current node is a leaf/final state (meaning has no other children/connections), check if the date object it contains is not empty and append it to the list of results.

The above described code checks hence every promising path of the graph (i.e, every path containing the start of a possible date or time expression) and adds all the results found (the value of the date object at every final state reached) to a common array.

The first run of the recursive DFS is able to pick the first instance encountered of every type of dates. The non-recursive DFS takes out the strings of these dates from the original text and sends the remaining string to be searched for dates again. This operation is repeated until no more dates are found.

## 2. Reductor:
As mentioned above, a single time expression yields many parsed results, only one of which is complete. DFS alone cannot know if a date is complete or not; in fact, its role is precisely to return all the potential date expressions to be evaluated for completeness and correctness at a later stage performed by the Reductor. Taking an array of various date objects, the Reductor would look at any intersecting indexes and leave the ones with the widest range (meaning the largest date expression). 

The Reductor is called after a single run of recursive DFS. The original text of the user is stripped of the dates returned by the Reductor (i.e the correct and complete dates found in the text), before the remainder of the text is sent back to recursive DFS for another round of date-searching.


## 3. Parsers:
Parsers are the client calling points of the library. The idea behind parsers is to handle one additional layer of processing on behalf of programs using TemporalTagger. While a program might need a period with an initial and a final date (PeriodParser), another program might wish to receive all the dates of the text as they were found (MainParser). A third program might wish to use yet another period parser proposing a different resolution schema for partial-dates (could be made available in future versions).  To understand better the work of parsers, let us get a closer look at the two parsers of TemporalTagger v1: PeriodParser and MainParser.

### 3.1 Period Parser: 
PeriodParser works through its main function "parse", and requires instantiation beforehand. Parse expects to receive the user's text as an input, and optionally the reference date if it is to be different than today's date. Parse starts by calling the DFS class to receive the final list of complete dates. If the returned list contains a single date (expressed in the form of a period with the same start and end dates) that period is passed on to the relative date resolution function. If the list contains two dates, they are merged to give a period with the first start date of the first period and the end date of the second. The new period is then passed on to the resolution stage as well. If the list contains more than 3 dates, an error is found and the program returns the default date (set to be today's date).

In the partial-resolution stage, PeriodParser aims to complete any missing values for year and month in the period's start and end dates. The aim is to handle cases where these values are implied in relation to the reference date or the accompanying date. In sentences like "How are my sales on the 12th of this month?", the user implies that this month is the current month, without stating the value explicitly. Similarly, in sentences like "How are the company's purchases from the 7 to the 19 of May 2013", both the month and the year values of the start date are to be implied from the end date. Yet again in the example "Show me my transactions from the 05 until the 19 of June", it is understood that, in the absence of an explicit year value, the current year's value is to be used. 

As such, the partial-resolution algorithm works as follows:
1. If a month value is not found on either dates (start and end dates of a period) put the value of this month.
2. If a month value is found on the start date:
       - If the day value of the start date is greater than that of the end date, give the end date the value of start.month+1 (it is understood that the end date is of the following month for intervals like "from the 12 of december to the 2nd")
       - Else, give the end date's month the same values as the start's
3. If a month value is found on the end date:
       - If the day value of the start date is greater than that of the end date, give the start date the value of end.month-1.
       - Else, give the start date's month the same values as the end's.

The same logic as above is applied to resolving year values, with a difference in checking precedence of the start date, which in this case involves checking the month value as well as the day's (e.g: for both examples "from the 12 of March the 2nd of February 2019" and "from the 03 of March to the 01 of March 2019" => the year for the start date would be 2019 -1 = 2018).

After the partial-resolution is done, a date object (TempoDate) is returned to the calling program, containing formatting functions to translate its content into standard date objects in java (in this case, into LocalDate object).


### 3.2 Main Parser: 
The MainParser's job is to fetch all the date instances present in a text and recognizable to TemporalTagger. As of version 1, the parser simply returns the date instances found by the DFS without attempting any kind of partial-resolution. Resolving partial dates in large texts is in fact tricky business. They require a certain level of awareness of the context of the date to deduce the missing parameters. Short of finding a reliable alternative to finding the implied values, TemporalTagger returns the partial dates as they are, and delegates their completion to humans. Better solutions are under investigation, and might be available in future work. 

## 4. Special Cases: Quantity and Cardinal Dates
Cardinal dates refer to time expressions made of the cardinal of time units within an outer unit (e.g, first week of month, first day of the second semester of 2016...etc). Quantity dates are the time expressions involving a quantity of time (numerical value + unit), a reference date, and a direction of calculation (e.g 3 days and four weeks before, 5 month after...etc). Parsing both types of series requires the use of some sort of calculator to avoid restraining the span of such expressions and the variety of time units it can handle. 

For the purpose mentioned above, two new types of final states were created, with a parsing (convert) function in the form of a cumulative program for each type of series. To understand such parsing and computation pattern, let us look at an example of parsing a cardinal series: "the third day of the second week of the December". When a first cardinal number is found, it is stored in a numerical variable called cardinalNb. When the corresponding unit of the said variable is found, it is added, a long side the initial numerical value, to a list of cardinals. This process is carried on as long as the cardinal series continues. When the string "December" is encountered, it is parsed as a standard date value, giving the date object (01-12-2018). Finally, each node (and corresponding time unit) that can be part of a cardinal series is linked to a CardinalFinalState for computation.

In this final state, resolving cardinal units starts from outer layers to inner ones. For every new layer, its conversion rate in reference to its predecessor is computed. In the given example, the outer layer is week, the inner one day, and 
their conversion rate is 7 (there are 7 days in a week). This rate is used to ensure an increase of the quantity of outer layer if there is ever need for it (case of 8th day of the week should become the first day of the following week). Helper functions translate each quantity and unit into a date value, and the start date of each outer layer is used as a reference date to the second. 

The quantity series follow the same pattern. Their computation is notably easier, as they involve simple addition operations making use of already existing Java time functions.  





