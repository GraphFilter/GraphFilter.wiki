


# Conditions

Conditions utilizes [Boolean Invariants](https://github.com/GraphFilter/GraphFilter/wiki/Invariants-and-Operations#boolean-invariants) to filter the graphs. You can mark a condition as:
- `True` if you want that condition to be satisfied
- `False`, if you want the condition to not be satisfied;
- `Unchecked`, so that condition will be irrelevant in the filter.

# Method
The program disposes of two types of filtering: [Filter Graphs](#filter-graphs) and [Find Counterexample](#find-counterexample).

- **Filter Graphs** will analyze each graph and discard from the result list those that do not satisfy the conditions
- **Find Counterexample** will stop the search in the first graph that does not satisfy the conditions

# Graph Files
The program filter graphs in the Graph6 format, that stores undirected graphs in a compact manner, using only printable ASCII characters. Files in this format have text type and contain one line per graph. 

The program reads these graphs from a `.txt` or `.g6` file formats.

### Sources
You don't need to know how the format works. You can use websites to create it for you or let you download already-made lists of graphs. For example:
* [House of graphs](https://hog.grinvin.org/MetaDirectory.action)
* [Database from Brendan D. McKay](http://users.cecs.anu.edu.au/~bdm/data/graphs.html)  
 