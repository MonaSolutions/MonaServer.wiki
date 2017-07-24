# Welcome to the MonaServer wiki!

[Complete documentation of MonaServer](http://www.monaserver.ovh/manual.html)

## Screen sharing/Capture the screen

 - The best project for this is [OBS Studio](https://obsproject.com/). It is complete, free and open source. You'll find the guide [here](https://obsproject.com/forum/resources/how-to-set-up-your-own-private-rtmfp-server-using-monaserver.153/) and a video tutorial [here](https://www.youtube.com/watch?v=8JeOv4Mv7rg).

 - ffmpeg

## Share a stream/camera

 - ffmpeg,
 - [FMLE](http://www.adobe.com/it/products/flash-media-encoder.html), this is the adobe software for publishing the camera,
 - Flash player, you can find a sample of video publisher [here](http://raspi.monaserver.ovh/MonaClients/VideoPublisher/),
 - gstreamer,

## Share a video file

 - ffmpeg,
 - gstreamer,

## Play a publication

 - Flash Player, you can find a sample of video player [here](http://raspi.monaserver.ovh/MonaClients/VideoPlayer/),
 - [Vlc](http://www.videolan.org/vlc/), with RTMP or RTSP (beta version for now),
 - ffplay (which is part of ffmpeg),
 - and a lot of other software... They just need to support one of our protocols (RTMP, RTMFP, HTTP, Websocket or RTSP).

## Others

There are a lot of other use case for MonaServer : 
 - Object or file sharing,
 - P2P Games,
 - websites,
 - screen control (an example [here](https://www.kickstarter.com/projects/1781707328/swyo-play-your-pc-games-anywhere)),
 - industrial dynamic applications,
 - and everything you can imagine, MonaServer is a generic server which can serve all purposes!

You can see some samples [here](http://www.monaserver.ovh/samples.html).
