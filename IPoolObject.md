IPoolObject is an interface that every class has to implement in order to become a Pool Object managed by a [PoolManager](https://github.com/kgazcurra/ProLibraryWiki/wiki/PoolManager)

## Methods

* _**OnAcquire()**_ - Method that will be called just after the IPoolObject is Acquired from the pool.
* _**OnDispose()**_ - Method that will be called just before the IPoolObject is Disposed from the pool.

## Getting Started

To implement this interface, you first need to import the namespace of ProLibrary's Data Structures:

```c#
using KennethDevelops.ProLibrary.DataStructures.Pool;
```

To know how to use the IPoolObject interface, please read further into [PoolManager's Getting Started section](https://github.com/kgazcurra/ProLibraryWiki/wiki/PoolManager)

## See Also

* [Wikipedia - Object Pool pattern](https://en.wikipedia.org/wiki/Object_pool_pattern)
* [ProLibrary - PoolManager](https://github.com/kgazcurra/ProLibraryWiki/wiki/PoolManager)
