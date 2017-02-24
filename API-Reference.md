# Settings:
### moonplayer.bind_referer(host, referer):
Some websites require referer in http request. This function tells MoonPlayer to set a fake referer, if the host of the url is "host".
* host: The host of the url. (UTF-8 string)
* referer: Url of the fake referer. (UTF-8 string)

### moonplayer.force_unseekable(host):
Some website does not allow "Range" in http request, or it will return HTTP-403 error (e.g. tv.sohu.com). To solve this problem, we force ffmpeg/libav to set the stream with specific hosts in url unseekable. Note that the video is not totally unseekable, it can still seek within cache.
* host: The host of the video, e.g. "k.youku.com".

# Network:
### moonplayer.download_page(url, callback_func, param[, referer]):
Download content from url.
* url: Url of data to be download.（UTF-8 string）
* callback_func: Callback function.
* param: Parameter to be passed to the callback function.
* referer: Referer in http request. (UTF-8 string)

### moonplayer.post_content(url, post_data, callback_func, param[, referer]):
Post data to url and get response.
* url: Url of data to be download.（UTF-8 string）
* post_data: data to be posted.
* callback_func: Callback function.
* param: Parameter to be passed to the callback function.
* referer: Referer in http request. (UTF-8 string)

### moonplayer.final_url
A UTF-8 string, indicates the url after redirection when using the two functions above.

# Dialog:
### moonplayer.warn(text):
Show a warning dialog.
* text: Text to be shown.

### moonplayer.question(text):
Show a question dialog. Returns boolean value.
* text: Text to be shown.

# Show results
### moonplayer.res_show(result):
### moonplayer.show_detail(result):
See [PluginsTutorial](https://github.com/coslyk/moonplayer-plugins/wiki/PluginsTutorial) for details.