# FFmpegArguments

This is a simple struct that specifies some arguments
that can be passed to FFmpeg. You can pass this struct
to most FFmpeg-based utilities.

For more complex processing pipelines, check out [FFMpegCore](https://github.com/rosenbjerg/FFMpegCore)
which has an `FFMpegArguments` class that you can use (notice the difference in capitalization).
Pass its `Text` property to `FFmpegSL`
