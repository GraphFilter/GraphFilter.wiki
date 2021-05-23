## Operations and Invariants
Here we list all the graph operations and invariants already inserted in the project, with the respective library used for implementation.

### Numeric Invariants
They can be used in the writing of (in)equations or after filtering, to study the output graphs.

|     Structural                       |     Structural                     |     Spectral                   |
|--------------------------------------|------------------------------------|--------------------------------|
|     Chromatic number                 |     Average degree                 |     Largest   A-eigenvalue     |
|     Number of   vertices             |     Vertex cover number            |     Largest   L-eigenvalue     |
|     Number of edges                  |     Diameter                       |     Largest   Q-eigenvalue     |
|     Clique number                    |     Radius                         |     Largest   D-eigenvalue     |
|     Independence   number            |     Number of   components         |     Algebraic   connectivity   |
|     Total domination   number        |     Vertex   connectivity          |                                |
|     Domination number                |     Edge connectivity              |                                |
|     Connected   domination number    |     Wiener index                   |                                |
|     Matching number                  |     Estrada index                  |                                |
|     Minimum degree                   |     Nullity                        |                                |
|     Degree regularity                |     Number of   spanning trees     |                                |
|     Maximum degree                   |     Density                        |                                |

### Operations
To build the in(equations) the user can calculate the numeric invariants not only in the graph, but can also use the **line graph** and **complement** operations.
Reinforcing that you can still use several usual functions in mathematics: floor, ceiling, trigonometric functions, module, and others.

### Boolean Invariants
They can be used in the conditions or after filtering, to study the output graphs.

|     Structural            |     Spectral                            |
|---------------------------|-----------------------------------------|
|     Planar                |     Some A-eigenvalue integer           |
|     Connected             |     Some L-eigenvalue integer           |
|     Biconnected           |     Some Q-eigenvalue integer           |
|     Bipartite             |     Some D-eigenvalue integer           |
|     Eulerian              |     A-integral                          |
|     Chordal               |     L-integral                          |
|     Triangle-free         |     Q-integral                          |
|     Regular               |     D-integral                          |
|     Claw-free             |     Largest A-eigenvalue is integer     |
|     Tree                  |     Largest L-eigenvalue is integer     |
|     Self-complementary    |     Largest Q-eigenvalue is integer     |
|     Cubic                 |     Largest D-eigenvalue is integer     |

### Other Invariants
They are invariants that are neither numeric nor boolean, but can be used to study the graphs returned in the filtering.

| Spectral                           | Spectral                                  |
|------------------------------------|-------------------------------------------|
|     Adjacency Matrix               |     Signless Laplacian Spectrum           |
|     Incidence Matrix               |     Normalized Laplacian Spectrum         |
|     Laplacian Matrix               |     Distance Spectrum                     |
|     Signless Laplacian Matrix      |     Adjacency Eigenvectors                |
|     Normalized Laplacian Matrix    |     Laplacian Eigenvectors                |
|     Distance Matrix                |     Signless Laplacian Eigenvectors       |
|     Adjacency Spectrum             |     Distance Eigenvectors                 |
|     Laplacian Spectrum             |     Normalized Laplacian Eigenvectors     |