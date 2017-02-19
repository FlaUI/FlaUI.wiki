There are various tools around to help you inspect your application you want to test. Some of them are VisualUIAVerify, Inspect, UISpy and probably others. Most of them are old and sometimes not very stable and (if open source), a code mess to maintain.

So as an alternative, FlaUI has it's own inspector called FlaUInspect which uses what FlaUI provides.
On startup, you can choose if you want to use UIA2 or UIA3 (see [[FAQ]] why you can't use both at the same time).
###### Choose Version Dialog
[[images/flauinspect/choose_version.png]]

###### Main Screen
[[images/flauinspect/main_screen.png]]

In the ```Mode``` menu, you can choose a few different options:

| Mode | Description |
| ---- | ----------- |
| Hover Mode | Enable this mode to select the item the mouse is over immediately in FlaUInspect when control is pressed |
| Focus Tracking | Enable this mode that the focused element is always automatically selected in FlaUInspect |
| Show XPath | Enable this option to show a simple XPath to the current selected element in the StatusBar of FlaUInspect|
