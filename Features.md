# Graph Editing Features 
You can interact with the graph on the screen and perform the following operations according to your keymap:

<table>
<tbody>
  <tr>
    <th> Keymap </th>
    <th> Functionallity </th>
  </tr>
  <tr>
    <td> Left-Click </td>
    <td> Individual nodes and edges can be selected using the left-click </td>
  </tr>
  <tr>
    <td> Insert or + or = </td>
    <td> Insert a new node where the mouse is positioned </td>
  </tr>
  <tr>
    <td> Delete or - or Backspace </td>
    <td> Delete a selected node(s) or edge(s) </td>
  </tr>
  <tr>
    <td> Double Left-Click </td>
    <td> Double clicking on two nodes successively will create an edge between them </td>
  </tr>
  <tr>
    <td> Left-Click </td>
    <td> Selected plot elements can be dragged around by holding left-click on a selected artist </td>
  </tr>
</tbody>
</table>

# Operations
The program disposes of four types of operations:
* Line Graph
* Inverse Line Graph
* Complement
* Clique Graph
<p align="center">
  <image src="https://github.com/GraphFilter/GraphFilter/blob/main/resources/gifs/project_operations.gif" width="800">
</p>

# Universal Vertex
Clicking on the button will add a universal vertex to the current graph

In graph theory, a universal vertex, also known as a dominant vertex, is a vertex in a directed or undirected graph that is connected to all other vertices in the graph.
Given a graph G = (V, E), where V is the set of vertices and E is the set of edges, a vertex v is considered a universal vertex if, for every vertex u in V, there exists an edge (v, u) or (u, v) in E.
<p align="center">
  <image src="https://github.com/GraphFilter/GraphFilter/blob/main/resources/gifs/project_universal_vertex.gif" width="800">
</p>

# New Graph
You can use this functionality to create predefined graphs to work with.

<table>
<thead>
  <tr>
    <th colspan="3">Options</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td> Empty Graph </td>
    <td> Graph from graph6 </td>
    <td> Cycle Graph </td>
  </tr>
  <tr>
    <td> Path Graph </td>
    <td> Complete Graph </td>
    <td> Star Graph </td>
  </tr>
  <tr>
    <td> Turan Graph </td>
    <td> Grid 2d Graph </td>
    <td> Triangular Lattice Graph </td>
  </tr>
  <tr>
    <td> Petersen Graph </td>
    <td> Random Regular Graph </td>
    <td> Random Cograph </td>
  </tr>
  <tr>
    <td> Complete Bipartite Graph </td>
    <td> Threshold Graph </td>
  </tr>
</tbody>
</table>

Clicking on the desired option will bring up a window where you can choose to create a new `.gml` file or insert the graph at the end of the current list (if the open file is a `.g6` or `.json` file), and you can also set the parameters, if necessary, for the chosen graph
<p align="center">
  <image src="https://github.com/GraphFilter/GraphFilter/blob/main/resources/gifs/project_new_graph.gif" width="800">
</p>