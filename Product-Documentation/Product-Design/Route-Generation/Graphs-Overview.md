## Preface

At our 3/19 Team Meeting, we recognized that as part of the route generation process, we would need to find a way to implement an optimization algorithm to find the best path possible via select bus stops between two designated points. To do this, we would need to find a way to show how all the potential bus stops that could be used as part of the route are related to one another. This will accomplished using a directed, weighted graph.


## Class Structure
![image](uploads/04ec715901e38fe6fd88eb448376bc00/image.png)

This simple class diagram shows how the nodes are structured for our graph.
- Each node represents a different, unique bus stop. Nodes are meant to be unique, in that a bus stop won't have two nodes representing it.
   - To identify a node, we'll be primarily using the `stopID` field to do so. Other fields, such as the `stopName`, `stopLat`, and `stopLon` are also all technically unique to the node with our current setup, but they don't serve as the best identifiers. 
- Although nodes are unique to a bus stop, they can still be associated with multiple agencies, routes, and trips. For this reason, the `RouteRecord` class exists.
   - A `RouteRecord` will exist for every unique trip associated with a specific stop. These individual `RouteRecord` objects will be stored in a list that is a part of the associated node.


## Edge and Weight Implementation
Depending on what agencies the user selects as wanting to be part of their route, our graph could potentially feature up to 6,000 different nodes, which equates to a significant amount of edges and weights. For this reason, we'll use an adjacency list to help store how nodes are connected. 

The adjacency list itself will be represented by a HashMap. The keys will be the `stopID` values, and the values associated with each key will be a manually-defined class which can hold both a Node and a long variable (which will represent the weight). 


## Code Implementation Resources
- [Directed + Weighted Graph Implementation Solutions](https://medium.com/tebs-lab/implementations-of-graphs-92eb7f121793#:~:text=For%20a%20directed%20graph%20implementations,get%20from%20B%20to%20A.) --> Offers some high-level explanations of different choices to implement the type of graph we need, as well as how we can do so.
- [Representing weight using time difference](https://stackoverflow.com/questions/28353725/java-subtract-localtime) --> Used to identify what type of variable would hold the weights for our edges.