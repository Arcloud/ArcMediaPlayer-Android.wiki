#### VR播放是由当虹云的VRKit SDK实现，配合当虹云的播放器SDK能够提供VR全景视频的渲染回放以及控制的扩展功能。接口操作详细逻辑可参考[samplecode]()中的PlayerActivity.java。
#### 1.平台支持
* Android 4.2及以上版本
* 支持OpenGL ES 2.0及兼容API的设备  
#### 2.依赖库多添加一个ArcVRKit.jar
![](https://raw.githubusercontent.com/garywang1985/MyMediaPlayer/master/image/VRKitlibs.jpg)
#### 3.代码集成
* 准备工作
so库的架构: SDK自带的播放器可以覆盖对armeabi和armeabi-v7a的原生支持, 并且通过芯片级的兼容来支持arm64-v8a和x86, 因此我们**强烈建议在APK中只保留一份so库即armeabi**,  
修改Apk权限， 在AndroidManifest.xml中添加以下权限
```
<uses-feature android:glEsVersion="0x00020000" android:required="true" />
<uses-feature android:name="android.hardware.touchscreen.multitouch" />
<uses-feature android:name="android.hardware.sensor.gyroscope" />
<uses-feature android:name="android.hardware.sensor.accelerometer" />
```
* 初始化
创建获取到View之后, 首先要设置设备物理参数:
一是VR眼镜参数, 包括瞳距, 镜片中心点高度, 镜片到手机屏幕距离
二是手机屏幕的物理尺寸(当前的朝向)
并且选择默认的渲染/控制模式，如果当时播放器已初始化, 调用setMediaPlayer将播放器实例传入
* 切换Activity
在Activity的onPause中调用setMediaPlayer方法并传入null
在Activity的onResume中调用setMediaPlayer方法并传入播放器实例
* 切换模式
在任何状态下都可以切换渲染/控制模式, 并没有限制
#### 4.注意事项
* 如果要设置影院模式的背景图, 请在初始化时调用
* 在发生横竖屏切换时, 需要重新传入手机尺寸信息, 原因是原先的宽/高已互换
* 使用感应模式时, 不支持只旋转view/layout而不改变orientation的方式, 原因是会影响到陀螺仪的感应方向
* 反畸变系数需要根据眼镜参数进行调整适配, 使用统一值不能保证最佳效果
#### 5.常见问题
* 是否支持反畸变的参数调节?  
支持, 请参考`setVRDeviceParams`和`setScreenSize`, 以及`setDistortionCoefficients`
* 我想自己处理触屏手势
可以的. 通过继承VRVideoView, 并重载onTouchEvent方法来实现  
* 为什么双目模式下, 左右屏显示的内容不一样?  
这一点有两方面的主要原因
一是与VR眼镜以及手机屏幕的尺寸相关, 视野中心点不一定落在左半屏或右半屏的中心点, 
第二点原因是, 与人眼一样, 对于较近处的物体, 在左右眼的成像并不重合, 正是通过这一机制, 人类才有了立体丰富的视觉  
所以说, 这种情况下如果两半屏显示的图像是一模一样的, 那倒反而可能有问题了
* 用VR眼镜/头盔佩戴观看时, 画面边缘有变形的效果  
变形效果是由于凸透镜片对光线的折射造成的, 称为枕形畸变, 可以简单理解为离中心点越远, 变形就越厉害。本SDK提供了一个畸变校正的机制。
* 是否支持配合第三方播放器使用  
不支持
#### 6. 故障排查
* 感应模式下不起作用：  
首先请确认你手中的设备是带有陀螺仪和加速度计功能的, (也可以用第三方支持陀螺仪的App来进行测试)
其次请确认在AndroidManifest.xml中添加了以下权限
```
<uses-feature android:name="android.hardware.sensor.gyroscope" />
<uses-feature android:name="android.hardware.sensor.accelerometer" />
```
* 触屏不起作用：  
请检查在AndroidManifest.xml中是否添加了以下权限
```
<uses-feature android:name="android.hardware.touchscreen.multitouch" />
```
* 播放时始终显示黑屏：  
首先确认AndroidManifest.xml中是否添加了以下权限
```
<uses-feature android:glEsVersion="0x00020000" android:required="true" />
```
  其次确认是否所有显示模式下都为黑屏, 还是说只有特定模式下为黑屏，如果只在特定模式下或特定设备下会出现故障, 请联系我们的技术支持人员


