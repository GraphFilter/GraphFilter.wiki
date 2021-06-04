# Invariants
Invariants are graph properties that depends only on the abstract structure, not on particular labeling or drawings of the graph. Examples include the number of vertices and the number of edges.
Here we list all the graph operations and invariants already inserted in the project, with the respective library used for implementation.

### Numeric Invariants
They can be used in the writing of (in)equations or after filtering, to study the output graphs.

<table>
  <tr align="center">
    <th colspan="3">Numeric Invariants</th>
  </tr>
  <tr>
    <th colspan="2">Structural</th>
    <th>Spectral</th>
  </tr>
  <tr>
    <td>Chromatic number </td>
    <td>Average degree</td>
    <td>Largest A-eigenvalue</td>
  </tr>
  <tr>
    <td>Number of vertices </td>
    <td>Vertex cover number</td>
    <td>Largest L-eigenvalue</td>
  </tr>
  <tr>
    <td>Number of edges </td>
    <td>Diameter</td>
    <td>Largest Q-eigenvalue</td>
  </tr>
  <tr>
    <td>Clique number </td>
    <td>Radius</td>
    <td>Largest D-eigenvalue</td>
  </tr>
  <tr>
    <td>Independence number </td>
    <td>Number of components</td>
    <td>Algebraic connectivity</td>
  </tr>
  <tr>
    <td>Total domination number </td>
    <td>Vertex connectivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Domination number </td>
    <td>Edge connectivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Connected domination number </td>
    <td>Wiener index</td>
    <td></td>
  </tr>
  <tr>
    <td>Matching number </td>
    <td>Estrada index</td>
    <td></td>
  </tr>
  <tr>
    <td>Minimum degree </td>
    <td>Nullity</td>
    <td></td>
  </tr>
  <tr>
    <td>Degree regularity </td>
    <td>Number of spanning trees</td>
    <td></td>
  </tr>
  <tr>
    <td>Maximum degree </td>
    <td>Density</td>
    <td></td>
  </tr>
</table>

To build the in(equations) the user can calculate the numeric invariants not only in the graph, but can also use the **line graph** and **complement** 

### Boolean Invariants
They can be used in the conditions or after filtering, to study the output graphs.

<table>
  <tr align="center">
    <th colspan="2">Boolean Invariants</th>
  </tr>
  <tr>
    <th>Structural</th>
    <th>Spectral</th>
  </tr>
  <tr>
    <td>Planar</td>
    <td>Some L-eigenvalue integer</td>
  </tr>
  <tr>
    <td>Connected</td>
    <td>Some A-eigenvalue integer</td>
  </tr>
  <tr>
    <td>Biconnected</td>
    <td>Some Q-eigenvalue integer</td>
  </tr>
  <tr>
    <td>Bipartite</td>
    <td>Some D-eigenvalue integer</td>
  </tr>
  <tr>
    <td>Eulerian</td>
    <td>A-integral</td>
  </tr>
  <tr>
    <td>Chordal</td>
    <td>L-integral</td>
  </tr>
  <tr>
    <td>Triangle-free</td>
    <td>Q-integral</td>
  </tr>
  <tr>
    <td>Regular</td>
    <td>D-integral</td>
  </tr>
  <tr>
    <td>Claw-free</td>
    <td>Largest A-eigenvalue is integer</td>
  </tr>
  <tr>
    <td>Tree</td>
    <td>Largest L-eigenvalue is integer</td>
  </tr>
  <tr>
    <td>Self-complementary</td>
    <td>Largest Q-eigenvalue is integer</td>
  </tr>
  <tr>
    <td>Cubic</td>
    <td>Largest D-eigenvalue is integer</td>
  </tr>
</table>

### Other Invariants
They are invariants that are neither numeric nor boolean, but can be used to study the graphs returned in the filtering.

<table>
  <tr align="center">
    <th colspan="2">Spectral</th>
  </tr>
  <tr>
    <td>Adjacency Matrix</td>
    <td>Signless Laplacian Spectrum</td>
  </tr>
  <tr>
    <td>Incidence Matrix</td>
    <td>Normalized Laplacian Spectrum</td>
  </tr>
  <tr>
    <td>Laplacian Matrix</td>
    <td>Distance Spectrum</td>
  </tr>
  <tr>
    <td>Signless Laplacian Matrix</td>
    <td>Adjacency Eigenvectors</td>
  </tr>
  <tr>
    <td>Normalized Laplacian Matrix</td>
    <td>Laplacian Eigenvectors</td>
  </tr>
  <tr>
    <td>Distance Matrix</td>
    <td>Signless Laplacian Eigenvectors</td>
  </tr>
  <tr>
    <td>Adjacency Spectrum</td>
    <td>Q-integral</td>
  </tr>
  <tr>
    <td>Regular</td>
    <td>Distance Eigenvectors</td>
  </tr>
  <tr>
    <td>Laplacian Spectrum</td>
    <td>Normalized Laplacian Eigenvectors</td>
  </tr>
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
| Graph                |
