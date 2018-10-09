A PriorityQueue is a **Queue** [Data Structure](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures) with the main difference being that when Dequeue() is called, the element with the lighter weight is returned instead of the first element to Enqueue.

This [Data Structure](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures) is used in [Pathfinding](https://github.com/kgazcurra/ProLibraryWiki/wiki/Pathfinding) algorithms like [Dijkstra](https://github.com/kgazcurra/ProLibraryWiki/wiki/Dijkstra), [AStar](https://github.com/kgazcurra/ProLibraryWiki/wiki/AStar) and [ThetaStar](https://github.com/kgazcurra/ProLibraryWiki/wiki/ThetaStar).

## Constructors

* _**PriorityQueue\<T\>()**_ - Creates a new PriorityQueue instance, T being the type of the value of each [WeightedNode](https://github.com/kgazcurra/ProLibraryWiki/wiki/WeightedNode) element.

## Properties

* _**IsEmpty**_ - Returns true if the Queue does not contain any elements.

## Methods

* _**Enqueue(WeightedNode\<T\> element)**_ - Adds an element to the Queue.
* _**Dequeue()**_ - Returns and removes from the Queue the element with minimum weight in the Queue.

## Getting Started

The only thing you need to do is **import the namespace** of ProLibrary's Data Structures:

```c#
using KennethDevelops.ProLibrary.DataStructures;
```

## See Also
* [ProLibrary - Data Structure](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures)
* [ProLibrary - Pathfinding](https://github.com/kgazcurra/ProLibraryWiki/wiki/Pathfinding)
* [ProLibrary - Dijkstra](https://github.com/kgazcurra/ProLibraryWiki/wiki/Dijkstra)
* [ProLibrary - AStar](https://github.com/kgazcurra/ProLibraryWiki/wiki/AStar)
* [ProLibrary - ThetaStar](https://github.com/kgazcurra/ProLibraryWiki/wiki/ThetaStar)