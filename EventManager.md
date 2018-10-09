The EventManager facilitates the management of global events.

## Methods

* _**SubscribeToEvent(string eventId, Callback callback)**_ - Subscribes a Callback function to an eventId. This means the Callback will be called every time that eventId is triggered.
* _**UnsubscribeToEvent(string eventId, Callback callback)**_ - Unsubscribes a Callback function to an eventId. This means the Callback won't be called when the eventId is triggered anymore.
* _**TriggerEvent(string eventId)**_ - Triggers an event without passing any parameters.
* _**TriggerEvent(string eventId, params object[] parameters)**_ - Triggers an event with parameters.