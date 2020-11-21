## Built a weighted_graph_algorithms:
### To create weighted_graph_algorithms Object:
`weighted_graph_algorithms wga = new WGraph_Algo();`

### To connect a weighted_graph g to wga use init():
`wga.init(g);`

## Algorithms:
### To do a deep copy from g to g2:
`weighted_graph g2 = wga.copy()`

### Check if g is a connected graph:
`boolean connect = wga.isConnected();`

### Check shortest path distance between tow vertex:
`double dis = wga.shortestPathDist('src key_node', 'dest key_node');`

_If there is no such path, return -1._

### Get the shortest path between src to dest - as an ordered List of nodes:
`List<node_info> = wga.shortestPath('src key_node', 'dest key_node');`

_If there is no path, return null._

### Save g as an output stream (serialize):
`wga.save(<file_name>);`

### Load a file to be a wga (deserialize):
`wga.load(<file_name>);`
