These are the most important concepts in the engine:
* **Node:** A node is basically a black box which can calculate some output values from some input values. It is possible to write a node without input or output values, but usually nodes have both of them.
* **Slot:** A slot is where you can connect other nodes to make the data flow through the whole graph. Input slots are always on the left side of the node, and output slots are always on the right side.
* **Connection:** A connection is the line between nodes. Connections are always connected to slots.

![](https://raw.githubusercontent.com/kovacsv/VisualScriptEngine/master/Documentation/Tutorial/Basics01.png)