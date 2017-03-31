A mouse helper class is also available. You can access it by using the static ```Mouse``` class.<br />
You can do clicks (with all buttons), moves (which moves the mouse slowly to a position), directly set positions, scroll the mouse wheel horizontally or vertically or drag the mouse pointer horizontally or vertically.<br />
Examples:
```csharp
// Directly jump to the position
Mouse.Position = new Point(10, 10);
// Slowly move the mouse to the desired position
Mouse.MoveBy(100, 100);
// Press and release the middle mouse button
Mouse.Click(MouseButton.Middle);
// Scroll 2 lines
Mouse.Scroll(2);
```