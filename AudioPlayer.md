# AudioPlayer

To play audio, [create](#instantiation) an `AudioPlayer` and use extension methods (e.g. `UseFile` or `UseShortClip`)
to specify what it should play. The AudioPlayer is always attached to a speaker.

Most extension methods return the player itself, so you can chain calls (builder pattern).

> [!TIP]
> See also: [[supported formats | Formats]] and [useful extension members](#extensions)

For more granular control, use [[audio processors | Providers#IAudioProcessor]] or
a custom [[ISampleProvider | Providers]]

# How It Works

Audio samples are provided by a [sample provider](#sampleprovider)

The player keeps track of how many packets need to be sent using `Time.deltaTime`

At a stable 60 TPS, this means 1-2 packets every frame. 1 packet is 480 samples.
When no samples are read, [the buffer is cleared](#clearbuffer)

The player reads audio if `IsPaused` is false and the provider is not null, regardless of
[send engine](#sendengine) or [output monitor](#outputmonitor)

Right before encoding, the samples may be [amplified](#masteramplification) regardless of provider or monitor.

> [!NOTE]
> When the component is disabled, it will be reset, and the [Destroyed](#destroyed) event will be invoked.
> This usually happens when the speaker is [[pooled | Pooling]]

## Execution Sequence

When a packet needs to be processed (at least 480 samples should be read), the method runs as follows,
repeating until less than 480 samples are needed:

1. Return if `IsPaused` is true or if the `SampleProvider` is null
2. Read from the provider
3. If 0 samples were read:
   - Set `HasEnded` to true
   - Clear the buffer
   - Invoke the `OutputMonitor`'s `OnEmpty` method
   - Invoke the `NoSamplesRead` event
   - Invoke the `Ended` event if `HasEnded` was previously `false`
   - Unset the provider if `AlwaysRead` is `false`
   - Return
4. If less than 480 samples were read:
   - Pad the packet with silence
   - Set `HasEnded` to true
   - Clear the buffer
   - Invoke the `Ended` event if `HasEnded` was previously `false`
   - Unset the provider if `AlwaysRead` is `false`
5. Invoke the `OutputMonitor`'s `OnRead` method
6. Return if the `SendEngine` is null
7. Amplify the read samples if `MasterAmplification` is not 1
8. Encode the samples with Opus
9. Pass the encoded data as an `AudioMessage` to the `SendEngine`

# Instantiation

You can obtain an audio player by calling:

- `AudioPlayerPool.Rent` - recommended method, read more [[here | Pooling]]
- `AudioPlayer.Create`
- the `AddAudioPlayer` extension method on a `SpeakerToy`

# Properties

## `Id`

Gets or sets the controller ID of the speaker.
If multiple speakers share the same ID, audio from the player will be heard from each of them.

See also: [[grouping speakers | Groups]]

## `Speaker`

The `SpeakerToy` this component is attached to (read-only).

## `SampleProvider`

This is the interface which provides audio samples. May be null.

When changing the provider, the current one (if set) may be disposed automatically.
See: [OwnsProvider](#ownsprovider)

The `OwnsProvider` property is set to whether the new provider is an `IAudioProcessor`
when changing the provider.

> [!IMPORTANT]
> The provider (if not null) must have a wave format matching the following criteria:
> - 48000 Hz sample rate
> - mono (1 channel)
> - IEEEFloat encoding
>
> Use extension methods to automatically downmix & resample to the correct format.

## `OwnsProvider`

Whether to dispose of the `SampleProvider` when it's changed, and when the
player is pooled/destroyed.

This property is automatically set when the `SampleProvider` changes.

## `SendEngine`

The [[send engine | SendEngine]] that will be used to broadcast audio messages.
Set to `null` to disable encoding and broadcasting.

Defaults to `SendEngine.DefaultEngine`

## `OutputMonitor`

An optional [[packet monitor | Monitoring]] that can analyze the outputted samples. `null` by default.

The output monitor (if set) is invoked even if no [send engine](#sendengine) is specified.

## `MasterAmplification`

A volume scalar to multiply the samples by before encoding. The output monitor is not affected by this,
meaning it'll observe the samples from the provider as if they were not amplified after reading.

This property lets you amplify the volume further without wrapping
all providers into a `VolumeSampleProvider`

> [!NOTE]
> This property is different from the volume of the `SpeakerToy` itself.
> It can be used to always amplify audio, allowing for easier [[personalization | Personalization]]

## `IsPaused`

When set to true, the player will pause, no updates will be performed.

## `HasEnded`

`true` if the playback has finished during the previous update (fewer samples were read than requested).

> [!NOTE]
> This value is not updated if the player is [paused](#ispaused) or if the [provider](#sampleprovider) is null.

## `AlwaysRead`

`true` by default.

When disabled, the provider will be set to null when it reaches the end.
The provider ends if either:

- 0 samples are read
- fewer samples are read than requested


# Events

## `NoSamplesRead`

Invoked every frame when the [provider](#sampleprovider) reads 0 samples.

Before the event is invoked, [HasEnded](#hasended) is set to true, the [buffer is cleared](#clearbuffer),
and the [monitor](#outputmonitor)'s `OnEmpty` method is called.

This event is invoked before the `Ended` event.

## `Ended`

Invoked when the [HasEnded](#hasended) becomes `true`

This event is **not** invoked if `HasEnded` was true beforehand.

## `Destroyed`

Invoked when the component is destroyed.
The event also gets called when the component is disabled (when the speaker is pooled).

# Methods

## `ClearBuffer`

Sets the remaining time to 0 and clears the [single input](#single-input)'s buffer if it's a `BufferedSampleProvider`

## `Destroy`

Destroys the game object, removing the speaker and all of its components (including the audio player).

# Exception Handling

If the provider throws an exception, it is logged with Unity's logger.
The player treats this state as if no samples were read.

You can find Unity logs in the LocalAdmin logs directory:
- Linux: `~/.config/SCP Secret Laboratory/LocalAdminLogs/<port>`
- Windows: `%appdata%/SCP Secret Laboratory/LocalAdminLogs/<port>`

# Extensions

Some notable extension members are:

- `PoolOnEnd` method (only for use if [[renting | Pooling]] a player)
- `UseFile` `UseFileSafe` methods (see [[streaming | Streaming]])
- `UseShortClip` methods (see [[short clips | Short-Clips]])
- `Mixer` `Queue` properties
- `MixFile` `MixFileSafe` `MixShortClip` methods (see [mixing](#mixing))
- `UsePlaylist` method (see [playlists](#playlists))
- `EnqueueFile` `EnqueueFileSafe` `EnqueueShortClip` methods (see [queueing](#queueing))
- `Loop` method
- `CurrentTime` `TotalTime` properties
- `CloneOutput` `CreateGroup` `GetOrCreateGroup` methods (see [[groups | Groups]])
- `AddPersonalization` (see [[personalization | Personalization]])

Most methods return the AudioPlayer itself, so you can chain calls.

> [!TIP]
> See also: [[examples | Examples]]

> [!NOTE]
> The `Loop` extension method only works on [[file streams | Streaming]] and [[short clips | Short-Clips]]
> (when the [source](#source) is `ILoopable`). It must be called after setting the provider.
>
> The `CurrentTime` and `TotalTime` extension properties only work on file streams and short clips
> (when the [source](#source) is `ISeekable`)
# Advanced

The `Mixer` takes precedence over the `AudioQueue` if using both of them.
See below.

## Mixing

Use the [[Mixer | Mixer]] play multiple sources via a single `AudioPlayer`

Extension methods make using the mixer easier, e.g. `MixFile` `MixShortClip`

To create an empty `Mixer`, call `UseMixer()` and pass `keepInputs: false`

You can also add inputs via a delegate passed to the `UseMixer` extension method.

To get the current `Mixer` instance, use the `Mixer` extension property.

> [!CAUTION]
> The `UseMixer` and its consuming methods will replace the [provider](#sampleprovider)
> unless it's already a [[Mixer | Mixer]]

To remove sources from the mixer, call an extension method.

> [!NOTE]
> Calling an AudioPlayer extension method to remove a mixer input
> will do nothing if the [provider](#sampleprovider) is not a `Mixer`

## Playlists

Use the [[LazyPlaylist | LazyPlaylist]] to define a list of items to play, which allows
for automatic shuffling, and looping either one item or the entire playlist.

To create an empty `LazyPlaylist`, call the `UsePlaylist` extension method.

You can also configure the playlist via a delegate passed to the `UsePlaylist` extension method.

After creating the playlist, `Enqueue...` methods can also be used to add items.

To get the current `LazyPlaylist` instance, use the `Playlist` extension property.

> [!CAUTION]
> The `UsePlaylist` methods will replace the [provider](#sampleprovider)
> unless it's already a [[LazyPlaylist | LazyPlaylist]].
> `Enqueue...` methods default to creating an [[AudioQueue | AudioQueue]] if no playlist is found.

## Queueing

To play back sources one after another, use an [[AudioQueue | AudioQueue]]

Extension methods make it easier, e.g. `EnqueueFile` `EnqueueShortClip`

To get the current `AudioQueue` instance, use the `Queue` extension property.

> [!CAUTION]
> The `UseQueue` method will replace the [provider](#sampleprovider) with
> a new `AudioQueue` if the [single input](#single-input) is not an `AudioQueue`

## Extracting Providers

Several extension methods and properties help get an underlying provider if needed.

The requested provider may be the [sample provider](#sampleprovider) itself
if it's of the requested type.

The sections below provide some explanation and detail the steps taken
to check what to return if the [provider](#sampleprovider) is
an [[IAudioProcessor | Providers#IAudioProcessor]]

### Single Input

`SingleInputAs` attempts to get the one and only input in the `Mixer`

Checks:

1. `Mixer` with exactly 1 input matching the type: the single mixer input
2. `SampleProviderWrapper` with a source of type T: the source
3. `SampleProviderWrapper` with an `IAudioProcessor` source: pass the source to step 1
4. `ProcessorChain` with an `IAudioProcessor` source: pass the source to step 1
5. If the above don't match, `default` is returned

### Source

`SourceAs` attempts to get the original provider as type T.
This is useful for seeking or looping.

Checks:

1. `ProcessorChain` with `Source` of type T: the source
2. `ProcessorChain` with an `IAudioProcessor` source: pass the source to step 1
3. `SampleProviderWrapper` with an `IAudioProcessor` source: pass the source to step 1
4. `SampleProviderWrapper` with a source of type T: the source
5. `Mixer` with a singular `IAudioProcessor` input: pass the single input to step 1
6. `Mixer`: [single input](#single-input) as T
7. If the above don't match, `default` is returned

### Master

`MasterAs` attempts to get the final provider as type T.

Checks:

1. `ProcessorChain` with `Master` of type T: the master
2. `ProcessorChain` with an `IAudioProcessor` master: pass the master to step 1
3. `SampleProviderWrapper` with a source of type T: the source
4. `SampleProviderWrapper` with an `IAudioProcessor` source: pass the source to step 1
5. `Mixer` with a singular `IAudioProcessor` input: pass the single input to step 1
6. `Mixer`: [single input](#single-input) as T
7. If the above don't match, `default` is returned
