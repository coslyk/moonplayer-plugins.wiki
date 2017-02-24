### Plug-ins tutorial
MoonPlayer supports plug-ins. As programmer you can easily write a plug-in using Python.

Now I introduce you how to write it. Here is a sample code.

**（Python code）**

```
# -*- coding: utf-8 -*-

import moonplayer

res_name = 'Cornhub videos'

tags = ['All', 'Comedy', 'Danger', 'Historic', 'Romantic', 'Others']

countries = ['All', 'USA', 'China', 'Hongkong', 'Japan', 'England', 'Franch', 'Others']

def explore(tag, country, page):
    url = do_something_with(tag, country, page)
    moonplayer.download_page(url, explore_cb, param)
    
def explore_cb(content, data):
    parse_the_downloaded_content(content)
    result = make_a_result_list_like_this = [
        {'name': name1, 'url': url1, 'pic_url': pic_url1},
        {'name': name2, 'url': url2, 'pic_url': pic_url2}
    ]
    moonplayer.res_show(result)

def search(key, page):
    result = do_something_with(key, page)
    moonplayer.res_show(result)
    
def load_item(url):
    do_something_with(url)
    result = make_a_result_dict_like_this = {
        'name': name, #string
        'rating': rating, #float
        'image': url_of_preview_image, #string
        'length': length, #string
        'summary': summary, #string
        'directors': directors, #list
        'script_writers': script_writers, #list
        'players': players, #list
        'types': types, #list
        'nations': nations, #list
        'languages': languages, #list
        'dates': dates, #list
        'alt_names', alt_names, #list
        'source': [
            name_of_1st_video,
            url_of_1st_video,
            name_of_2nd_video,
            url_of_2nd_video
        ]
    }
    moonplayer.show_detail(result)
```
### Now we analyze this code
```
# -*- coding: utf-8 -*-
```
Use UTF-8 encoding. Note that all strings in the plug-ins should use UTF-8.
***
```
import moonplayer
```
Import MoonPlayer's API.
***
```
res_name = 'Cornhub videos'
```
Indicates the name of the video websites, e.g. 'Youtube'. Of course "Cornhub videos" is just a sample and does not really exists.
***
```
tags = ['All', 'Comedy', 'Danger', 'Historic', 'Romantic', 'Others']
```
Tags of videos to be shown in MoonPlayer's panel.
***
```
countries = ['All', 'USA', 'China', 'Hongkong', 'Japan', 'England', 'Franch', 'Others']
```
Countries to be shown in MoonPlayer's panel.
***
```
def explore(tag, country, page):
```
When the user click the tags/countries option in the panel, this function will be called.
* tag: Selected tag. （UTF-8 string）
* country: Selected country.（UTF-8 string）
* page: Page number.（int）

***
```
    moonplayer.download_page(url, explore_cb, param)
```
Call MoonPlayer's network function to download the data from url. Note: **Never use libraries provided py python e.g. urllib, or it will cause freezing, and never create threads in plug-ins.**
* url: Url of data to be download.（UTF-8 string）
* explore_cb: Callback function. (It will be introduced in the following)
* param: Parameter to be passed to the callback function.

***
```
def explore_cb(content, data):
```
Callback function for moonplayer.download_page()
* content: The content of the downloaded data. （UTF-8 string）
* data: download_page()'s 3rd parameter.

***
```
    result = make_a_result_list_like_this = [
        {'name': name1, 'url': url1, 'pic_url': pic_url1},
        {'name': name2, 'url': url2, 'pic_url': pic_url2}
    ]
```
Create a list containing result.
* 'name': Name of the movie.（UTF-8 string）
* 'url': Url of the movie's introduction page.（UTF-8 string）
* 'pic_url': Preview image's url. （UTF-8 string）

***
```
    moonplayer.res_show(result)
```
Show the result.
***
```
def search(key, page):
```
When the user search videos, this function will be called.
* key: Keyword. （UTF-8 string）
* page: Page number. （int）

The usage of this function is similar to explore(), so I don't explain it again.
***
```
def load_item(url):
```
When user double-click the items, this function will be called to load the movie.
* url: Movie's URL. （UTF-8 string）

***
```
    result = make_a_result_dict_like_this = {
        'name': name, #string
        'rating': rating, #float
        'image': url_of_preview_image, #string
        'length': length, #string
        'summary': summary, #string
        'directors': directors, #list
        'script_writers': script_writers, #list
        'players': players, #list
        'types': types, #list
        'nations': nations, #list
        'languages': languages, #list
        'dates': dates, #list
        'alt_names', alt_names, #list
        'source': [
            name_of_1st_video,
            url_of_1st_video,
            name_of_2nd_video,
            url_of_2nd_video
        ]
    }
```
Details of the movie.
* 'name': Name. （UTF-8 string）
* 'rating': Rating / Score.（float）
* 'image': Preview image's URL（UTF-8 string）
* 'source': Video's source url. It's a list, the 1st item is the name, 2nd is url, 3rd is name, 4th is url...and so on.

If a key is unset, MoonPlayer will show "Unknown" in detail page.

### Debuging
Place the plug-in into
* ~/.moonplayer/plugins (linux)
* ~/Library/Application Support/MoonPlayer/plugins (macOS)

and rename it to res_xx.py, then run MoonPlayer. You can get python's debug output in terminal.

### Publishing
You can publish your plug-ins
* On your own website
* by sending a pull request to this project
* by sending it to cos.lyk@qq.com
