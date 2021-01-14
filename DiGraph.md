DiGraph represents the graph itself, includes nodes, edges and mode account that count the changes in the graph. the main functions of this class are:

- Add_node - we need to give this method a key (and position- optional) we want to add to the graph if there is such a key it will do nothing, add it otherwise.

- remove_node - we need to give this method a key and it will delete the node from the graph including all his edges.

- remove_edge - we need to give this method 2 keys and it will remove the specific edge between them if there is no edge like this it will do nothing.

- v_size - this method will return the number of vertices in the graph.

- e_size - this method will return the number of edges in the graph.

- get_MC - this method will return the number of changes in the graph.

- get_all_v- this method will return a dictionary of all the nodes in the graph, each node is represented using a pair (node_id, node_data).

- all_in/out_edges_of_node- this method will return a dictionary of all the nodes connected to (into)/from node_id , each node is represented using a pair (other_node_id, weight).