### Table of Contents
1. [Intro to searching](#intro-to-searching)
2. [Primary search methods](#primary-search-methods)
3. [Search Conditions](#search-conditions)
3. [Searching by XPath](#searching-by-xpath)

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

There is also a ```FindFirstNested``` and ```FindAllNested``` method where you can pass an array of conditions and it searches each level of the array in the children of the previous one.

Examples:<br />
```csharp
// Full manual search and condition creation
var child = parent.FindFirst(TreeScope.Children, new PropertyCondition(Automation.PropertyLibrary.Element.AutomationIdProperty, "someId"));
```
```csharp
// Using the convenience method and the ConditionFactory
var child = parent.FindFirstChild(ConditionFactory.ByAutomationId("someId"));
```
```csharp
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

Conditions can be either directly created or with the ```ConditionFactory``` (available on any element).

### Searching by XPath
Use ```FindFirstByXPath``` and ```FindAllByXPath``` to search for an element by XPath. The node name is the ```ControlType``` of the element. The element where you call the find method is the root element of the search.
Currently supported attributes are:
* AutomationId
* Name
* ClassName
* HelpText

Be aware that certain things, like searching in submenues, does not work since the search by XPath only finds elements currently available by UIA wheres submenues mostly need a click on the parent menu item to be available to UIA.
Example:
```csharp
window.FindFirstByXPath($"/MenuBar/MenuItem[@Name='File']");
```