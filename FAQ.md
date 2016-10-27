h4. Q: Certain controls do not show in FlaUInspect or show strange errors.

*A:* First you can try to start FlaUInspect as admin since it only can see controls which have the same or a lower privilege. Additionally check the bitness of your applications. There can be some problems if the app to inspect is 64 bit and FlaUInspect was started as 32 bit (example tree view items in WinForms).