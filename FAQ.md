#### Certain controls do not show in FlaUInspect or show strange errors
First you can try to start FlaUInspect as admin since it only can see controls which have the same or a lower privilege. Additionally check the bitness of your applications. There can be some problems if the app to inspect is 64 bit and FlaUInspect was started as 32 bit (example tree view items in WinForms).

#### Can I use UIA2 and UIA3 at the same time?
Theoretically yes but practically it seems to have some issues. It seems that as soon as you loaded UIA2 in a process or appdomain, all further results in the same process will always be like you use UIA2 even thou you use UIA3. So the best is to have UIA2 and UIA3 in it's own process.