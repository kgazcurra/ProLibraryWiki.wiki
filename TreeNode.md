A TreeNode is an element of a [Tree](https://github.com/kgazcurra/ProLibraryWiki/wiki/Tree) data structure.

## Constructors

* _**TreeNode\<T\>(T element, TreeNode\<T\> parent)**_ - Creates a TreeNode instance with an element passed as its value and the corresponding parent of the node.

## Properties

* _**element**_ - The element value contained into the TreeNode.
* _**parent**_ - The parent of the current node.
* _**leaves**_ - The children of the current node.

## Methods

* _**AddLeaf(TreeNode\<T\> leaf)**_ - Adds a child.
* _**AddLeaf(T leaf)**_ - Adds a child.
* _**RemoveLeaf(TreeNode\<T\> leaf)**_ - Removes a child.
* _**IsRoot()**_ - Returns true if this TreeNode is the root of the [Tree](https://github.com/kgazcurra/ProLibraryWiki/wiki/Tree) by checking whether its parent is null or not.

## See Also

* [ProLibrary - Data Structures](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures)
* [ProLibrary - Tree](https://github.com/kgazcurra/ProLibraryWiki/wiki/Tree)

