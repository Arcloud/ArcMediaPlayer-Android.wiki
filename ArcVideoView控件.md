#### ArcVideoView控件是当虹云Android平台的视频播放控件,继承于Android TextureView,接口功能和Android原始的VideoView保持高度一致。对播放控件接口操作详细逻辑可参考[samplecode]()中的MainActivity.java，该samplecode是一个完整的简单播放应用，除了调用ArcVideoView的播放接口实现播放逻辑之外，还牵涉到一些错误处理，界面元素状态转换和控制，Activity的消息监听和处理，控件和屏幕点击事件处理，整个测试程序是按照一个简单但功能完整的普通播放器逻辑来实现的。
#### 1.平台支持
Android 4.0及以上版本
#### 2.依赖库多添加一个ArcVideoView.jar
![](https://raw.githubusercontent.com/garywang1985/MyMediaPlayer/master/image/ArcVideoViewlibs.jpg)
#### 3.ArcVideoView的主要调用接口和时序如下：  
![](https://raw.githubusercontent.com/garywang1985/MyMediaPlayer/master/image/ArcVideoView.jpg)
1. 在layout中加入ArcVideoView控件。例如，
```
  <AbsoluteLayout
           android:layout_width="640px"
           android:layout_height="480px"
           android:layout_x="50px"
           android:layout_y="50px" >
    <com.arcvideo.arcvideoview.ArcVideoView
        android:id="@+id/PlayView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />
 </AbsoluteLayout>
```  
2. 获取实例：
```
ArcVideoView  mArcVideoView = (ArcVideoView)findViewById(R.id.PlayView);
```
3. 设置各种监听Listener：
```
mArcVideoView.setOnCompletionListener(this);
mArcVideoView.setOnPreparedListener(this);
mArcVideoView.setOnVideoSizeChangedListener(this);
mArcVideoView.setOnInfoListener(this);
mArcVideoView.setOnErrorListener(this);
```
4. 如果需要进行配置，可调用mArcVideoView.getConfiguration()接口，对返回的AVConfiguration对象进行设置，例如：
```
AVConfiguration avConfig = mArcVideoView.getConfiguration();
avConfig.setFastOpen(true);
```
5. 设置播放路径：
```
mArcVideoView.setVideoPath("xxxx", "your access key", "your secret key", "your app key");
```
6. SDK会通过onPrepared通知APP可以进行正式播放了，此时可以调用`mArcVideoView.start()`接口开始播放，还可以通过`mArcVideoView.getDuration()`接口获取到视频的长度；  
7. SDK会通过`onVideoSizeChanged`通知APP视频的宽和高，APP此时可以调整ArcVideoView的宽高，以确保显示正确。  
8. 播放过程中，SDK会通过onInfo通知APP当前的播放进度，缓冲情况、百分比。  
9. 如果播放过程中需要暂停播放，可以调用：`mArcVideoView.pause()`,需要seek，则可调用：`mArcVideoView.seekTo(position)`；  
10. 播放过程中如果出错会通过onError通知(比如：网络连接失败等等)，播放结束会通过onCompletion通知App，App收到消息后应该主动停止播放；  
11. 停止播放调用`mArcVideoView.stopPlayback()`。
