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

Example for a button invoked handle:
```csharp
var shrinkWaiter = new ManualResetEventSlim();
var enlargeWaiter = new ManualResetEventSlim();

using (var automation = new UIA3Automation())
{
    var app = Application.Launch("mspaint.exe");
    var mainWindow = app.GetMainWindow(automation);
    var shrinkButton = mainWindow.FindFirstDescendant("53252");
    var enlargeButton = mainWindow.FindFirstDescendant("53253");

    shrinkButton.RegisterAutomationEvent(automation.EventLibrary.Invoke.InvokedEvent, TreeScope.Element, (element, evnt) =>
    {
        Console.WriteLine("Shrink Clicked");
        shrinkWaiter.Set();
    });

    enlargeButton.RegisterAutomationEvent(automation.EventLibrary.Invoke.InvokedEvent, TreeScope.Element, (element, evnt) =>
    {
        Console.WriteLine("Enlarge Clicked");
        enlargeWaiter.Set();
    });

    WaitHandle.WaitAll(new[] { shrinkWaiter.WaitHandle, enlargeWaiter.WaitHandle });

    app.Close();
}
```