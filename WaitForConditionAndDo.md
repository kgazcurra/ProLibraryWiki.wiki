WaitForConditionAndDo is a Utility class, similar to WaitForSecondsAndDo with the difference that it only executes the action when the condition is true.

## Constructors

* _**WaitForConditionAndDo(Func\<bool\> condition, Action action)**_ - Creates a new WaitForConditionAndDo instance, with _condition_ being the condition that will be expected to be true before performing an action, and _action_ the method to invoke.

## Methods

* _**StopAndDo()**_ - Stops the coroutine and performs the _action_.

## Getting Started

To start using WaitForConditionAndDo you first need to import its namespace:

```c#
using KennethDevelops.ProLibrary.Util;
```

And then start the coroutine:

```c#
StartCoroutine(new WaitForConditionAndDo(CanShowValue, ShowValue));
```

With CanShowValue being a method that receives nothing and returns a bool:

```c#
private bool CanShowValue()
{
    return value > 40;
}
```

And ShowValue being a method that receives and returns nothing:

```c#
private void ShowValue()
{
    Debug.Log(value);
}
```

You can use lambdas too:

```c#
StartCoroutine(new WaitForSecondsAndDo(() => value > 40, () => Debug.Log(value)));
```