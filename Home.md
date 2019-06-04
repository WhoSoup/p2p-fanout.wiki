# Data Sets

[50 Nodes](https://github.com/WhoSoup/p2p-fanout/wiki/50-nodes)

[125 Nodes](https://github.com/WhoSoup/p2p-fanout/wiki/125-nodes)

[200 Nodes](https://github.com/WhoSoup/p2p-fanout/wiki/200-nodes)

[1000 Nodes](https://github.com/WhoSoup/p2p-fanout/wiki/1000-nodes)

[5000 Nodes](https://github.com/WhoSoup/p2p-fanout/wiki/5000-nodes)

# How to interpret these tables
Each row represents simulations done using the **Fanout** in the first column. Each column is for a specific **Rounds**. Inside each cell is "**Reach** / **Waste** / **Overload**" with reach and waste being a statistical mean. Each cell was generated using the specified number of random samples.

For example, the bottom-right corner cell for 125 nodes with Random Nodes, Fanout=16 and Rounds=6 has a result of 99.1% average reach and 93.8% average waste with an average of 15.9 messages arriving at each node. Please note that these numbers are **rounded** to the first decimal. "100%" is anything from 99.95% and up.