# FFmpegArguments

This is a simple struct that specifies some arguments that can be passed to FFmpeg.
You can pass this struct to most of SecretLabNAudio's FFmpeg-based utilities.

For more complex processing pipelines, check out [FFMpegCore](https://github.com/rosenbjerg/FFMpegCore)
which has an `FFMpegArguments` class that you can use (notice the difference in capitalization).
Pass its `Text` property to `FFmpegSL`

> [!TIP]
> See also: [FFmpeg documentation](https://ffmpeg.org/documentation.html)

# Building

Since `FFmpegArguments` is a struct, you can specify properties without calling the constructor with parameters.

<details>
<summary>Example</summary>

```csharp
using SecretLabNAudio.FFmpeg;

var arguments = new FFmpegArguments()
    // throws on invalid input
    .WithInput("https://download.samplelib.com/mp3/sample-6s.mp3")
    .WithLoopCount(2) // plays 3 times in total
    .WithVolumeScalar(0.5) // 50% volume
    // output to file
    .WithOutput("/path/to/output.wav");

var arguments2 = new FFmpegArguments
{
    // initializer does not throw
    Input = "https://download.samplelib.com/mp3/sample-6s.mp3",
    InputOptions = "-stream_loop 2", // plays 3 times in total
    OutputOptions = "-af volume=0.5", // 50% volume
    // output to file
    Output = "/path/to/output.wav"
};

// arguments == arguments2
```

</details>

`InputOptions` and `OutputOptions` properties are appended as is. Example: `-ss 00:00:01 -t 10s`

> [!IMPORTANT]
> The `Input` and `Output` properties must be set before building.
> They may not be whitespace, and may not contain quotation marks (`"`).
> 
> [[Processors | FFmpeg-Processors]] handle setting the `Output` property for you.