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
    <td>   Connected   domination number (Ɣc)   </td>
    <td>   Diameter (diam)   </td>
    <td>   Density (Ɗ)   </td>
  </tr>
  <tr>
    <td>   Girth (ɡ)</td>
    <td></td>
    <td></td>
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
    <td>Largest A-eigenvalue (λ₁)</td>
    <td>Largest D-eigenvalue (Θ₁)</td>
    <td>Estrada index (EE)</td>
  </tr>
  <tr>
    <td>Largest L-eigenvalue (μ₁)</td>
    <td>Largest DL-eigenvalue (λL₁)</td>
    <td>Signless Laplacian Energy (Eq)</td>
  </tr>
  <tr>
    <td>Largest Q-eigenvalue (q₁)</td>
    <td>Largest DQ-eigenvalue (λQ₁)</td>
    <td>Distance Energy (Ed)</td>
  </tr>
  <tr>
    <td>Largest N-eigenvalue (μⁿ₁)</td>
    <td>Second Largest M-eigenvalue, <br>with index 2</td>
    <td>Nullity (η)</td>
  </tr>
  <tr>
    <td>Largest S-eigenvalue (λ*₁)</td>
    <td>Number main M-eigenvalues,<br>M=A,D, Q or S</td>
    <td>Determinant of Matrix (detM), <br>M=A,L,Q, S, D, DL, DQ or N </td>
  </tr>
  <tr>
    <td>Rank matrix M (rankM),<br>M=A,L,Q,D or N</td>
    <td>Algebraic connectivity (ac)</td>
    <td>Matrix M Energy (EM),<br>M=A, L, Q, N, S, D, DL or DQ</td>
  </tr>
</tbody>
</table>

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
    <td>Some M-eigenvalue integer<br>M=A, L, Q, S, N, D, DL or DQ</td>
    <td>M-integral<br>M=A, L, Q, N, S, D, DL, or DQ</td>
  </tr>
  <tr>
    <td>M-integral<br>M=A, L, Q, N, S, D, DL, or DQ</td>
    <td>Matrix M is invertible<br>M= A, L, Q, N, D or S</td>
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
    <th colspan="2"><a href="https://divtable.com/converter/#where-the-matrix-m-can-be" target="_blank" rel="noopener noreferrer">Spectral *</a></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>M-Matrix<br>M= A, L, Q, N, D, S, LD, LQ</td>
    <td>M-Matrix<br>M= A, L, Q, N, D, S, LD, LQ</td>
  </tr>
  <tr>
    <td>M-Matrix<br>M= A, L, Q, N, D, S, LD, LQ</td>
    <td>Mains M-eigenvalues<br>M= A, D, Q or S</td>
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

<table>
