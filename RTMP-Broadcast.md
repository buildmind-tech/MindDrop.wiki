# Broadcast

This section talks about streaming desktop source as rtmp to servers so people watch them in a much more mature manner-flash player or directly hls on mobile. To know more about rtmp issues, visit [here](https://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol)

# Backend

The backend that receives rtmp stream is using the famous [nginx-rtmp-module](https://github.com/arut/nginx-rtmp-module), it even supports [dash](https://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP) format that may be the future of streaming. Currently we only use the automatic m3u8 slice of it.

# FFmpeg Combination

To use ffmpeg inside nw with enough flexibility, we directly use the child process to exec command line with prebuilt ffmpeg binaries. Also the screen-capture recorder is also acquired to do so. A simple and most important command is listed as below.
## Picture in picture with screen and camera

`ffmpeg -f dshow -i video="screen-capture-recorder":audio="virual-audio-capturer" -f dshow -i video="USB Camera" -filter_complex "[1]scale=iw/2:ih/2 [pip]; [0][pip] overlay=main_w-overlay_w-10:main_h-overlay_h-10" -profile:v main -level 3.1 -b:v 440k -ar 44100 -ab 128k -s 720x400 -vcodec h264 -acodec libvo_aacenc -f flv rtmp://stream.buildmind.org/drop/share/:id`

This command select two video source and one audio source and crop and resize them to one ready input, then streamit as flv through rtmp to the cloud.
