This page lists the API that you can use in plug-ins.
# Settings:
These APIs allows you to change MoonPlayer's settings.
### moonplayer.bind_referer(host, referer):
Some websites require referer in http request. This function tells MoonPlayer to set a fake referer, if the host of the url is "host".
* host: The host of the video, e.g. "k.youku.com". (UTF-8 string)
* referer: Url of the fake referer. (UTF-8 string)

Example:
```
moonplayer.bind_referer('k.youku.com', 'http://static.youku.com')
```

### moonplayer.force_unseekable(host):
Some website does not allow "Range" in http request, or it will return HTTP-403 error (e.g. tv.sohu.com). To solve this problem, we force ffmpeg/libav to set the stream unseekable. Note that the video is not totally unseekable, it's still possible to seek within cache.
* host: The host of the video, e.g. "k.youku.com". (UTF-8 string)

Example:
```
# Enable MoonPlayer to play videos from tv.sohu.com
moonplayer.force_unseekable('data.vod.itc.cn')
```

# Network:
In plug-in, you should use these functions to get/post network data. **Never use libraries provided by python, e.g. urllib, or it will cause freezing, and never create threads in plug-ins.**
### moonplayer.download_page(url, callback_func, param[, referer]):
Download data from url.
* url: Url of data to be download.（UTF-8 string）
* callback_func: Callback function.
* param: Parameter to be passed to the callback function.
* referer: Referer in http request. (UTF-8 string)

Example:
```
# Note that "Cornhub videos" is just a sample and does not exist
def search(key, page):
    url = 'http://api.cornhub-videos.com/search?key=%s&page=%i' % (key, page)
    moonplayer.download_page(url, search_cb, None)

def search_cb(content, param):
    result = parse(content)
    moonplayer.res_show(result)
```

### moonplayer.post_content(url, post_data, callback_func, param[, referer]):
Post data to url and get response data.
* url: Url of data to be download.（UTF-8 string）
* post_data: data to be posted.
* callback_func: Callback function.
* param: Parameter to be passed to the callback function.
* referer: Referer in http request. (UTF-8 string)

### moonplayer.final_url
A UTF-8 string, indicates the url after redirection when using the two functions above.

Example:
```
url = 'http://www.google.com'
moonplayer.download_page(url, redirection_example_func, url)

def redirection_example_func(content, origin_url):
    if moonplayer.final_url != origin_url:
        print 'Url is redirected'
    else:
        print 'Url is not redirected'
```

# Dialog:
These functions show dialog window on screen.
### moonplayer.warn(text):
Show a warning dialog.
* text: Text to be shown.

Example:
```
moonplayer.warn('Naive! I am angry!')
```

### moonplayer.question(text):
Show a question dialog. Returns boolean value.
* text: Text to be shown.

Example:
```
if moonplayer.question('Are you OK?'):
    do_something()
```

# Show results
### moonplayer.res_show(result):
### moonplayer.show_detail(result):
See [PluginsTutorial](https://github.com/coslyk/moonplayer-plugins/wiki/PluginsTutorial) for details of the two functions' usage.