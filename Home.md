Welcome to the x-chain wiki!


## Problems

There are a bunch of problems that needs to be solved. The good thing is each of them can be solved independently. 

- data synchronisation between peers
- handshake between trusted parties
- consistency of the data
- p2p communication
- sorting and sequencing of data
- consensus to validate the data
- logic to find the best peer

## Synchronisation

- what happens when there are not enough nodes to store/sync the data?
- how does new node syncs the data?
- what if the node pulls out of the network?
- where will the data be permanently stored? There has to be some running node to maintain the data permanently. This is to ensure that the data is always persisted, and new nodes can always pull the data from this node.


### Scenarios

- Node A is the only node in the network. Trusted node A has 50 rows of data. New node B has 10 rows. Node B syncs data from node A.
- Node A, B and C is in the network. Node A has 50 rows, node B 20 rows, node C has 10 rows. Node C should sync from node A only (best peer), node B can sync from node A only. 
- New row is created externally. New row will be published to node A, B and C. But only node A can add, since it has the most data (longest chain). If node A and B has the same amount of rows, they can decide on either one.
