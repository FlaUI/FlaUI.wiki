Here is a list with the most common issues and how to solve them.

### I cannot find any elements in my main window.
This can happen if you have a splash screen and the ```app.GetMainWindow()``` somehow still returns the splash screen (even if it is already closed). You can try to use ```app.GetAllTopLevelWindows(automation)[0]``` to get the real window after the splash screen closed.

### I get "Access is denied" exceptions when trying to do anything.
This usually happens if your AUT (Application Under Test) runs elevated (as admin) and your test or application (which runs the FlaUI code) runs with less privileges. Start Visual Studio as administrator or at least the test or application as administrator.