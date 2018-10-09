## Methods

* _**SetX(float x)**_ - Returns a new Vector3 with a modified _x_ value.
* _**SetY(float y)**_ - Returns a new Vector3 with a modified _y_ value.
* _**SetZ(float z)**_ - Returns a new Vector3 with a modified _z_ value.
* _**GetPerpendicularDirector()**_ - Returns the perpendicular director of the current Vector3.
* _**IsRight(Vector3 right)**_ - Returns if current vector's direction is relatively Right, _right_ being the relative Right direction used for comparison.
* _**IsLeft(Vector3 right)**_ - Returns if current vector's direction is relatively Left, _right_ being the relative Right direction used for comparison.
* _**IsLateral(Vector3 right)**_ - Returns if current vector's direction is either right or left relative to a custom _right_ direction.
* _**IsForward(Vector3 forward)**_ - Returns if current vector's direction is relatively Forward, _forward_ being the relative _forward_ used for comparison.
* _**IsBackward(Vector3 forward)**_ - Returns if current vector's direction is relatively Backward, _forward_ being the relative Forward direction used for comparison.
* _**IsFrontal(Vector3 forward)**_ - Returns if current vector's direction is either forward or backward relative to a custom Forward direction.


## Getting Started

The only thing you need to do is to **import the namespace** of ProLibrary's extensions.

```c#
using KennethDevelops.ProLibrary.Extensions;
```

## See Also

* [Extension Methods (C# Programming Guide)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)
