The Class:

This class implements the graph interface , and repressent a directional weighted graph ,  the graph should hold over 100,000 nodes and edges .

# fildes 
vertex and edge are using to hold the nodes of the graph and the edges , we are using in structure ,hashtable to get nodes  and push nodes and edges In O(1).
to get a specific node - we need to give a uniqe key, and to get the list of edges we need to give a uniqe node , and then we got whole list of the edge that the node is connect to.
## 
get and add node to the graph - is done in O(1) .

get and connect an edge to the graph and it done in O(1) - with given sec and dest ID's we got the edge of it .

remove node - from the graph ,by key that given , and it remove with the whole edge that connected to it.

remove edge- from the graph ,by keys that given .

node and edge size - return the number of them .

get vertex and get edges - return list of the vertex of the grpah , and return list of edge of specific node.


