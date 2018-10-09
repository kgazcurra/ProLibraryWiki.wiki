The ResourcesManager allows us to Load any Asset from the Resources folder in almost the same way as UnityEngine's Resources class. The main difference being that ResourcesManager uses a LookUpTable to save any Asset previously loaded on memory, to increase performance and not reload it multiple times in game.

## Methods

* _**Load\<T\>(string url)**_ - Loads an asset stored at path in a Resources folder. When using the empty string (i.e., ""), the function will load the entire contents of the Resources folder.

## See Also

* [Unity - Resources](https://docs.unity3d.com/ScriptReference/Resources.html)