An object pool is a **design pattern** that stores a set of objects that are ready to use. A client of the pool will request an object from the pool (**AcquireObject**) and perform operations on the returned object. When the client has finished, it returns the object to the pool (**Dispose**) rather than destroying it.

The PoolManager serves facilitates the creation an object pool.Table is a [Data Structure](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures) containing an **array** that maps input keys to output values. 

It is used to replace runtime computation with a simpler array indexing operation. In other words, it is used to execute a process or calculation only once for the same input.

## Constructors

* _**LookUpTable<TKey, TValue>(Func<TKey, TValue> process)**_ - Initializes a new instance of the LookUpTable class with the function that will be used to calculate the output value for every input key.

## Properties

* _**this[TKey key]**_ - Returns the requested value.

## Methods

* _**GetValue(TKey key)**_ - Returns the requested value.



## Getting Started

First of all, you need to **import the namespace** of ProLibrary's Data Structures:

```c#
using KennethDevelops.ProLibrary.DataStructures;
```

Then you can instantiate it in your script wherever you want by passing as a parameter the method you want outputs to be calculated with:

```c#
void Start()
{
    var lookUpTable = new LookUpTable<int, int>(MultiplyByTwo);
}

public int MultiplyByTwo(int a)
{
    return a * 2;
}
```

In the example above we can see that we are initializing a LookUpTable by passing it the method "MultiplyByTwo" as the only parameter.

Now, to get a value we simply type:

```c#
var value = lookUpTable[key];
```

Or...

```c#
var value = lookUpTable.GetValue(key);
```

The _key_ being the input of the process. Once you get a value with a key it won't be necessary to run it any further for that same key, as it is now stored in its memory.

## Common Usages

## See Also