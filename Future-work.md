This tutorial contains ideas that did not make it to TemporalTagger v1 but would expand the work of the library greatly in future versions.

## 1. New Time Expressions
Here are a few other time expressions that can be added to TempoGraph (or to the library in general if they're unfit for the graph):
<br>
<table>
      <thead>
            <tr>
                  <th>Time Expression</th>
                  <th>Example</th>
                  <th>Notes for Implementation</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>Day of week</td>
                  <td>Monday, Tuesday...etc</td>
                  <td>These should be added as stand-alone dates (refering to the corresponding day of the current week), and linked to "last" and "next" for dates of the previous and next weeks respectively</td>
            </tr>
            <tr>
                  <td>Frequency</td>
                  <td>Every day, once per month, every third friday of the week...</td>
                  <td>Frequency time references are made up of a start date, an end date, and an interval of repetition (numerical value + unit). E.g: once per month for a year => (start: today, end: today + 1 year, quantity:(1, month)), every monday => (start: closest Monday to today, end: default end (e.g, one year), quantity: (7, day)). </td>
            </tr>
            <tr>
                  <td>Time</td>
                  <td>1 hour, at 2h30min, 24 hours from now...</td>
                  <td>Time values could be merged with date parsers or treated as stand-alone parsing values.</td>
            </tr>
            <tr>
                  <td>Additional Special Dates</td>
                  <td>Religious and national holidays, special days/time references in popular culture (happy hour)...</td>
                  <td>This type of time expressions should be added directly to TempoGraph along with their parsing logic. </td>
            </tr>
      </tbody>
</table>

## 2. New Parsers
Parsers are what makes TemporalTagger stand out among other temporal taggers. The first version of the library proposes two parsers (PeriodParser and MainParser). Below are ideas for other parsers and the purposes they can serve:
<br>
<table>
      <thead>
            <tr>
                  <th>Parser</th>
                  <th>Purpose</th>
            </tr>
      </thead>
      <tbody>
            <tr>
                  <td>Time Parser</td>
                  <td>Would attempt to parse datetime entities. Where only a date is encountered, "00h00" would be appended to the initial dates and "23h59" to the final dates. A resolution algorithm will be developed for when time is available with no dates.</td>
            </tr>
            <tr>
                  <td>Frequency Parser</td>
                  <td>Time expressions with a frequency parameter (e.g, every monday for 4 weeks, every other thursday, once a year...etc) might require a parser of their own, as they do not translate to a period or a date object. Alternatively, their representation can be unified with the other date types so the main parser can be complete and able to retrieve all date instances from a text on its own.</td>
            </tr>
            <tr>
                  <td>Alternative Period Parser</td>
                  <td>Other date-to-period merging algorithms could be developed (for instance, merging all the dates found in a text into a single period, instead of returning an error when more than two dates are found as does PeriodParser currently).For each algorithm, a different parser could be created to give more options to the users of TemporalTagger.</td>
            </tr>
      </tbody>
</table>

## 3. Improvements to the algorithm

### Partial-Resolution for MainParser:
When a text has two dates at most, resolving the partial or inferred date components is straightforward: the missing values can be implied from the accompanying date and/or the general reference date of the text. The larger the text grows, the more time expressions it is likely to contain, and the more complex and intertwined its implications would be. To illustrate this complexity, let us consider the following example:
<br><br>"On the night of the 15th of December 1856, the traveler began his journey north, through a path that was discovered on October 1365 and well-used ever since. On the 20th of the same month, he arrived to his first stop at a village near the sea.". A resolution algorithm unaware of the context of the dates might mistakenly resolve the partial date "20th of the same month" to "the 20th of October 1365". Examples like these are abundant, and so far no consistent solution to extract the implicated values has been found. Future versions of TemporalTagger should aim to add this feature to make the library's work complete in its domain.

### Improving the Time and Space complexities of TemporalTagger
As mentioned in the algorithm tutorial, TemporalTagger rests on top of a graph and uses a plain DFS for its  traversal. Improvements to the algorithm of TemporalTagger should investigate the possibility of speeding up the graph traversal and reducing the usage of memory throughout the library.



