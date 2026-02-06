# Short Clips

> [!IMPORTANT]
> Do **not** use short clips for long files. [[stream | Streaming]] them instead.

When you want to play short sounds (e.g. sound effects),
it's best to use short clips instead of [[streaming | Streaming]] them.
Reading and seeking is faster when audio files are in memory.

The `ShortClipCache` class stores these clips after [loading](#loading-short-clips) them.

Extension methods help to play the clips back.

- `UseShortClip` replaces the `AudioPlayer`'s `SampleProvider` with the clip
- `MixShortClip` adds a clip to the player's [[Mixer | AudioPlayer#mixing]]

The `ClipName` struct can be implicitly be converted from a string,
so you can pass a string to methods that have this parameter.

> [!TIP]
> See also: [[supported file formats | Formats]]

# Loading Short Clips

Use the methods in the `ShortClipCache` class to add clips from files.
Clips will automatically be mixed down and resampled, no need to
convert them to `48000 Hz mono Ogg Vorbis` files.

- `AddAllFromDirectory` adds all clips from a specific directory
- `AddAllFromPaths` adds clips of the given paths, with an optional base directory
- `AddFromFile` loads a single clip

Most methods have a `ClipName` overload - you can pass a string to them directly.
If you don't want to trim the extensions when adding the file, pass
`trimExtension: false` or create a `ClipName` struct with the matching property.

Pass a `maxDuration` parameter to prevent adding clips longer than a threshold.

