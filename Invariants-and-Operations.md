# Invariants
Invariants are graph properties that depends only on the abstract structure, not on particular labeling or drawings of the graph. Examples include the number of vertices and the number of edges.
Here we list all the graph operations and invariants already inserted in the project, with the respective library used for implementation.

### Numeric Invariants
They can be used in the writing of (in)equations or after filtering, to study the output graphs.
<table>
<thead>
  <tr>
    <th colspan="2"> Estrutural</th>
    <th> Espectral </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td> Chromatic number </td>
    <td> Maximum degree </td>
    <td> Largest M-eigenvalue   </td>
  </tr>
  <tr>
    <td>   Number of   vertices   </td>
    <td>   Minimum degree   </td>
    <td>   Estrada index   </td>
  </tr>
  <tr>
    <td>   Number of edges   </td>
    <td>   Average degree   </td>
    <td>   Number of main M-eigenvalues   </td>
  </tr>
  <tr>
    <td>   Clique number   </td>
    <td>   Vertex cover number   </td>
    <td>   Second Largest M-eigenvalue   </td>
  </tr>
  <tr>
    <td>   Independence   number   </td>
    <td>   Diameter   </td>
    <td>   Nullity   </td>
  </tr>
  <tr>
    <td>   Total domination   number    </td>
    <td>   Radius   </td>
    <td>   Rank of matrix M   </td>
  </tr>
  <tr>
    <td>   Domination number   </td>
    <td>   Vertex   connectivity   </td>
    <td>   Algebraic   connectivity   </td>
  </tr>
  <tr>
    <td>   Connected   domination number   </td>
    <td>   Edge connectivity   </td>
    <td>   M-Energy   </td>
  </tr>
  <tr>
    <td>   Girth   </td>
    <td>   Minimum edge   cover number   </td>
    <td>   Determinant of   matrix M   </td>
  </tr>
  <tr>
    <td>   Matching number   </td>
    <td>   Number of   triangles   </td>
    <td>       </td>
  </tr>
  <tr>
    <td>   Number of components   </td>
    <td>   Wiener Index   </td>
    <td>       </td>
  </tr>
  <tr>
    <td>   Degree regularity   </td>
    <td>   Number of Spanning   trees   </td>
    <td>       </td>
  </tr>
  <tr>
    <td>       </td>
    <td>   Density   </td>
    <td>       </td>
  </tr>
  <tr>
     <td colspan="3">Wherte M can be the matrices: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
  </tr>
</tbody>
</table>

To build the in(equations) the user can calculate the numeric invariants not only in the graph, but can also use the **line graph** and **complement** 

### Boolean Invariants
They can be used in the conditions or after filtering, to study the output graphs.

<table>
<thead>
  <tr>
    <th colspan="2">   Estrutural   </th>
    <th>   Espectral*   </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Planar</td>
    <td>   Regular   </td>
    <td>   Some M-eigenvalue integer    </td>
  </tr>
  <tr>
    <td> Connected    </td>
    <td>   Claw-free   </td>
    <td>   A-integral   </td>
  </tr>
  <tr>
    <td> Biconnected    </td>
    <td>   Tree   </td>
    <td>   Largest   M-eigenvalue is integer   </td>
  </tr>
  <tr>
    <td>   Bipartite    </td>
    <td>   Self-complementary   </td>
    <td>   Matrix M is   invertible   </td>
  </tr>
  <tr>
    <td>   Eulerian    </td>
    <td>   Cubic    </td>
    <td>       </td>
  </tr>
  <tr>
    <td>   Chordal    </td>
    <td>   Has bridge   </td>
    <td>       </td>
  </tr>
  <tr>
    <td>   Triangle-free   </td>
    <td>   Regular   transmission   </td>
    <td>       </td>
  </tr>
  <tr>
    <td colspan="3">Wherte M can be the matrices: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
  </tr>
</tbody>
</table>

### Other Invariants
They are invariants that are neither numeric nor boolean, but can be used to study the graphs returned in the filtering.

<table>
<thead>
  <tr>
    <th>Espectrais </th>
    <th>Estruturais</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>M-Matrix </td>
    <td>Dominating Set</td>
  </tr>
  <tr>
    <td>M-Spectrum</td>
    <td>Maximum Matching Set</td>
  </tr>
  <tr>
    <td>M-Eigenvectors</td>
    <td>Maximum Clique</td>
  </tr>
  <tr>
    <td> </td>
    <td>Maximum Independent Set</td>
  </tr>
  <tr>
    <td> </td>
    <td>Minimum edge cover (set)</td>
  </tr>
  <tr>
    <td colspan="3">Wherte M can be the matrices: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
  </tr>
</tbody>
</table>

## Operations
### Math Operations
You can also use several usual functions in mathematics:

| Trigonometric |  Basic     | Functions         | Utils      | Logic     | Constants |  Symbols              |
| :-------      | :-------   |  :-------         |  :-------  |  :------- | :-------  | :-------              |
| Sine          |  Sum       | Natural Logarithm | Floor      | AND       | PI        | Equal                 |
| Cosine        | Subtraction| Logarithm         | Ceiling    | OR        |           | Different             |
| Tangent       | Division   | Square Root       | Modulus    |           |           | Less Than             |
|               | Product    | Modulus           |            |           |           | Greater Than          |
|               | Power      |                   |            |           |           | Less or Equal Than    |
|               |            |                   |            |           |           | Greater or Equal Than |

### Graph Operations
These are basic operations that are applied to a single graph and return another graph.
|Graph Operations      |
|:--------             |
| Complementary Graph  |
| Line Graph           |
| Clique Maximal       |
| Graph                |
