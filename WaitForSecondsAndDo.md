WaitForSecondsAndDo is a Utility class, similar to UnityEngine's WaitForSeconds with the difference that after the time has passed it performs an operation.

## Constructors

* _**WaitForSecondsAndDo(float seconds, Action action)**_ - Creates a new WaitForSecondsAndDo instance, with _seconds_ being the amount of seconds to wait before performing an action, and _action_ the method to invoke.

## Methods

* _**StopAndDo()**_ - Stops the coroutine and performs the _action_.

## Getting Started

To start using WaitForSecondsAndDo you first need to import its namespace:

```c#
using KennethDevelops.ProLibrary.Util;
```

And then start the coroutine:

```c#
StartCoroutine(new WaitForSecondsAndDo(2f, HelloWorld));
```

With HelloWorld being a method that receives and returns nothing:

```c#
private void PerformOperation()
{
    Debug.Log("Hello World");
}
```

You can use lambdas too:

```c#
StartCoroutine(new WaitForSecondsAndDo(2f, () => Debug.Log("Hello World")));
```