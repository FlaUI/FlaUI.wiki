A touch helper class is available to simulate various touch inputs.<br />
You can access it by using the static ```Touch``` class.<br />
The following methods can be found there:

### Tap
Performs a tap at the given point(s).
```csharp
var point = new Point(100, 100);
Touch.Tap(point);
```

### Hold
Holds the given point(s) for a certain amount of time.
```csharp
var point = new Point(100, 100);
Touch.Hold(TimeSpan.FromSeconds(2), point);
```

### Drag
Drags the given point from the start to the end point.
```csharp
var startPos = new Point(100, 100);
var endPos = Point.Add(startPos, new Size(100, 0));
Touch.Drag(TimeSpan.FromSeconds(2), startPos, endPos);
```

### Transition
Generic drag version for multiple points where each point can have a different start and end point.
```csharp
// Simultaneously moves one touch point down and the other sideways
var point1 = Tuple.Create(
    new Point(100, 100),
    new Point(100, 200)
);
var point2 = Tuple.Create(
    new Point(100, 100),
    new Point(200, 100)
);
Touch.Transition(TimeSpan.FromSeconds(2), point1, point2);
```

### Pinch
Performs a two-finger pinch gesture.
```csharp
var centerPoint = new Point(100, 100);
var startRadius = 0;
var endRadius = 100;
Touch.Pinch(centerPoint, startRadius, endRadius, TimeSpan.FromSeconds(2));
```

### Rotate
Performs a two-finger rotate gesture where one finger is at the center and the second is rotated around it.
```csharp
var centerPoint = new Point(100, 100);
var radius = 200;
var startAngle = 0;
var endAngle = 2 * Math.PI
Touch.Rotate(centerPoint, radius, startAngle, endAngle, TimeSpan.FromSeconds(3));
```
