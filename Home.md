# 当虹云iOS推流SDK主页  
### 1.SDK特性  
- 支持RTMP协议  
- 支持H.264和AAC编码  
- 支持自适应网络质量动态切换码率推流
- 支持美颜、滤镜、动态贴纸、互动道具
- 支持前置摄像头镜像
- 支持低延时直播
- 支持弱网优化
- 支持卡顿优化
- 支持多分辨率编码
- 支持纯音频推流
- 支持前后置摄像头，以及动态切换
- 支持自动/手动对焦
- 支持Mute/Unmute
- 支持闪光灯操作
- 支持数据源回调接口，外部可自定义滤镜特效。
### 2.快速集成
#### 2.1 首先需要开发者或公司在当虹云后台进行注册账号，然后按照指定的方式获取AccessKey/Secret；

#### 2.2 lib库

- 注意库的编译顺序：请保证调用的工程里面，`Build Phases -> link binarywith libraries`下面，`libArcSoftSpotlight.a`在`libARCPlayerRecoderBeauty.a`上面。
- 集成的工程需要添加库：`libstdc++,libresolv,videotoolbox,audiotoolbox,opengles,quartzcore,coregraphics`

#### 2.3 主要代码集成方法

2.3.1初始化摄像头

推流初始化主要包括摄像头初始化、录制参数的设置、预览的初始化、推流监听回调，启动推流等方面，具体集成步骤如下： 

- 启动摄像头和麦克风并且获取相关权限，这个过程中可以使用getSupportPresetsWithPosition获取前后置支持的分辨率（从数组选择一个传递进去），如下代码：
```
      int res = [CameraManage openCamera:@{@"FrameRate": @"30", @"sessionPreset":m_preset} callbackBlock:^(bool authorize) {
      	m_videoPermissionsState = authorize;
      	
      	// 授权摄像头
      	if (!authorize) {
      		dispatch_async(dispatch_get_main_queue(), ^{
      			[self showHudWithLabel:@"需要先授权!"];
      			[self updateBtnStateWithClick:kCameraType_startCameraFailed];
      		});
      	}
      }];
      
      if (res != 0) {
      	NSLog(@"初始化摄像头失败");
      }else{
      	[self updateBtnStateWithClick:kCameraType_startCamera];
      }
      
      [CameraManage getRecordPermissionForAudio:^(bool authorize) {
      	m_audioPermissionsState = authorize;
      	
      	// 授权麦克风
      	if (!authorize) {
      		dispatch_async(dispatch_get_main_queue(), ^{
      			[self showHudWithLabel:@"Need user to authorized audio"];
      			[self updateBtnStateWithClick:kCameraType_startCameraFailed];
      		});
      	}
      }];
```    
  
- 打开或关闭预览，传递一个uiview进去给camera显示。如下代码：
```
      [CameraManage openPreview:tempView];
      Or
      [CameraManage closePreview];
```
- 设置录制参数，如前置后置，显示模式，自动对焦（默认启动），缩放，水印等，如下代码:
```
    [CameraManagesetCameraState:CameraPosition_back];// CameraPosition_front
    [CameraManage setCameraDisplayMode:CameraDisplayModel];
    [CameraManage pichZoomWithScale:frameScale];
    [CameraManageaddWatermarkWithImageName:@"logo.png" info:CGRectMake(150, 100, 120,120)];
```
2.3.2 预览效果

预览主要包括开启摄像头、设置美颜模式等，这些步骤，需要在初始化成功后执行，如果初始化出现异常则会导致预览失败。

- 打开预览，如下代码：
```
      [CameraManage openPreview:tempView];
```
- 设置美颜，设置美颜模式需要在预览成功之后，如下代码：
```
      [CameraManage setBeautyState:true];
```
2.3.3 推流录制（多分辨率输出）

录制主要包括初始化推流资源、设置编码参数、设置录制地址、开始/停止录制等步骤，这些步骤需要在预览成功后才能执行，如果预览尚未成功就开始录制，则会出现录制失败的问题，具体集成步骤如下。 

- 初始化推流资源，如下代码：
```
      MediaPublisher_CreateInstance(&m_pMediaPublisher,cfgFilePath);
```
- 设置编码参数，主要包括对推送、音频、视频这三个方面的编码设置，注意：编码参数请参照我们samplecode中的参数，如下代码：如果考虑多分辨率的输出，请将以下的height和width改为自己想要的宽高，建议该height，width和录制分辨率的宽高比类似，不然会出现拉伸现象
```
      CLIPINFO info = {0};
      info.bHasAudio = true;
      info.bHasVideo = true;
      info.lBitrate = 0;
      info.lFileType = 0;
      info.lHeight = height;
      info.lWidth = width;
      
      AUDIOINFO m_audioInfo = {0};
      m_audioInfo.lAudioType = AUDIO_CODEC_TYPE_AAC;//MV2_CODEC_TYPE_G711A;
      m_audioInfo.lChannel = 1;
      m_audioInfo.lBitsPerSample = 16;
      m_audioInfo.lSamplingRate = 44100;
      m_audioInfo.lBitrate = 64000;
      m_audioInfo.lBlockAlign = m_audioInfo.lChannel * (m_audioInfo.lBitsPerSample/8);
      
      VIDEOINFO videoInfo = {0};
      videoInfo.lVideoType = VIDEO_CODEC_TYPE_H264;
      videoInfo.lPicWidth = width;
      videoInfo.lPicHeight = height;
      videoInfo.fFPS = 30;
      videoInfo.lBitrate = width*height*2; // width*height = 流畅  width*height*2 = 标清 width*height*3 or width*height*4 = 高清
      videoInfo.lRotationDegree = 0;
      
      // 设置rtmp参数
      res = MediaPublisher_SetClipInfo(m_pMediaPublisher,&info);
      
      // 设置音频参数
      res = MediaPublisher_SetAudioInfo(m_pMediaPublisher,&m_audioInfo);
      
      if (MEDIA_ERR_INVALID_PARAM == res)
      	// 不支持音频采样率或者比特率，建议参考testbed的输入就好
      	return false;
      
      int recodTimeSpan = 100;
      res = MediaPublisher_SetConfig(m_pMediaPublisher,CFG_RECORDER_AUDIO_FRAME_TIMESPAN,&recodTimeSpan);
      
      // 设置视频参数
      res = MediaPublisher_SetVideoInfo(m_pMediaPublisher,&videoInfo);
```
- 设置监听函数，方便获取状态，如下代码：
      //接收录制返回的状态值（很关键）有些需要反馈给app处理ui和适当重录制
```
      MediaPublisher_RegisterPublishStateCallback(m_pMediaPublisher,receivePublishStateCallBack, self);
```
- 开始录制，如下代码：
```
      res = MediaPublisher_Start(m_pMediaPublisher, buf);
```
- 停止录制：如下代码：
```
      MediaPublisher_Stop(m_pMediaPublisher);
      MediaPublisher_ReleaseInstance(m_pMediaPublisher);
      m_pMediaPublisher = NULL;
```

### 推流编码分辨率码率对照表
#### 16:9推流分辨率及建议码率对照
|分辨率|建议码率(bps)|
|---|---|
|1280x720|>= 1800000|
|960x540|>=1200000|
|854x480|>=900000|
|800x450|>=800000|
|640x360|>=560000|
#### 4:3推流分辨率及建议码率对照
|分辨率|建议码率(bps)|
|---|---|
|640x480|>=700000|
|960x540|>=500000|
#### 3:2推流分辨率及建议码率对照
|分辨率|建议码率(bps)|
|---|---|
|720x480|>=800000|

