#### 1.如何获取缓冲状态，并设置和刷新缓冲百分比？
解答：当缓冲开始时 SDK 会通过 OnInfoListener 发出 MEDIA_INFO_BUFFERING_START 消息表示缓冲开始，当收到此消息后开发者可以启动一个循环，按照自己的要求每隔一定时间来更新缓冲百分比，获取缓冲百分比的函数为 getCurrentBufferingPercent()，当缓冲到达 100%时表示缓冲结
束，此时 SDK 会通过 OnInfoListener 发出 MEDIA_INFO_BUFFERING_END 消息 。

#### 2.如何设置连接超时，连接失败自动重连和接收数据超时？
解答：超时设置开发者不设置播放器内部也会有自己的默认值，如果开发者想自己更改默认设置，则可以参考如下示例代码进行设置，接口要求的时间单位为毫秒(ms):

#### 3.如何播放当虹云加密视频？
解答：当虹云加密视频的播放 App 需要做两件事：
* 按照当虹云提供的方式获取 customer id 和 content id；
* 将得到的 customer id 和 content id 设置给播放器，设置必须在 mMediaPlayer.prepareAsync()函数
被调用之前进行，设置示例代码如下：

#### 4.横竖屏切换画面显示区域不对如何调整？
分析：Android 横竖屏切换的屏幕调整是由 app 层直接进行，设置的步骤如下：
* 在 AndroidManifest.xml 中配置 android:configChanges="orientation|keyboardHidden|screenSize"属性，这样横竖屏切换时才不会销毁 Activity;
* 继承并实现 onConfigurationChanged 函数，横竖屏切换时系统会触发该函数通知应用 层；
* 在 onConfigurationChanged 函数被触发时，重新设置屏幕宽高和显示宽高，具体设置 方法请参见 SDK 的 sampleCode。

#### 5.画面被拉伸怎么调整？
分析：画面被拉升通常是由于设置的 surface 显示宽高比与视频源的实际显示宽高比不一致造成的，可以在 APP 层对显示宽高比进行正确的计算并设置给 surfaceView来解决此问题 ；
解决方法：当 SDK内部获取到真实 videoInfo 之后会通过 onVideoSizeChanged 事件将真实宽高 告诉 app,收到该消息后，app 层继续从 SDK 内部去获取 aspec-ratio，然后使用屏幕宽高， video 宽高和 aspec-ratio 这些参数来计算真正的显示宽高并设置给 surfaceView,具体的计算方法请参见 SDK 的 sampleCode 的onVideoSizeChanged 函数.

#### 6.设置 surface  时收到 Invalid Surface detected  错误是什么原因？
分析：该错误是通过 Surface 自带的接口 mSurface.isValid()来查询 surface 状态是否可用，如果为false，表示不可用即 invalid，这种情况下就会收到 Invalid Surface detected 错误消息，那么为什么会invalid 呢，可能是：
* Surface 刚被创建，还未初始化完成，如果使用的是 surfaceView，那么只有等到 surfaceCreated被执行了以后才能有效；
* Surface 已经被销毁了，却还在使用。

#### 7.使用 SDK 自带的 测试程序播放正常，开发者集成之后播放黑屏有声音。
分析：首先检查接口调用时序，对于 surfaceHolder 的设置要求 setDisplay 接口必须在 setDataSource之后和 prepareAsync（prepare）之前进行调用；如果还是黑屏，请进一步确认开发者工程下是否已经存在 libmv3_videorenderer_4.0.so 和 libmv3_videorenderer_4.2.so 库。

#### 8.在 Android5.0  以上 64  位设备出现无法播放问题
分析：通常是由于用户的 app 打包时配置了 arm64-v8a 的库文件，而我们的库是不支持 arm64 优化的，暂时没有什么优化的意义。这样如果设置了 arm64-v8a 文件夹，那么 apk安装时就会默认只安装 arm64-v8a 目录下的库，丢掉其它的库，所以就导致我们的库没有被安装到设备中，从而导致播
放时无法加载需要的库(即库找不到)；
解决办法：建议 app 不要使用 arm64-v8a 目录来存放库，直接使用 armeabi 即可。


