### Can I use UIA2 and UIA3 at the same time?
Theoretically yes but practically it seems to have some issues. It seems that as soon as you loaded UIA2 in a process or appdomain, all further results in the same process will always be like you use UIA2 even thou you use UIA3. So the best is to have UIA2 and UIA3 in different processes

### How can I improve performance issues in an UI application which uses FlaUI?
Basically it should just work. But if you use some FlaUI methods which interact with your application itself from the UI thread of your application, you might see weird behaviors (for example if you register for the FocusChangedEvent).<br />
Best is, to use a separate task for those calls.<br />
More information: [MSDN: Understanding Threading Issues](https://msdn.microsoft.com/en-us/library/windows/desktop/ee671692%28v=vs.85%29.aspx)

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

### Can I use FlaUI with Java UI frameworks?
* JavaFX has limited support for UIA. Many of the UIA patterns are not supported but since FlaUI moves the mouse cursor and sends mouse clicks it should be possible to interact with most applications.
* Swing has no support for UIA.
* More information on using FlaUI with Java UI frameworks can be found here [#127](https://github.com/Roemer/FlaUI/issues/127)