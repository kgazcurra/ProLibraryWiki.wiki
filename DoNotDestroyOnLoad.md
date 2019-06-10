The DoNotDestroyOnLoad component serves the purpose of not having to manually modify every script tha you suddenly don't want to mark as "DontDestroyOnLoad". You can simple tell it to mark it on Awake(), Start() or after X amount of seconds (Custom).

## Properties

* _**removeDuplicates**_ - Whether or not to remove duplicates on the new loaded scene.
* _**executeOn**_ - When to mark it as DontDestroyOnLoad. Can be Awake(), Start() or Custom() (where you choose how many seconds after the game starts)
* _**customTimeToExecute**_ - If executeOn is "Custom", it represents the amount of seconds it will wait after the game starts to mark the gameobject as "DontDestroyOnLoad".

## Getting Started

To make use of this component, you can simply select your gameObject and in the inspector window, click on the "Add Component" button and type "DoNotDestroyOnLoad" then select it and there you go!
