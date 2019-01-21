* 01. 所有播放器操作异步派发到自建串行队列.
* 02. 视频预加载.
* 03. 边下载边播放失败，自动回到系统的播放器进行播放.
* 04. 自动横屏.
* 05. seekToTime 只有系统通知可以播放才可用, seekToTime 要把结果回调给使用者来判断是否成功 seek.
* 06. 支持添加 http 请求 headers 吗.
* 07. 本地文件如果是中文名，会播不了。在JPVideoPlayerManager.m 第617行加句：path = path.stringByRemovingPercentEncoding; 就可以了.
* 08. 支持 UICollectionView.
* 09. iOS 11 以下要缓存完成才能播放.
* 10. 已缓存文件不需要转菊花.

任务艰巨，时间紧张，作者自身也要先储备 `CXX` 编码能力和专业音视频技术，不知何时能完成。

关于[视频预加载]可以参见阿里闲鱼技术文章 => [短视频宝贝=慢？阿里巴巴工程师这样秒开短视频](https://mp.weixin.qq.com/s/T-yBbKhnrPQHofMB1FsNog)
