## Methods

* _**IsInRangeInclusive(float from, float to)**_ - Returns if the value is in the defined range of values, including _from_ and _to_.
* _**IsInRangeExclusive(float from, float to)**_ - Returns if the value is in the defined range of values, excluding _from_ and _to_.
* _**ClampAngle(float min, float max)**_ - Clamps a value between a minimum and a maximum angle value (in degrees).
* _**NormalizeAngle()**_ - Normalizes and angle value (in degrees), making it be between the value ranges of 0 and 360. This means that the value 365 will be changed to 5, and the value -5 will be changed to 355
* _**DegreesToRadians()**_ - Converts an angle in degrees to radians.
* _**RadiansToDegrees()**_ - Converts an angle in radians to degrees.
* _**Pow(float exponent)**_ - Returns the value raised to power _exponent_.

## Getting Started

The only thing you need to do is to **import the namespace** of ProLibrary's extensions.

```c#
using KennethDevelops.ProLibrary.Extensions;
```

## See Also

* [Extension Methods (C# Programming Guide)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)
