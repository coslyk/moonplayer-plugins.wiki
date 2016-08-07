### 插件编写指南
MoonPlayer支持插件扩展，你可以用Python语言编写插件，轻松打造属于自己的客户端！

下面通过一段Python伪代码，简要介绍一下MoonPlayer插件的编写方法。

**（Python伪代码）**

```
# -*- coding: utf-8 -*-

import moonplayer

res_name = '电视剧 - 搜狐'

tags = ['全部', '偶像', '家庭', '历史', '年代', '言情', '武侠', '古装', '都市', '农村']

countries = ['全部', '内地', '香港', '台湾', '美国', '日本', '韩国', '英国', '泰国', '其它']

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
### 下面我们解析这段代码
```
# -*- coding: utf-8 -*-
```
使用UTF-8编码。注意，MoonPlayer传给插件的字符串参数全部是UTF-8编码的。
***
```
import moonplayer
```
导入MoonPlayer的API函数。
***
```
res_name = '电视剧 - 搜狐'
```
插件的名称，会显示在MoonPlayer的影视资源页面里。
***
```
tags = ['全部', '偶像', '家庭', '历史', '年代', '言情', '武侠', '古装', '都市', '农村']
```
视频资源的类型，会显示在MoonPlayer的影视资源页面里。
***
```
countries = ['全部', '内地', '香港', '台湾', '美国', '日本', '韩国', '英国', '泰国', '其它']
```
视频资源的来源国家/地区。
***
```
def explore(tag, country, page):
```
当用户点击影视资源里的按钮时，会调用这个函数。
* tag: 被选中的标签（UTF-8 string）
* country: 被选中的国家/地区（UTF-8 string）
* page: 页码（int）

***
```
    moonplayer.download_page(url, explore_cb, param)
```
调用MoonPlayer的网络函数，下载需要用到的文件。注意：**不要使用urllib等python自带库，以免引起程序阻塞，也不要在插件中创建线程。**
* url: 需要下载的文件的地址（UTF-8 string）
* explore_cb: 回调函数，函数名不一定是explore_cb，可自定义（下面会讲）
* param: 传递给回调函数的参数

***
```
def explore_cb(content, data):
```
moonplayer.download_page的回调函数。
* content: 下载得到的内容（UTF-8 string）
* data: download_page的第三个参数，也就是之前的param

***
```
    result = make_a_result_list_like_this = [
        {'name': name1, 'url': url1, 'pic_url': pic_url1},
        {'name': name2, 'url': url2, 'pic_url': pic_url2}
    ]
```
创建一个包含解析结果的列表
* 'name': 电影/电视剧的名称（UTF-8 string）
* 'url': 电影/电视剧的URL（UTF-8 string）
* 'pic_url': 预览图的URL（UTF-8 string）

***
```
    moonplayer.res_show(result)
```
显示结果。
***
```
def search(key, page):
```
当用户在“影视资源”页的搜索框搜索内容时，会调用这个函数。
* key: 关键字（UTF-8 string）
* page: 页码（int）

用法与explore函数类似，不再详细介绍。