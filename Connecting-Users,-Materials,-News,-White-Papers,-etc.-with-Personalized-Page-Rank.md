### Representation as a Graph
* Nodes are users, materials, etc.
* User nodes create connections between other nodes and themselves when users access a material or connect with another user.
* Edges connecting nodes represent the strength of the connection, possibly through a measure of consistent usage/communication, or a user chosen rating.

### Personalized Page Rank
* Page Rank is run on the graph with each user acting as a source node for a probabilistic traversal of the graph.
* The "user" has a small probability of traveling to each node connected to its current node, and a larger probability of teleporting back to the original source user node.
* As the number of traversals increases, each node is given a score based on how many times the user ended up at that node, representing the strength of the connection between the user and the node.

### Use Cases
* Users, materials, etc. can be ranked based on their connectedness to others, giving a measure of relevancy for other users to connect with them.
* Personalized recommendations can be made based on the connections of important and active users, which will allow users to get to a satisfactory level of blockchain development knowledge faster.