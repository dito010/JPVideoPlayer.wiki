* 01. 视频预加载.
* 02. 边下载边播放失败，自动回到系统的播放器进行播放.
* 03. 自动横屏.
* 04. 支持添加 http 请求 headers 吗.
* 05. 本地文件如果是中文名，会播不了。在JPVideoPlayerManager.m 第617行加句：path = path.stringByRemovingPercentEncoding; 就可以了.
* 06. iOS 11 以下要缓存完成才能播放.
* 07. 已缓存文件不需要转菊花.
* 08. 在没有缓存完视频的情况下，由WIFI切换4g停止播放，并无法再次播放！ #216

任务艰巨，时间紧张，作者自身也要先储备 `CXX` 编码能力和专业音视频技术.

关于[视频预加载]可以参见阿里闲鱼技术文章 => [短视频宝贝=慢？阿里巴巴工程师这样秒开短视频](https://mp.weixin.qq.com/s/T-yBbKhnrPQHofMB1FsNog)