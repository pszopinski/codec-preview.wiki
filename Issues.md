## Looped playback

We stream the original (raw) and encoded videos through UDP sockets via `ffmpeg`. When a file finishes playing, we would like for the playback to restart. One way to achieve that seemingly easy behaviour is to use `-stream_loop -1` option. It makes `ffmpeg` loop the input stream infinite number of times. Unfortunately such streams cannot be easily processed by most video players. This may be connected with [this](https://trac.ffmpeg.org/ticket/5719) bug.

That's why we've chosen to stream a file once at a time, and then restart the process when it finishes streaming.