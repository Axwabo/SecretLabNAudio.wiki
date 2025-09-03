# Monitoring Audio Output

Implement the `IAudioPacketMonitor` interface to monitor the output of an [[audio player | AudioPlayer]]

It defines two methods:

- `OnRead(ReadOnlySpan<float>)` - when at least 1 sample was read
- `OnEmpty()` - when no samples were read

The buffer's length is the amount of samples that were read, you can operate on the whole span.

Output monitoring is independent of the sample provider. It can be used e.g. for
[visualizing audio](https://github.com/Axwabo/SecretLabNAudio/blob/main/SecretLabNAudio.Demo/TextVisualizer.cs)

The monitor is not affected by `MasterAmplification`

> [!NOTE]
> The `ReadOnlySpan` struct can be found in `mscorlib.dll` (server assemblies).
> Add `<DisableImplicitFrameworkReferences>true</DisableImplicitFrameworkReferences>` to your csproj and reference it.
