## Basic Concepts

These are the most important concepts in the engine:
* **Node:** A node is basically a black box which can calculate some output values from some input values. It is possible to write a node without input or output values, but usually nodes have both of them.
* **Slot:** A slot is where you can connect other nodes to make the data flow through the whole graph. Input slots are always on the left side of the node, and output slots are always on the right side.
* **Connection:** A connection is the data flow direction between nodes. Connections are always connected to slots.

## NodeEngine module

The NodeEngine module is responsible for handling the whole graph. It can store and modify the graph and it's responsible for the consistency of the whole structure.

### NodeManager

The most important object in the engine is the `NE::NodeManager` class.