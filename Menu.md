To force a Menu to use the Win32 logic to find the menuitems, set the property ```IsWin32Menu``` of the Menu to true.

Usage:
```csharp
var window = App.GetMainWindow(Automation);
var menu = window.FindFirstChild(cf => cf.Menu()).AsMenu();
var edit = menu.Items["Edit"];
edit.Invoke();
```

*Note* Please note that `Invoke()` is used instead of `Click()` as the latter doesn't always work