# LazyPlaylist

This audio processor stores a list of items, and evaluates the sample provider
for each item only when required.
This saves memory, and reduces open file handles.

Lazy playlists can be shuffled, and they support repeating one item or all items.

<details>
<summary>Example</summary>

```csharp
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Extensions.Processors;

audioPlayer.UsePlaylist(playlist => playlist.AutoShuffle()
    .RepeatAll()
    .AddFile("/path/to/track1.wav")
    .AddFile("/path/to/track2.mp3")
    .AddFile("/path/to/track3.ogg")
);
```

</details>