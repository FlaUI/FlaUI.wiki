### Intro to searching
Searching controls is probably the most important things that need to be done when doing UI tests. FlaUI provides several possibilities to make this as easy as possible.
### Primary search methods
Each ```AutomationElement``` has a bunch of methods which help you with that.<br />
```FindFirst``` and ```FindAll``` can be used to fully control the search. They are pretty much redirected 1:1 to the native calls.<br />
You can pass a ```TreeScope``` to define in which scope the search should be and a ```ConditionBase```which describes what it should search.
There are convenience methods available for searching in children or descendants:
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
### Search Conditions
The search conditions describe the "where" of the search. The following conditions are available:

| Condition         | Description |
| ----------------- | ----------- |
| AndCondition      | Used to put multiple conditions together with an and |
| OrCondition       | Used to put multiple conditions together with an or |
| BoolCondition     | Used for simple true and false conditions, usually not needed |
| NotCondition      | Used to negate a condition |
| PropertyCondition | Used to search for specific properties like name or automation id |
