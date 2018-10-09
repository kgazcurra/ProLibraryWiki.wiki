DFS (Depth First Search) is an algorithm for searching [Tree](https://github.com/kgazcurra/ProLibraryWiki/wiki/Tree) or graph data structures. The algorithm starts at the root node and explores as far as possible along each branch before backtracking.

This algorithm could also be of use in bigger procedural algorithms.

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/Pathfinding/DFS.gif|alt=DFS]]
> A gif representing how a DFS algorithm works. We could not find the original poster of this gif.

## Methods

* _**CalculatePath**_ - Calculates a path using Depth First Search. Returns the path from start node to goal.
  * _T start_ - The node where it starts calculating the path
  * _Func\<T, bool\> isGoal_ - A method that, given a node, tells us whether we reached our goal or not
  * _Func\<T, IEnumerable\<T\>\> explode_ - A method that returns all near neighbours of a given node.

