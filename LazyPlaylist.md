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
    .AddFiles(
        "/path/to/track1.wav",
        "/path/to/track2.mp3",
        "/path/to/track3.ogg"
    ).AddShortClip("MySoundEffect")
);
```

</details>

# Repeat

The `RepeatMode` property controls how to loop items.

- `None` will loop nothing
- `One` loops one current item
- `All` will restart the playlist from the beginning after the last item ends
  - This will also shuffle the list if `ShuffleOnStart` is `true`

# Controls

Call the `Previous` or `Next` method to skip to a different item.

Call `Skip` to skip to the next item. This method returns true if the playlist has now ended (unlike `Next`).

Call `RestartCurrentItem` to seek the current item to the beginning.

Call `RestartPlaylist` to restart the entire playlist.

Call `EndPlaylist` to end the playlist early. In this case, the state will be set to `Ended`
which means that you have to explicitly call `RestartPlaylist` to begin playback.

Call `Clear` to remove all items and stop playback.
This method sets the state to `NotStarted` so next additions will restart the playlist automatically.