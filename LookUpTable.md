A LookUp Table is a [Data Structure](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures) containing an **array** that maps input values to output values, similar to [Dictionary](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=netframework-4.7.2). The big difference is that when adding a new array item, you don't put the input (key) and the output (value) but only the **input (key)** and the **method to calculate that output value**.

A LookUp Table then is used to replace runtime computation with a simpler array indexing operation. In other words, it is used to execute a calculation only once for the same input.

## Getting Started

First of all, need to **import the namespace** of ProLibrary's Data Structures:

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

In the example above we can see


## Usages

## See Also