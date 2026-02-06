# Personalization

Use cases include (but are not limited to) setting volume per player preferences, or environment-based loudness.

The component re-sends personalized settings when the `SpeakerToy`'s default settings are changed.

> [!NOTE]
> Settings are tied to `Player` instances. You have to manage rejoining players yourself.

Settings are cleared when the speaker is [[pooled | Pooling]]

You can access per-player settings by using the indexer: `personalization[player]`

Add the `SpeakerPersonalization` component to a `SpeakerToy` to configure different settings per player.

<details>
<summary>Add Empty Personalization</summary>


```csharp
using SecretLabNAudio.Core.Extensions;

speaker.AddPersonalization();

speaker.WithPersonalization(personalization => 
{
    // configure
});
```

The above extension methods can be used on [[audio players | AudioPlayer]] and `SpeakerToy`s.

</details>

> [!TIP]
> See also: [[example | Examples#personalization]] [[live personalized send engine | SendEngine#livepersonalizedsendengine]]

# Methods

> [!TIP]
> Use `SpeakerSettings.From(personalization) with { /* modified properties */}` to only change certain properties.

## `Override`

Sets the speaker settings for the given player.

## `Modify`

Modifies the current settings for the given player based on a delegate that transforms settings.
The current settings are null if there's no override set for the player.

## `ClearOverride`

Clears the override for the given player and sends the default settings.
