## Methods

* _**SetX(float x)**_ - Returns a new Vector3 with a modified _x_ value.
> `vector = vector.SetX(4);`

* _**SetY(float y)**_ - Returns a new Vector3 with a modified _y_ value.
> `vector = vector.SetY(8);`

* _**SetZ(float z)**_ - Returns a new Vector3 with a modified _z_ value.
> `vector = vector.SetZ(15);`

***

* _**SqrDistance(Vector3 other)**_ - Returns the squared distance between two vectors (selected vector and another).
> `if (playerPos.SqrDistance(enemyPos) < 15 * 15){}`

***

* _**ToVector2XY()**_ - Returns a new Vector2 using the given vector's x as x and the y as y.
> `//player.transform.position = {1f, 2f, 3f}`<br />
> `//position2D                = {1f, 2f}`<br />
> `var position2D = player.transform.position.ToVector2XY();`

* _**ToVector2XZ()**_ - Returns a new Vector2 using the given vector's x as x and the z as y.
> `//player.transform.position = {1f, 2f, 3f}`<br />
> `//position2D                = {1f, 3f}`<br />
> `var position2D = player.transform.position.ToVector2XZ();`

***

* _**GetPerpendicularDirector()**_ - Returns the perpendicular director of the current Vector3.

***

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
