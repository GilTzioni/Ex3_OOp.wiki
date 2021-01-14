### • GraphAlgo is the class that made to use any given graph, the functions in this class are the shortest way between two nodes, connected components and connected component, save, load, get graph and plot. the main functions of this class are:

- get_graph- this method will return the directed graph on which the algorithm works on.

- load_from_json- this method Loads a graph from a JSON file. returns True if the loading was successful, False o.w. the function runs in o(E+V)

- save_to_json- This method Saves the graph in JSON format to a file. it will return True if the save was successful, False o.w. the function runs in o(E+V)

- shortest_path - we need to give 2 keys of nodes and this method will return a list of nodes of the shortest path between them if no such path it will return null.

- connected_component- this method Finds the Strongly Connected Component(SCC) that node id1 is a part of.it will return The list of nodes in the SCC. If the graph is None or id1 is not in the graph it will return an empty list []. The function runs in o(E+V)

- connected_components- this method Finds all the Strongly Connected Component(SCC) in the graph. It will return the list of all SCC. If the graph is None the function will return an empty list []. the function runs in o(E+V).
we used the Kosaraju algorithm for this function. explanations about the algorithm are [here](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm) on Wikipedia.

plot_graph- this method Plots the graph. If the nodes have a position, the nodes will be placed there. Otherwise, they will be placed in a random but elegant manner.
### examples:
![](https://user-images.githubusercontent.com/57614822/104653120-cd1ff580-56c2-11eb-8287-72be3bd354e8.jpeg)
![](https://user-images.githubusercontent.com/57614822/104653155-db6e1180-56c2-11eb-9c1c-224622c918f0.jpeg)