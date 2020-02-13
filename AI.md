Plotting Graphs
Networkx is a Python library working with graphs. From the networkx documentation:

NetworkX is a Python package for the creation, manipulation, and study of the structure, dynamics, and functions of complex networks.

When using networkx, you can construct an object of class networkx.classes.graph.Graph (or Graph from hereon). This has the advantage that many utilities for working with graphs have already been built into networkx for you.

If you start from a graph representation as a dictionary with lists of adjacencies, the networkx function from_dict_of_lists can construct a Graph object; simply pass in a dictionary of lists with the adjacency information. Once you've created the Graph object, you can extract information about the graph such as vertices and edges and adjacency. You can also visualize the graph using the function draw_networkx.