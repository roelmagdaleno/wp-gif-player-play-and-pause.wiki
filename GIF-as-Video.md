The recommended GIF method to use in this plugin is the "**VIDEO**".

There are a lot of articles explaining why convert a GIF into a Video is the best option but the most explainable one is [this article from Google](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/replace-animated-gifs-with-video).

So when I developed this plugin I used that article as reference.

## Requirements

By default the video option is disabled until the plugin checks the next tools are installed in your server:

### [FFmpeg](https://ffmpeg.org/download.html)

This is the main library to convert the GIF files to video files. The plugin won't let you select the video option in the plugin options page unless you already have installed the FFmpeg library.

### [shell_exec](https://www.php.net/manual/en/function.shell-exec.php)

This is a PHP function that allow you to run server commands in your PHP code. In some servers this PHP function is disabled due to security reasons.

This PHP function is the solution for now to execute the ffmpeg command in your server. But if you know another way to execute it you can make a PR.

**If you don't know how to install/enable the previous requirements contact your hosting support to do it.**

## Video Formats & Commands

When you select the video option as GIF Method the plugin will convert your GIF file to a video with two formats:

* WebM
* MP4

To convert a GIF file to WebM format we're using this command:

```
ffmpeg -i <gif_path> -c vp9 -b:v 0 -crf 41 <video_output_path>
```

And for MP4 with Safari compability is:

```
ffmpeg -i <gif_path> -b:v 0 -crf 25 -f mp4 -vcodec libx264 -pix_fmt yuv420p <video_output_path>
```

Both commands were extracted from the Google article I mentioned above.

By default, the WebM file will always the first one to be executed. If for some reason the WebM file doesn't exists or your browser can't play it the next video (MP4) will show.

## Can I add more video formats?

Yes, you can.

The plugin has some amazing filter hooks to change multiple behavior, [check the wiki](https://github.com/roelmagdaleno/wp-gif-player-play-and-pause/wiki/Hooks) but before add a new video format you will need the ffmpeg command to run.

## Fallback

If for any reason your current GIF Player as Video doesn't have any video source the plugin will render the default GIF Player (GIF) as fallback.