# Migrate from v1 to v2

v2 introduced audio processors, making resource management easier.
It's highly encouraged to use this system.

# No More Manual Disposal

It's important to close the file handle when you no longer use the resource.
v1 placed this responsibility on the consumer.
With v2 this has become easier, you should most likely
avoid disposing of resources yourself.

[[Audio processors | Providers#IAudioProcessor]] and the [[AudioPlayer | AudioPlayer]] encapsulate resources, and automatically dispose of them.
This means that you no longer need to store the `WaveStream` when playing files.

<details>
<summary>Remove manual control</summary>

```diff
-private WaveStream? _stream;
-
-public void Play(string path)
-{
-    _stream?.Dispose():
-    _stream = null;
-    player.SampleProvider = null;
-    _stream = CreateAudioReader.Stream(path);
-    player.WithProvider(_stream);
-}

+public void Play(string path) => player.UseFile(path);
```

</details>

If you still want to manage an audio resource yourself, pass `isOwned: false`
to methods that this the parameter.
To prevent the `AudioPlayer` from disposing of your provider, set `OwnsProvider` to false,
or call the `WithUnmanagedProvider` or `WithProviderOwnership` extension methods.

# Prefer Processors

- Avoid using `WaveStream` on its own, use the `StreamAudioProcessor`
- For mixing, use the `Mixer`
- To play back providers one after another, use the `AudioQueue`
- Don't nest providers, use the `ProcessorChain`

The below table shows which processors you should favor.

| Provider                    | Processor            |
|-----------------------------|----------------------|
| WaveStream                  | StreamAudioProcessor |
| MixingSampleProvider        | Mixer                |
| ConcatenatingSampleProvider | AudioQueue           |

Several `AudioPlayer` extension methods have been removed in favor of processors.

> [!IMPORTANT]
> Some new extensions differ from their old counterparts.
> See the remarks section in each method's documentation.

| v1                      | v2                             |
|-------------------------|--------------------------------|
| AddMixerInput           | `Mix`                          |
| RemoveMixerInput        | Get the `Mixer`, call `Remove` |
| RemoveAllMixerInput`    | `RemoveMixerInpupts`           |
| RemoveMixerInputsByName | `RemoveNamedMixerInputs`       |
| AddMixerShortClip       | `MixShortClipAnonymous`        |

## WithProvider

If your provider is not an [[audio processor | Providers#IAudioProcessor]],
call the `WithUnmanagedProvider` method.

If you're supplying an audio processor, call `Use` - pass `isOwned: true`
if you will manually dispose of the processor yourself.

# Removed Providers

- `LoopingRawSampleProvider` - the `RawSourceSampleProvider` now has a `Loop` property
- `LoopingWaveProvider` - use the `StreamAudioProcessor` with `Loop = true`
- While `SampleProviderQueue` isn't obsolete, you prefer the `AudioQueue`