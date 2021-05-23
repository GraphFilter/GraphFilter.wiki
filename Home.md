<h1 align="center">
  <a href="http://sistemas.jf.ifsudestemg.edu.br/graphfilter/home"><img src="https://github.com/GraphFilter/GraphFilter/blob/main/resources/icons/hexagon.png" alt="Graph Filter" width="200"></a>
  <br><br>
  Welcome to Graph Filter Wiki!
  <br>
</h1>
Graph Filter is a program with tools that help the study of Graph Theory and Graph's Spectral Theory.

The main objective is to filter graphs by conditions the user gives, with a visualization of the filtered graphs and does not require any programming language knowledge.

This program is the result of the Scientific Initiation project of Lavínia Beghini, supervised by professor Átila A. Jones, financed by the [Instituto Federal Sudeste de Minas Gerais - Juiz de Fora](https://www.ifsudestemg.edu.br/juizdefora).

## Development
This project is an upgrade of another project that was primarily made in C#, [GraphFilter v1.0](https://github.com/GraphFilter/GraphFilter-Deprecated)

### Motivation
At a first glance, the C# project implemented what it was expected, and the continuation of the project only aimed to upgrade what was already done. At a first sight what the project needed was to implement a better way to filter the results in a faster way, and implement some more calculations upon the graphs.

### Issues 
The first problem that had to be solved was about how to implement more calculations to the program. However, the most important libraries that implements graphs calculations are built in Python, and re-implement them would take too much time and probably would not be so optimized as consolidate libraries. Those libraries does not exist in C#.

A first try was to embed Python code inside C#, with solutions like IronPython or Pythonnet. But these solutions had a lot of fallbacks that would hold the project too much, and in the future would prevent the project to scale. So the most reasonable solution was to re-implement the entire project in Python.

### Python
Python is a Programing Language with a huge community, easy to use and very powerful. It's the most indicate language to use to solve math problems, because it is based in a low level programming language, C++, so it is capable to make calculations faster. 

The scope of the project required the problem to filter the graphs faster, and give more calculations options, and Python could offer them both.

### PyQt
The project already had a software interface, and in C# is easy to build because of the program that allows us to drag and drop components in the screen and it self-generate the code behind. To speed up the re-implementation, the search was for a library that already had this option. PyQt is an library to build embed software interfaces that is based on Qt, from C++. Even that it had the interface that allow us do drag and drop components, for being so simple to use, it was preferable to code the components by hand. Not only for being simple, but also because it gave us much more freedom to modify the project.

### Screen Mocks
Now, able to re-implement the software interface and upgrade the project, we used Balsamiq to mock up the screens that we were going to base. It was important to mock up the screen before actually coding it, because we could discuss if a screen was a good solution and would avoid wasting time undoing everything in case the idea turned up to be bad. It saved us a lot of time.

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

## Technologies
This section is to summarize the most important technologies we used in the project

### Programming Language
- Python

### Libraries
- PyQt
- NetworkX
- MathplotLib
- NumPy
- simpleeval
- pyqtgraph

### IDE
- PyCharm