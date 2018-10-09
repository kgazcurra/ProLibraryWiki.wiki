ThetaStar is an algorithm for finding the shortest path between nodes in a graph.

## Methods

* _**CalculatePath**_ - Calculates a path using AStar. Returns a path from start node to goal. Returns null if a path could not be found.
  * _T start_ - The node where it starts calculating the path
  * _Func\<T, bool\> isGoal_ - A method that, given a node, tells us whether we reached our goal or not
  * _Func\<T, IEnumerable\<WeightedNode\<T\>\>\> explode_ - A method that returns all near neighbours of a given node.
  * _Func<T, float> getHeuristic_ - A method that returns the heuristic of the given node.
  * _Func<T, float> getCost_ - A method that returns the cost to transition from one node to another.
  * _Func<T, float> lineOfSight_ - A method that returns whether the path from one to another can be direct or not (due to obstacles in the way).
