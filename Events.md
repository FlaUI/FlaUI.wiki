### Supported Events
FlaUI supports the following events on elements:
* ActiveTextPositionChangedEvent
* AutomationEvent
* PropertyChangedEvent
* StructureChangedEvent
* NotificationEvent
* TextEditTextChangedEventHandler

And the following global events:
* FocusChangedEvent

### Usage
Events can be registered on the `AutomationElement` or the `AutomationBase` object. When registering an event, a disposable derivate of `EventHandlerBase` is returned. This object will automatically de-register the event when it is disposed.

Example for a global event:
```csharp
var eventHandler = automation.RegisterFocusChangedEvent(element => {
    Console.WriteLine($"Focused element: {element}");
});
// When exiting the tests
eventHandler.Dispose();
```