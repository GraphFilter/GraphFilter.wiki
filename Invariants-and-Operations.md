# Invariants
Invariants are graph properties that depends only on the abstract structure, not on particular labeling or drawings of the graph. Examples include the number of vertices and the number of edges.
Here we list all the graph operations and invariants already inserted in the project, with the respective library used for implementation.

## Numeric Invariants
They can be used in the writing of (in)equations or after filtering, to study the output graphs.
<table>
<thead>
  <tr>
    <th colspan="6"><h4>Structural</h4></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td> Chromatic number (χ)</td>
    <td>   Matching number (ν)</td>
    <td>   Radius (r)</td>
  </tr>
  <tr>
    <td>   Number of   vertices (n)   </td>
    <td>   Number of components (w)   </td>
    <td>   Vertex   connectivity (ϰ)   </td>
  </tr>
  <tr>
    <td>   Number of edges (Е)   </td>
    <td>   Degree regularity (dᵣ)   </td>
    <td>   Edge connectivity (λ)</td>
  </tr>
  <tr>
    <td>   Clique number (ω)</td>
    <td> Maximum degree (Δ)</td>
    <td>   Minimum edge cover number (mec)  </td>
  </tr>
  <tr>
    <td>   Independence   number (⍺)  </td>
    <td>   Minimum degree (ẟ)  </td>
    <td>   Number of   triangles (Τ)  </td>
  </tr>
  <tr>
    <td>   Total domination   number (Ɣₜ)    </td>
    <td>   Average degree (dₐ)   </td>
    <td>   Wiener Index (W)   </td>
  </tr>
  <tr>
    <td>   Domination number (Ɣ)   </td>
    <td>   Vertex cover number (τ)   </td>
    <td>   Number of Spanning trees (ʈ)   </td>
  </tr>
  <tr>
    <td>   Girth (ɡ)   </td>
    <td>   Diameter (diam)   </td>
    <td>   Density (Ɗ)   </td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="3">Spectral</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Largest M-eigenvalue<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
    <td>2th Largest M-eigenvalue<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
    <td>Smallest M-Eigenvalue<br><br>M=A, Q, N, S, D, DL, DQ, E</td>
  </tr>
  <tr>
    <td>M-Energy<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
    <td>Algebraic connectivity (ac)</td>
    <td>Estrada Index (EE)</td>
  </tr>
  <tr>
    <td>Nullity (η)</td>
    <td>Number main M-eigenvalue<br><br>M=A, D, Q, S</td>
    <td>Rank M- matrix<br><br>M=A, L, Q, D, N</td>
  </tr>
  <tr>
    <td>Determinant M<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>

The definition of M matrices can be found in [Dictionary Matrix M](https://github.com/GraphFilter/GraphFilter/wiki/Dictionary#matrix-m).

To build the in(equations) the user can calculate the numeric invariants not only in the graph, but can also use the **line graph** and **complement** 

## Boolean Invariants
They can be used in the conditions or after filtering, to study the output graphs.

<table>
<thead>
  <tr>
    <th colspan="4">Structural</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Planar</td>
    <td>Regular</td>
    <td>Connected</td>
    <td>Triangle-free</td>
  </tr>
  <tr>
    <td>Biconnected</td>
    <td>Tree</td>
    <td>Bipartite</td>
    <td>Bull-free</td>
  </tr>
  <tr>
    <td>Self-complementary</td>
    <td>Eulerian</td>
    <td>Regular Transmission</td>
    <td>Claw-free</td>
  </tr>
  <tr>
    <td>Chordal</td>
    <td>Has bridge</td>
    <td>Is threshold</td>
    <td>Cubic</td>
  </tr>
</tbody>
</table>


<table>
<thead>
  <tr>
    <th colspan="2"><a href="https://divtable.com/converter/#where-the-matrix-m-can-be">Spectral *</a></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Some M-eigenvalue integer<br><br>M=A, L, Q, S, N, D, DL or DQ</td>
    <td>M-integral<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
  </tr>
  <tr>
    <td>Largest M-eigenvalue is integer<br><br>M=A, L, Q, N, S, D, DL, DQ, E</td>
    <td>Matrix M is invertible<br><br>M=A, L, Q, N, S, D, E</td>
  </tr>
</tbody>
</table>

## Other Invariants
They are invariants that are neither numeric nor boolean, but can be used to study the graphs returned in the filtering.

<table>
<thead>
  <tr>
    <th colspan="2">Structural</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Dominating Set</td>
    <td>Eigenvector Centrality</td>
  </tr>
  <tr>
    <td>Maximum Clique</td>
    <td>Closeness Centrality</td>
  </tr>
  <tr>
    <td>Minimum edge cover (set)</td>
    <td>Betweeness Centrality </td>
  </tr>
  <tr>
    <td>Maximum Matching Set</td>
    <td>Harmonic Centrality</td>
  </tr>
  <tr>
    <td>Maximum Independent Set</td>
    <td>Transmission</td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2"><a href="https://divtable.com/converter/#where-the-matrix-m-can-be">Spectral *</a></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Spectrum M<br><br>M= A, L, Q, N, D, S, DL, DQ, E</td>
    <td>M-Matrix<br><br>M= A, I, L, Q, N, D, S, DL, DQ, E</td>
  </tr>
  <tr>
    <td>Eigenvectors<br><br>M= A, L, Q, N, D, S, DL, DQ, E</td>
    <td></td>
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

## Graph Operations
These are basic operations that are applied to a single graph and return another graph.

<table>
<thead>
  <tr>
    <th colspan="2">Graph Operations</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Complementary Graph</td>
    <td>Line Graph</td>
  </tr>
  <tr>
    <td>Clique Maximal</td>
    <td>Graph</td>
  </tr>
</tbody>
</table>

------

> ##### Where the matrix M can be:
> - A: Adjacency
> - L: Laplacian
> - Q: Signless Laplacian
> - N: Normalized Laplacian 
> - D: Distance
> - DL: Distance Laplacian
> - DQ: Distance Signless Laplacian
> - S: Seidel
> - E: Eccentricity

The definitions is available on [Dictionary Matrix M](https://github.com/GraphFilter/GraphFilter/wiki/Dictionary#matrix-m).
<table>
