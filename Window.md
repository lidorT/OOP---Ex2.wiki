# Window
#### * This class represents the GUI (a windows that contains a visual presentation of the Graph).
#### * The class extends JFrame  and implements ActionListener. 
#### * © authors: Zohar and Lidor.

Each window has some private fields:
* graph graph - a field to save the given graph needs to be presented.
* static final long serialVersionUID - must be written according to eclipse.  
* LinkedList<Point3D> points -  a linked list that will be filled with the graph vertexes.



The class has two kind of constructors:

**1. Default one -public Window() -** sets all values to zeros and null.

**2. Specific one -public Window(graph g)-** simply create a window that contain this g graph data.

#### Other functions:

**initGUI()-** initialize the window settings such as size , menu bar , visible set to true and a default closer.

**paint(Graphics g)-** paint functions is the basic function that paints the graph as JFrame required, we set the points(Node) and the edges inside the graph, we set the size of the points, lines , weights and more.

**Save()-** this function simply connects the GUI button " Save "  to the Graph_Algo function save.

**Load()-** this function simply connects the GUI button " Load "  to the Graph_Algo function Load.

**shortestPathDist()-** this function simply connects the GUI button " shortestPathDist "  to the Graph_Algo function shortestPathDist.

**shortestPath()-**  This function connects the GUI button " shortestPath "  to the Graph_Algo function shortestPath.
after getting the shortest path we also mark the path with red for an easier view, we also mark the first Node of the path color to Cyan and all the other Nodes inside the path to Blue. 

**TSP()-** This function connects the GUI button " TSP "  to the Graph_Algo function TSP,Here you'll have to enter each key of node you want to travel and in order to stop to enter Stop, after the execution of this algorithm the path vertexes will be changed to Blue and the edges to red.

**isConnected()-** this functions checks if the graph is strongly connected with the use of IsConnected function of Graph_Algo class.


