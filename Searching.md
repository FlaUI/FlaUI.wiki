Searching controls is probably the most important things that need to be done when doing UI tests. FlaUI provides several possibilities to make this as easy as possible.<br />
Each ```AutomationElement``` has a bunch of methods which help you with that.<br />
```FindFirst``` and ```FindAll``` can be used to fully control the search. They are pretty much redirected 1:1 to the native calls.<br />
Since the most used search methods are searching for childs or in the descendants, there are convenience methods available for that:
* FindFirstChild
* FindAllChildren
* FindFirstDescendant
* FindAllDescendants

Examples:<br />
```
// Full manual search and condition creation
var child = parent.FindFirst(TreeScope.Children, new PropertyCondition(Automation.PropertyLibrary.Element.AutomationIdProperty, "someId"));
```
```
// Using the convenience method and the ConditionFactory
var child = parent.FindFirstChild(ConditionFactory.ByAutomationId("someId"));
```
```
// Using the convenience method and the func notation
var child = parent.FindFirstChild(cf => cf.ByAutomationId("someId"));
```