# Introduction to caching
UIA directly supports caching. Caching makes the most sense if you have a lot of (static) controls where you need to get information from.<br />
For example, when you have a huge grid and you want to have the value of each cell. Here it would make sense to cache the value property of all descendants of the grid.<br />
FlaUI tries to encapsulate most logic and makes it easier to enable caching for a part of your code.<br />
In general, you create and activate a cache object, then you perform **one** search with that cache request and then all property requests are performed on the cached values. If you try to access a property which is not cached, an exception will be thrown.

# CacheRequest object
To enable caching, you need a ```CacheRequest```object. This object contains the following important members:

| Property | Description |
| -- | -- |
| AutomationElementMode | Contains the mode of the elements in the cache. This can be ```none``` which means that the cached object does not have a reference to the ui item (for example to get live values or call pattern methods) or ```Full``` which means it has a reference so you can further use the item to work with. |
| TreeFilter | Can be used to define a filter on what elements need to be cached. |
| TreeScope | Defines in which scope elements are cached. The scope starts from the elements which are found. So if you use ```Children``` only the children of the found elements are cached but not the elements itself! You usually want ```Element``` or ```Subtree```.|
| Patterns | Defines the patterns that should be cached. Note that calling a pattern method still calls it on the live item. Also note that you need to add the properties of the pattern you want to have cached as well. |
| Properties | Defines the element or pattern properties you want to have cached. |

# Usage
Using the cache is fairly straight forward.
1. Create the ```CacheRequest``` object and fill it with the things to cache
2. Activate the ```CacheRequest```
3. Use **one**```FindXXX``` methods as usual
4. Access the properties or the `CachedParent`/`CachedChildren` of the found objects as usual

## Example
### Example which caches an already found element itself
In this example, an element that was already found is now searched again with caching enabled.
In this case, the properties `AutomationId` and `Name` are cached so the two console outputs
do not perform additional uia requests.
```csharp
var cacheRequest = new CacheRequest();
cacheRequest.TreeScope = TreeScope.Element;
cacheRequest.Add(AutomationElement.Automation.PropertyLibrary.Element.AutomationId);
cacheRequest.Add(AutomationElement.Automation.PropertyLibrary.Element.Name);
using (cacheRequest.Activate())
{
	var elementCached = myElement.FindFirst(TreeScope.Element, new TrueCondition());
	Console.WriteLine(elementCached.Properties.AutomationId.Value);
	Console.WriteLine(elementCached.Properties.Name.Value);
}
```
### Example to print all cell values in a grid
In this example, the rows and cells of a grid are cached.
Here the name property of all descendants is cached.
Note the usage of `CachedChildren` to access the cells in each row.
```csharp
var grid = <FindGrid>.AsGrid();
var cacheRequest = new CacheRequest();
cacheRequest.TreeScope = TreeScope.Descendants;
cacheRequest.Add(Automation.PropertyLibrary.Element.Name);
using (cacheRequest.Activate())
{
    var rows = _grid.Rows;
    foreach (var row in rows)
    {
        foreach (var cell in row.CachedChildren)
        {
            Console.WriteLine(cell.Name);
        }
    }
}
```

# Further Usage
## Using Push and Pop
You can use ```Push``` and ```Pop``` to start cache requests instead of the ```using```.
## Temporarily force no caching
If you want a particular request to a property to be not cached, you can use:
```csharp
using (CacheRequest.ForceNoCache())
{
	// This call always use the not cached value
	myElement.Properties.Name.Value;
}
```
## CachedParent and CachedChildren
Depending on the ```TreeScope``` you have chosen, you can use the ```CachedParent``` or ```CachedChildren``` object of any ```AutomationElement``` to navigate thru elements without searching.