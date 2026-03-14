# FFmpeg

[FFmpeg](https://ffmpeg.org/) is a complete, cross-platform solution to record, convert and stream audio and video.

The `SecretLabNAudio.FFmpeg` module adds FFmpeg-based utilities.

> [!NOTE]
> The module's beta version is currently on the `ffmpeg` branch.

Using FFmpeg to read a file or a network stream is useful to eliminate
the time required to decode streams in the SCP:SL process.
However, this introduces the cost of starting a separate process,
which leads to higher memory usage on the machine.

Consider reading from a file with a [[supported format | Formats]]

If the format may be unsupported, or if the input source
is a URL, call the `UseFFmpeg` method on an `AudioPlayer`

> [!IMPORTANT]
> The input must not be null or whitespace,
> and it must not contain quotation marks (`"`).

<details>
<summary>Examples</summary>

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Pools;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.FFmpeg.Extensions;

AudioPlayerPool.Rent(SpeakerSettings.GloballyAudible)
    .UseFFmpeg("https://download.samplelib.com/mp3/sample-6s.mp3")
    .PoolOnEnd();
```

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Pools;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.FFmpeg;
using SecretLabNAudio.FFmpeg.Extensions;

var arguments = new FFmpegArguments()
    .WithInput("https://download.samplelib.com/mp3/sample-6s.mp3")
    .WithLoopCount(2); // plays 3 times in total

AudioPlayerPool.Rent(SpeakerSettings.GloballyAudible)
    .UseFFmpeg(arguments)
    .PoolOnEnd();
```

</details>

> [!TIP]
> See also: [[installing FFmpeg | FFmpeg-Installation]] [[adding short clips | FFmpeg-Short-Clips]]
> [[FFmpeg-based audio processors | FFmpeg-Processors]]

# Argument Building

The [[FFmpegArguments | FFmpegArguments]] struct is a simple object to handle basic arguments.

`FFmpegSL` and extensions accept a string or this struct when starting the FFmpeg process.

> [!TIP]
> See also: [FFmpeg documentation](https://ffmpeg.org/documentation.html)
