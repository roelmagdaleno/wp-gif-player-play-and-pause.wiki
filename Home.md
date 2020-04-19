# WP GIF Player - Play & Pause

Insert GIFs that can be played and paused into your WordPress posts and pages using shortcodes and Gutenberg blocks.

## Requirements

By default the plugin doesn't need anything to work with GIF and Canvas players but if you want to use Video players you will need two things:

### [FFmpeg](https://ffmpeg.org/download.html)

This is the main library to convert the GIF files to video files. The plugin won't let you select the video option in the plugin options page unless you already have installed the FFmpeg library.

### [shell_exec](https://www.php.net/manual/en/function.shell-exec.php)

This is a PHP function that allow you to run server commands in your PHP code. In some servers this PHP function is disabled due to security reasons.

This PHP function is the solution for now to execute the ffmpeg command in your server. But if you know another way to execute it you can make a PR.

If you don't know how to install/enable the previous requirements contact your hosting support to do it.