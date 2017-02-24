### moonplayer.bind_referer(host, referer):
Some websites require referer in http request. This function tells MoonPlayer to set a fake referer, if the host of the url is "host".
* host: The host of the url. (UTF-8 string)
* referer: Url of the fake referer. (UTF-8 string)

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