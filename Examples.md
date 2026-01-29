# Examples

Example list:

- [Music Playback](#music-playback)
- [Multiple Speakers](#multiple-speakers)
- [Lobby Music Plugin](#lobby-music-player)
- [Soundtracks](#soundtracks)
- [Personalization](#personalization)

> [!TIP]
> Check out the [demo](https://github.com/Axwabo/SecretLabNAudio/blob/main/SecretLabNAudio.Demo)
> to see examples of custom sample providers.
> 
> See also: [[providers | Providers]] and [[file reading | File-Reading]]

## Music Playback

When the playback ends, the audio player is pooled.
Pooling counts as destroying (disables the component), so the stream will be disposed.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Extensions.Processors;
using SecretLabNAudio.Core.Processors;
using SecretLabNAudio.Core.Pools;

public static void PlayMusicOneShot(Vector3 position, string path)
{
    // if not using C# 14, the line below would use
    // the StreamProcessorExtensions class
    if (!StreamAudioProcessor.TryCreateFromFile(path, out var processor))
        return;
    AudioPlayerPool.Rent(SpeakerSettings.Default, null, position)
        // the processor is disposed when the player is pooled/destroyed
        .Use(processor)
        .PoolOnEnd();
}
```

## Multiple Speakers

Simply create a `SpeakerToy` with the same controller ID as the `AudioPlayer` to mirror its output.
The speaker(s) can be placed anywhere, and they can even have different settings.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;
using UnityEngine;

public static AudioPlayer CloneOutput(this AudioPlayer player, IEnumerable<Vector3> positions)
{
    var settings = SpeakerSettings.From(player);
    foreach (var position in positions)
        SpeakerToyPool.Rent(player.Id, settings, null, position);
    return player;
}

// create player
var player = AudioPlayerPool.Rent(Config.Settings, position: Config.MainSpeakerLocation)
    .Use(processor)
    .CloneOutput(Config.OtherSpeakerLocations);
```

## Lobby Music Player

```csharp
using System;
using System.IO;
using LabApi.Events.Handlers;
using LabApi.Loader;
using LabApi.Loader.Features.Plugins;
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;

public sealed class LobbyMusic : Plugin
{

    public override string Name => "LobbyMusic";
    public override string Description => "Plays a song in the lobby";
    public override string Author => "Author";
    public override Version Version => GetType().Assembly.GetName().Version;
    public override Version RequiredApiVersion { get; } = new(1, 0, 0);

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
        _player = AudioPlayer.Create(AudioPlayerPool.NextAvailableId, settings)
            .UseFile(path, true);
    }

    private void StopAudio()
    {
        if (_player != null)
            _player.Destroy();
    }

}
```

## Soundtracks

Register the data store on enable:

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

Store implementation:

```csharp
using LabApi.Features.Stores;
using LabApi.Features.Wrappers;
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;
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
            AudioPlayerPool.NextAvailableId,
            Settings,
            owner.GameObject!.transform  // destroy with the owner
        ).WithSendEngine(new SpecificPlayerSendEngine(owner));

    // no exception; the track won't change if the file isn't readable
    public void ChangeTrack(string path) => _player.UseFileSafe(path);

}
```

Optionally, define an extension method for the player wrapper:

```csharp
using LabApi.Features.Stores;
using LabApi.Features.Wrappers;

public static class PlayerExtensions
{

    public static void ChangeTrack(this Player player, string path)
        => player.GetDataStore<SoundtrackStore>().ChangeTrack(path);

}
```

## Personalization

This example makes the speaker 3D if the player is close to it.

```csharp
using SecretLabNAudio.Core;
using SecretLabNAudio.Core.Extensions;
using SecretLabNAudio.Core.Pools;
using UnityEngine;

private const float SpatialRange = 10;

private static readonly SpeakerSettings Near = new()
{
    IsSpatial = true,
    MinDistance = 2,
    MaxDistance = SpatialRange + 2,
    Volume = 1
};

private static readonly SpeakerSettings Far = new()
{
    IsSpatial = false,
    MaxDistance = float.MaxValue,
    Volume = 0.1f
};

public static void BeepLoop(Vector3 position)
{
    AudioPlayer.Create(AudioPlayerPool.NextAvailableId, Far, null, position)
        .UseShortClip("beep", true)
        .WithLivePersonalizedSendEngine((player, _) => 
    {
        if (Vector3.Distance(player.Position, position) > SpatialRange)
            return null; // default (Far) settings
        return Near;
    });
}
```
