# Adding Short Clips With FFmpeg

You can add clips to the [[ShortClipCache | Short-Clips]] with [[FFmpeg | FFmpeg-Intro]]

> [!CAUTION]
> If you pass a very long input (e.g. live stream), the server will
> hang, and most likely crash because it runs out of memory.

> [!IMPORTANT]
> Do **not** use short clips for long files. [[Stream | Streaming]] them instead.
> Pass the `maxDuration` optional parameter to discard clips that are too long
> (e.g. longer than 30 seconds).

<details>
<summary>Example</summary>

C# 14 and later:

```csharp
using SecretLabNAudio.Core.FileReading;
using SecretLabNAudio.FFmpeg;
using SecretLabNAudio.FFmpeg.Extensions;

// the file name without the extension will be the clip's name
ShortClipCache.AddFileWithFFmpeg("/path/to/clip.wav");
ShortClipCache.AddFileWithFFmpeg("/path/to/clip2.m4a");

// custom clip name
ShortClipCache.AddFileWithFFmpeg("/path/to/clip3.wav", "CustomName");

// any source
ShortClipCache.AddWithFFmpeg(
    new FFmpegArguments().WithInput("https://download.samplelib.com/mp3/sample-15s.mp3"),
    "15s-sample"
);
```

C# 13 and earlier:

```csharp
using SecretLabNAudio.FFmpeg;
using SecretLabNAudio.FFmpeg.Extensions;

// the file name without the extension will be the clip's name
ShortClipCacheExtensions.AddFileWithFFmpeg("/path/to/clip.wav");
ShortClipCacheExtensions.AddFileWithFFmpeg("/path/to/clip2.m4a");

// custom clip name
ShortClipCacheExtensions.AddFileWithFFmpeg("/path/to/clip3.wav", "CustomName");

// any source
ShortClipCacheExtensions.AddWithFFmpeg(
    new FFmpegArguments().WithInput("https://download.samplelib.com/mp3/sample-15s.mp3"),
    "15s-sample"
);
```

</details>

Use the `AddFileWithFFmpeg` extension method to add a file.
This method will not start FFmpeg if the file does not exist.

Call the `AddWithFFmpeg` method to pass a custom input (e.g. URL), which
lets you customize the input or output options (e.g. section of the stream, filters).

> [!NOTE]
> Adding clips with FFmpeg takes more time since a new process has to be started per clip.

> [!TIP]
> See also: [[FFmpegArguments | FFmpegArguments]]

If FFmpeg encountered an error while reading a short clip, the error can be found in the LocalAdmin logs:

- Linux: `~/.config/SCP Secret Laboratory/LocalAdminLogs/<port>/<file>`
- Windows: `%appdata%\SCP Secret Laboratory\LocalAdminLogs\<port>\<file>`