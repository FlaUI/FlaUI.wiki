In case a test fails, it can be handy to have something available to look at to see, what could have gone wrong.

# Screenshots
FlaUI provides the possibility to capture screenshots or part of the screen. \
To use this, use the static `Capture` class from the `Capturing` namespace. \
This class has several static methods:

| Method | Description |
| --- | --- |
| Screen | Captures the entire screen. An index can be passed to capture only one screen if there are multiple monitors. |
| Element | Captures the given element. |
| ElementRectangle | Captures a given rectangle inside the given element. |
| Rectangle | Captures the given rectangle (relative to the entire screen). |

The methods return a `CaptureImage` object which can be used for certain actions (like saving to a file with `ToFile`). \
There are also overlays that can be added to a captured image. Two overlays already exists:
* MouseOverlay
* InfoOverlay

The `MouseOverlay` adds the current mouse cursor to the screenshot. \
The `InfoOverlay` adds a header/footer to the screenshot with a string in it. The string is defined in `OverlayStringFormat` and there are some default placeholders that can be used. The placeholders are:

| Placeholder| Description |
| --- | --- |
| dt | The current systems datetime, can additionally be followed with a .net format string. |
| rt | The recording timespan (needs to be set manually). |
| name | The machine name of the current system. |
| cpu | The cpu usage. |
| mem.p.tot | The physical total memory. |
| mem.p.free | The physical free memory. |
| mem.p.used | The physical used memory. |
| mem.p.free.perc | The physical free memory in percent. |
| mem.p.used.perc | The physical used memory in percent. |
| mem.v.tot | The virtual total memory. |
| mem.v.free | The virtual free memory. |
| mem.v.used | The virtual used memory. |
| mem.v.free.perc | The virtual free memory in percent. |
| mem.v.used.perc | The virtual used memory in percent. |

### Examples
```csharp
var image = Capture.Screen();
image.ApplyOverlays(new MouseOverlay(image.DesktopBounds));
image.ToFile(@"c:\temp\screen.png");
```

# Videos
FlaUI now provides (experimental) support for capturing videos. \
To record a video, use the `VideoRecorder` class. \
It uses the `ffmpeg.exe` and pipes recorded images to it to generate a h.264 video. \
Note: ffmpeg can be downloaded by using `VideoRecorder.DownloadFFMpeg(@"C:\temp")` which then returns the full path to the executable. \
You can define the framerate, the quality, the path to ffmpeg and the path to the output video. \
The last parameter is a function which defines how the video content should be captured with the `Capture` class and which overlays should be added.

### Examples
```csharp
var ffmpegPath = await VideoRecorder.DownloadFFMpeg(@"C:\temp");
_recorder = new VideoRecorder(new VideoRecorderSettings { VideoQuality = 26, ffmpegPath = ffmpegPath, TargetVideoPath = $@"C:\temp\{TestContext.CurrentContext.Test.ClassName}.mp4" }, r =>
{
    var testName = TestContext.CurrentContext.Test.ClassName + "." + (_testMethodName ?? "[Setup]");
    var img = Capture.Screen();
    img.ApplyOverlays(new InfoOverlay(img.DesktopBounds) { RecordTimeSpan = r.RecordTimeSpan, OverlayStringFormat = @"{rt:hh\:mm\:ss\.fff} / {name} / CPU: {cpu} / RAM: {mem.p.used}/{mem.p.tot} ({mem.p.used.perc}) / " + testName }, new MouseOverlay(img.DesktopBounds));
    return img;
});
```
