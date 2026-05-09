# Examples

List of practical examples:

- [Music Playback](#music-playback)
- [Multiple Speakers](#multiple-speakers)
- [Lobby Music Plugin](#lobby-music-player)
- [Soundtracks](#soundtracks)
- [Personalization](#personalization)
- [Mixing](#mixing)
- [Playlists](#playlists)
- [Queueing](#queueing)

> [!TIP]
> Check out the [demo](https://github.com/Axwabo/SecretLabNAudio/blob/main/SecretLabNAudio.Demo)
> to see examples of custom sample providers.
> 
> See also: [[providers | Providers]] [[file reading | Streaming]]

# Music Playback

When the playback ends, the audio player is pooled.
Pooling counts as destroying (disables the component), so the stream will be disposed.

<details>
<summary>Simple Code</summary>

```csharp
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;
using UnityEngine;

public static void PlayMusicOneShot(Vector3 position, string path)
{
    AudioPlayerPool.RentDefault(position)
        .PoolOnEnd()
        .UseFile(path);
}
```

</details>

<details>
<summary>File Readability Check</summary>

This version of the code doesn't create the player if the file is not readable.

```csharp
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Extensions.Processors;
using SecretLabNAudio.Core.Processors;
using SecretLabNAudio.Core.Pools;
using UnityEngine;

public static void PlayMusicOneShot(Vector3 position, string path)
{
    // if not using C# 14, the line below would use
    // the StreamProcessorExtensions class
    if (!StreamAudioProcessor.TryCreateFromFile(path, false, out var processor))
        return;
    AudioPlayerPool.RentDefault(position)
        // the processor is disposed when the player is pooled/destroyed
        .Use(processor)
        .PoolOnEnd();
}
```

</details>

# Multiple Speakers

When cloning the player's output, SpeakerToys are rented from the [[pool | Pooling]]

Each speaker can have different [[settings | Home#SpeakerSettings]] while they play the same audio.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;

var player = AudioPlayerPool.Rent(Config.Settings, position: Config.MainSpeakerLocation)
    .Use(processor)
    .CloneOutput(Config.OtherSpeakerLocations)
    .PoolOnEnd();
```

> [!TIP]
> See also: [[groups | Groups]]

# Lobby Music Player

> [!CAUTION]
> Do **not** use null-conditional operators (`.?`) with Unity objects.
> [Why?](https://discussions.unity.com/t/simple-question-about-null-conditional-operator/756002/5)

This is a simple implementation of a music player that plays one file.

<details>
<summary>Plugin Class</summary>

```csharp
using System;
using System.IO;
using LabApi.Events.Handlers;
using LabApi.Loader;
using LabApi.Loader.Features.Plugins;
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;

public sealed class LobbyMusic : Plugin
{

    public override string Name => "LobbyMusic";
    public override string Description => "Plays a song in the lobby";
    public override string Author => "Author";
    public override Version Version => GetType().Assembly.GetName().Version;
    public override Version RequiredApiVersion { get; } = new(1, 1, 5);

    private AudioPlayer? _player;

    public override void Enable()
    {
        ServerEvents.WaitingForPlayers += PlayAudio;
        ServerEvents.RoundStarted += StopAudio;
    }

    public override void Disable()
    {
        StopAudio();
        ServerEvents.WaitingForPlayers -= PlayAudio;
        ServerEvents.RoundStarted -= StopAudio;
    }

    private void PlayAudio()
    {
        var path = Path.Combine(this.GetConfigDirectory().FullName, "lobby.mp3");
        var settings = SpeakerSettings.GloballyAudible with {Volume = 0.2f};
        _player = AudioPlayer.Create(settings).UseFile(path, true);
    }

    private void StopAudio()
    {
        // do not use null-conditional operators (.?) with Unity objects
        if (_player != null)
            _player.Destroy();
    }

}
```

</details>

# Soundtracks

<details>
<summary>Data Store Implementation</summary>

```csharp
using LabApi.Features.Stores;
using LabApi.Features.Wrappers;
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.SendEngines;

public sealed class SoundtrackStore : CustomDataStore<SoundtrackStore>
{

    private static readonly SpeakerSettings Settings = new()
    {
        IsSpatial = false,
        MaxDistance = 1,
        Volume = 0.2f
    };

    private readonly AudioPlayer _player;

    public SoundtrackStore(Player owner) : base(owner) 
        => _player = AudioPlayer.Create(
            Settings,
            parent: owner.GameObject!.transform  // destroy with the owner
        ).WithSendEngine(new SpecificPlayerSendEngine(owner));

    // no exception; the track won't change if the file isn't readable
    public void ChangeTrack(string path) => _player.UseFileSafe(path);

}
```

</details>

<details>
<summary>Register Data Store</summary>

```csharp
using LabApi.Events.Arguments.PlayerEvents;
using LabApi.Events.Handlers;
using LabApi.Features.Stores;

public override void Enable()
{
    CustomDataStoreManager.RegisterStore<SoundtrackStore>();
    PlayerEvents.Joined += OnJoined;
}

// force initialization of the store
private void OnJoined(PlayerJoinedEventArgs ev)
    => ev.Player.GetDataStore<SoundtrackStore>();
```

</details>

<details>
<summary>Optional Extension Method</summary>

```csharp
using LabApi.Features.Stores;
using LabApi.Features.Wrappers;

public static class PlayerExtensions
{

    public static void ChangeTrack(this Player player, string path)
        => player.GetDataStore<SoundtrackStore>().ChangeTrack(path);

}
```

</details>


# Personalization

This example makes the speaker 3D if the player is close to it.

<details>
<summary>Code</summary>

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using UnityEngine;

private const float SpatialRange = 10;

private static readonly SpeakerSettings Near = new()
{
    IsSpatial = true,
    MinDistance = 2,
    MaxDistance = SpatialRange + 2,
    Volume = 1
};

private static readonly SpeakerSettings Far = SpeakerSettings.GloballyAudible with {Volume = 0.1f};

public static void BeepLoop(Vector3 position)
{
    AudioPlayer.Create(Far, position)
        .UseShortClip("beep", true)
        .WithLivePersonalizedSendEngine((player, _) => 
    {
        if (Vector3.Distance(player.Position, position) > SpatialRange)
            return null; // default (Far) settings
        return Near;
    });
}
```

</details>

# Mixing

To play multiple sources at once, call one of the `Mix...` extension methods.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;

AudioPlayer.CreateGlobal()
    .MixFile("/path/to/first/track.mp3", true, 0.5f) // looped, 50% volume
    .MixShortClip("SoundEffect", true) // looped, 100% volume
    .MixFile("/path/to/second/track.ogg"); // plays once, 100% volume
```

> [!CAUTION]
> `MixFile` throws if the file was not found, or if its file type is not supported.
> Use the `MixFileSafe` extension method to skip unreadable files.

> [!NOTE]
> In this example, the audio player is only destroyed when the round restarts
> because the first track and the short clip are being looped.

# Playlists

The [[LazyPlaylist | LazyPlaylist]] lets you define a list of items to play one after another,
while allowing for shuffling, and repeating one item or the entire playlist.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Extensions.Processors;

AudioPlayer.CreateGlobal().UsePlaylist(
    playlist => playlist.RepeatAll()
        // .AutoShuffle()
        .AddFile("/path/to/first/track.mp3")
        .AddShortClip("Jingle")
        .AddFiles(
            "/path/to/second/track.wav",
            "/path/to/third/track.ogg"
        )
);
```

# Queueing

To play sources one after another, call one of the `Enqueue...` extension methods.
The next source will be played when one ends.

> [!NOTE]
> Queueing pre-allocates each processor, meaning more resource usage and open file handles.

```csharp
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;

AudioPlayerPool.RentGloballyAudible()
    .PoolOnEnd() // returns the player even if EnqueueFile threw an exception 
    .EnqueueFile("/path/to/first/track.mp3")
    .EnqueueShortClip("SoundEffect")
    .EnqueueFile("/path/to/second/track.ogg");
```

> [!CAUTION]
> `EnqueueFile` throws if the file was not found, or if its file type is not supported.
> Use the `EnqueueFileSafe` extension method to skip unreadable files.
