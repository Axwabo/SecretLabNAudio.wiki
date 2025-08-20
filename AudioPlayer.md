# AudioPlayer

The `AudioPlayer` component (attached to a `SpeakerToy`) handles audio reading & encoding.

To play the same audio through multiple speakers at once, [create](#instantiation) one `AudioPlayer`
and set the other speakers' controller IDs to that of the player.

Audio samples are provided by a [sample provider](#sampleprovider)

The player keeps track of how many packets need to be sent using `Time.deltaTime`

At a stable 60 TPS, this means 1-2 packets every frame. 1 packet is 480 samples.
When no samples are read, [the buffer is cleared](#clearbuffer)

The player reads audio if `IsPaused` is false and the provider is not null, regardless of
[send engine](#sendengine) or [output monitor](#outputmonitor)

> [!NOTE]
> When the component is disabled, it will be reset, and the [Destroyed](#destroyed) event will be invoked.
> This usually happens when the speaker is pooled.

> [!TIP]
> There are various extension methods to set properties on the audio player component.
> You can chain these methods as they return the `AudioPlayer` itself.

# Instantiation

You can obtain an audio player by calling:

- `AudioPlayerPool.Rent` - recommended method, read more [[here | Pooling]]
- `AudioPlayer.Create`
- the `AddAudioPlayer` extension method on a `SpeakerToy`

# Properties

## `SampleProvider`

This is the interface which provides audio samples. May be null.

> [!IMPORTANT]
> The provider (if not null) must have a wave format matching the following criteria:
> - 48000 Hz sample rate
> - mono (1 channel)
> - IEEEFloat encoding
>
> Use the `WithProvider` extension method to automatically downmix & resample to the correct format.

> [!TIP]
> See also: [[providers | Providers]] and [[reading from files | File-Reading]]

## `Speaker`

The `SpeakerToy` this component is attached to (read-only).

## `SendEngine`

The [[send engine | SendEngine]] that will be used to broadcast audio messages.
Set to `null` to disable encoding and broadcasting.

Defaults to `SendEngine.DefaultEngine`

## `OutputMonitor`

An optional [[packet monitor | Monitoring]] that can analyze the outputted samples. `null` by default.

The output monitor (if set) is invoked even if no [send engine](#sendengine) is specified.

## `IsPaused`

When set to true, the player will pause, no updates will be performed.

## `HasEnded`

`true` if the playback has finished during the previous update (fewer samples were read than requested).

> [!NOTE]
> This value is not updated if the player is [paused](#ispaused) or if the [provider](#sampleprovider) is null.

## `Id`

Gets or sets the controller ID of the speaker.
If multiple speakers share the same ID, audio from the player will be heard from each of them.

# Events

## `NoSamplesRead`

Invoked when the [provider](#sampleprovider) reads 0 samples.

Before the event is invoked, [HasEnded](#hasended) is set to true, the [buffer is cleared](#clearbuffer),
and the [monitor](#outputmonitor)'s `OnEmpty` method is called.

## `Destroyed`

Invoked when the component is destroyed.
The event also gets called when the component is disabled (when the speaker is pooled).

# Methods

## `ClearBuffer`

Sets the remaining time to 0 and clears the [provider](#sampleprovider)'s buffer if it's a `BufferedSampleProvider`

## `Destroy`

Destroys the game object, removing the speaker and all of its components (including the audio player).
