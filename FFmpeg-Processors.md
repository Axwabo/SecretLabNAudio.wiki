# FFmpeg-based Audio Processors

> [!IMPORTANT]
> Consider [[streaming a file | Streaming]] if the file type is supported.

These audio processors read 32-bit floats from FFmpeg's standard output.

To stream live radio for example, pass the URL to the `UseFFmpeg` extension method on an `AudioPlayer` 

<details>
<summary>Example</summary>

```csharp
using SecretLabNAudio.FFmpeg.Extensions;

audioPlayer.UseFFmpeg("https://download.samplelib.com/mp3/sample-15s.mp3");
```

</details>

## AsyncFFmpegProcessorBase



## AsyncBufferedFFmpegAudioProcessor

A simple subclass of AsyncFFmpegProcessorBase. It accepts a string input source (e.g. file path, URL).

FFmpeg is started with the specified arguments.

## StreamBasedFFmpegAudioProcessor

A subclass of AsyncFFmpegProcessorBase that reads from a managed `Stream`

A delegate is invoked to fetch the stream asynchronously.
If the delegate throws an exception, the `AsyncException` property will be set.

When the stream has been resolved, FFmpeg is started, and the stream is copied to FFmpeg's standard input.
If `CopyToAsync` throws before buffering is canceled, the `AsyncException` property will be set.