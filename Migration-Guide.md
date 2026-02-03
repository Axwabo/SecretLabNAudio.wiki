# Migrate from v1 to v2

v2 introduced audio processors, making resource management easier.
It's highly encouraged to use this system.

# No more manual disposal

It's important to close the file handle when you no longer use the resource.
v1 placed this responsibility on the consumer.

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
to methods that have the parameter.
To prevent the `AudioPlayer` from disposing of your provider, set `OwnsProvider` to false,
or call the `WithUnmanagedProvider` or `WithProviderOwnership` extension methods.