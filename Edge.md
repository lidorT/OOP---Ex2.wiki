# Edge
#### * This class represents the edges of the Graph.
#### * The class implements edge_data interface and java's Serializable interface. 
#### * © authors: Zohar and Lidor.

Each Edge has some self 
        int src - represents the source of the edge.
	int dest - represents the destination of the edge. 
	int tag - simply int that works the same as boolean but has 3 options (0-White,1-Grey,2-Black) it will be used on 
                  the algorithms class.
	double weight - represents the "time" it takes to get from each source node to his destination with the use of this 
                        edge.
	String info - simply string to hold data, also used on algorithm class.
