# File Formats

`SecretLabNAudio.Core` itself supports `wav` and `aiff` files.
To add support for `mp3` and `ogg` containers, install the required modules
or choose the full `SecretLabNAudio` installation.

The `AudioReaderFactoryManager` class holds the factories used to create
`WaveStream`s based on file extensions. You can register your own factories.