### Certain controls do not show in FlaUInspect or show strange errors
First you can try to start FlaUInspect as admin since it only can see controls which have the same or a lower privilege. Additionally check the bitness of your applications. There can be some problems if the app to inspect is 64 bit and FlaUInspect was started as 32 bit (example tree view items in WinForms).

### Can I use UIA2 and UIA3 at the same time?
Theoretically yes but practically it seems to have some issues. It seems that as soon as you loaded UIA2 in a process or appdomain, all further results in the same process will always be like you use UIA2 even thou you use UIA3. So the best is to have UIA2 and UIA3 in it's own process.

### Performance issues in an UI application which uses FlaUI
Basically it should work. But if you use some FlaUI methods which interact with your application itself from the UI thread of your application, you might see weird behaviors (for example if you register for the FocusChangedEvent).<br />
Best is, to use a separate task for those calls.<br />
More information: [MSDN: Understanding Threading Issues](https://msdn.microsoft.com/en-us/library/windows/desktop/ee671692%28v=vs.85%29.aspx)

### I get an error about interop.UIAutomationCore which cannot be found
This is the generated interop wrapper for the UIA3 automation types and commands. In general, FlaUI installs it automatically in your project but sometimes it can happen that it is added but it fails to set the ```Embed Interop Types``` property to false. So to fix this, just lookup the ```interop.UIAutomationCore``` in your projects references and set this property to false. This makes sure that the dll gets copied to the output.

### A WPF TextBlock is not visible when it is in a template
This is an issue inside the ```TextBlockAutomationPeer```. In that case, it returns ```false``` in its ```IsControlElementCore``` method and therefore is not visible (except for a raw tree walker). One solution is to create a subclass of the original TextBlock which fixes this issue which could look like:
```csharp
public class AutomatisableTextBlock : TextBlock
{
    protected override AutomationPeer OnCreateAutomationPeer()
    {
        return new AlwaysVisibleTextBlockAutomationPeer(this);
    }
}

public class AlwaysVisibleTextBlockAutomationPeer : TextBlockAutomationPeer
{
    public AlwaysVisibleTextBlockAutomationPeer(TextBlock t) : base(t) { }
 
    protected override bool IsControlElementCore()
    {
         return true;
    }
}
```
Other solutions would be to create your own implementation of the TextBlock or use TextBox instead.<br />
Sources:
* http://www.jonathanantoine.com/2011/11/09/coded-ui-tests-my-textblock-is-not-found-how-to-find-it
* https://blogs.msdn.microsoft.com/jsocha/2012/11/20/making-a-textblock-in-a-datatemplate-accessible
* http://miketwo.blogspot.ch/2007/07/control-templates-and-uiautomation-dont.html

### When using DevExpress controls, some things (like tab content) is not updated
By default, DevExpress controls do not raise automation events, as these events may decrease the application performance. To make sure that the events are raised properly, set the ClearAutomationEventsHelper.IsEnabled static property to false:
```csharp
ClearAutomationEventsHelper.IsEnabled = false;
```

### Application.MainWindow / GetMainWindow does not return the correct Window
Unfortunately the main window of a process can be very "instable". Meaning that it can change during the runtime of your application. For example menus or contextmenus often become the processes main window. So the best is to safe it in a variable in the beginning or use other methods to get to the desired window (for example with Application.GetAllTopLevelWindows).

### Can FlaUI be used to automate Chrome?
Chrome does not provide accessibility by default. But you can activate that by running Chrome with the command line argument ```--force-renderer-accessibility``` or by setting the accessibility settings by opening ```chrome://accessibility/``` in Chrome.

### What things work with only with UIA2 or only with UIA3?
Currently know are the following:
#### UIA2 only
* The WinForms Slider works as expected in UIA2 but in UIA3, it always has a range from 0-100.

#### UIA3 only
* The WinForms Spinner does not work at all in UIA2, in UIA3 you can get and set values with the nested edit control. You cannot use the RangeValuePattern neither in UIA2 nor in UIA3.

### Various strange behaviour encountered
* The native GetClickablePoint might return an exception but the property ClickablePoint returns a correct point.