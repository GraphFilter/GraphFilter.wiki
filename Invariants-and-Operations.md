# Invariants
Invariants are graph properties that depends only on the abstract structure, not on particular labeling or drawings of the graph. Examples include the number of vertices and the number of edges.
Here we list all the graph operations and invariants already inserted in the project, with the respective library used for implementation.

### Numeric Invariants
They can be used in the writing of (in)equations or after filtering, to study the output graphs.
<table>
<thead>
  <tr>
    <th colspan="3">Structural</th>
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
  <tr>
    <td colspan="3">Spectral</td>
  </tr>
  <tr>
    <td> Largest A-eigenvalue  (λ₁)</td>
    <td>Algebraic connectivity (ac)</td>
    <td>Rank Adjacency matrix (rankA)</td>
  </tr>
  <tr>
    <td> Largest L-eigenvalue (μ₁)</td>
    <td>Estrada index (EE)</td>
    <td>Rank Laplacian Matrix (rankL)</td>
  </tr>
  <tr>
    <td> Largest Q-eigenvalue (q₁)</td>
    <td>Nullity (η)</td>
    <td>Rank Signless Laplacian (rankQ)</td>
  </tr>
  <tr>
    <td> Largest N-eigenvalue (μⁿ₁)</td>
    <td>Adjacency Energy (Ea)</td>
    <td>Rank Distance Matrix (rankD)</td>
  </tr>
  <tr>
    <td> Largest D-eigenvalue (Θ₁)   </td>
    <td>Laplacian Energy (El)</td>
    <td>Rank Normalized Laplacian Matrix ()</td>
  </tr>
  <tr>
    <td> Second largest A-eigenvalue (λ₂)   </td>
    <td> Signless Laplacian Energy (Eq)</td>
    <td>Determinant Adjacency (detA)</td>
  </tr>
  <tr>
    <td> Second largest L-eigenvalue (μ₂)   </td>
    <td>Distance Energy (Ed)</td>
    <td>Determinant Laplacian matrix (detL)</td>
  </tr>
  <tr>
    <td> Second largest Q-eigenvalue (q₂)   </td>
    <td>Number main A-eigenvalues (mainA)</td>
    <td>Determinant Signless Laplacian (detQ)</td>
  </tr>
  <tr>
    <td> Second largest N-eigenvalue (μⁿ₂)   </td>
    <td>Number main D-eigenvalues (mainD)</td>
    <td>Determinant Distance Matrix (detD)</td>
  </tr>
  <tr>
    <td> Second largest D-eigenvalue (Θ₂)   </td>
    <td>Number main Q-eigenvalues (mainQ)</td>
    <td>Determinant Normalized Laplacian (detN)</td>
  </tr>
  <tr>
    <td colspan="3">Where the matrix M can be: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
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
    <td colspan="3">Where the matrix M can be: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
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
    <td colspan="3">Where the matrix M can be: <br>Adjacency, Laplacian, Signless Laplacian, Normalized Laplacian or Distance.</td>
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
