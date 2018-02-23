# 当虹云Android播放SDK主页
**杭州当虹科技股份有限公司的Android平台多媒体播放引擎v3.5版本SDK主要提供了本地音视频的播放和网络流媒体的播放功能，能够实现较低的性能开销达到较好播放体验。本参考文档将对该SDK的主要函数及使用进行详细的描述，以便开发者能够参考该文档进行快速的开发。本文档中提到的所有接口和定义都是针对java语言。**
## 1.SDK特性
- 支持 RTMP 和 HLS 协议的直播流媒体播放
- 支持首屏秒开
- 支持直播累计延迟优化
- 支持倍数播放
- 支持纯音频播放
- 支持后台音频播放
- 支持播放重连功能
- 支持多种画面填充模式
- 支持音量调节功能   
- 支持点播循环播放
- 支持rtsp播放
- 支持 HTTPS 协议
- 支持 http 的 DNS 异步解析
- 支持cache内seek
- 支持低功耗硬解模式
- 支持mp4 本地缓存
- 支持当虹云私有 DRM
- 支持常见的音视频文件和编码格式（MP4、mp3、flv 等）
- 支持预缓冲和多个视频同时播放
- 支持软解和MediaCodec硬解，且支持自动切换
- 接口定义与Android系统播放器MediaPlayer保持一致
- 提供ArcVideoView播放控件
## 2.快速集成
2.1 首先需要开发者或公司在当虹云后台进行注册账号，然后按照指定的方式获取AccessKey/Secret；

2.2 从SDK中拷贝ArcMediaPlayer.jar和所有so动态库文件到开发工程中,jar包拷贝到libs目录下，so拷贝到armeabi目录下。so动态库支持armv7优化以及armx64、x86架构，因此armeabi-v7或者arm64-v8a等之后增加APK的大小，并没有任何好处。  
我们**强烈建议在APK中只保留一份so库即armeabi**，即如下图  

![](https://raw.githubusercontent.com/garywang1985/MyMediaPlayer/master/image/libs.jpg)


2.3 APP 需要给 SDK 开一些权限，权限配置文件为 AndroidManifest.xml，权限项如下：

    <uses-permission android:name="android.permission.WRITE_SETTINGS" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.RAISED_THREAD_PRIORITY" />
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS" />
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.READ_LOGS"/>    

2.4 ArcMediaPlayer 的主要接口调用和时序如下：

- 创建 player 对象： `ArcMediaPlayer mMediaPlayer = new ArcMediaPlayer();`
- 设置 context 和 configfile: `mMediaPlayer.setConfigFile(context, configFile);`
- 设置鉴权参数：`mMediaPlayer.validate(this, accessKey, secretKey, appKey);`
- 设置播放 url 之前调用：`mMediaPlayer.reset();`
- 设置播放地址 `mMediaPlayer.setDataSource(m_strURL,headers);`headers 可以为空
- 设置各种监听 Listener：
```
     mMediaPlayer.setOnCompletionListener(this);
     mMediaPlayer.setOnPreparedListener(this);
     mMediaPlayer.setOnVideoSizeChangedListener(this);
     mMediaPlayer.setOnInfoListener(this);
     mMediaPlayer.setOnErrorListener(this);
```
- 设置 SurfaceHolder 给播放器，用于播放显示：`mMediaPlayer.setDisplay(SurfaceHolder)`，如果没有 SurfaceHolder 则可以直接设置 Surface：`mMediaPlayer.setSurface(Surface);`设置的时机一般在surfaceCreated/surfaceChanged之后。
- 开始播放准备(使用前面设置的 m_strURL 和其它参数进行播放准备工作)调用接口 `mMediaPlayer.prepareAsync()`，准备工作做完SDK会通过 `onPrepared` 通知 APP;
- 如果播放过程中需要 seek，则可调用：`mMediaPlayer.seekTo(position)；`
- 播放过程中如果出错SDK会通过 `onError` 通知(比如：网络连接失败等等)，有提示信息SDK会通过`onInfo` 通知(比如：缓冲开始、缓冲结束等等);
- 播放结束SDK通过 `onCompletion` 通知 App，App 收到消息后应该主动停止播放；
- 停止播放调用 `mMediaPlayer.stop()；`
- 进程退出时调用 `mMediaPlayer.release()`释放所有资源，调用该函数后下次播放必须全部重新创建ArcMediaPlayer。
