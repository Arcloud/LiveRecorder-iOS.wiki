#### 1. 推流失败是否会自动重连？
推流过程区分自动重连和强制重连1.在启动推流前，调用`MediaPublisher_OpenAutoConnect`，默认三次重试，每次间隔500ms，仍然失败会通过`PFNPUBLISHSTATECALLBACK`返回错误给调用者2.收到`PFNPUBLISHSTATECALLBACK`返回socket的错误后，可以调用`MediaPublisher_ForceReConnect`来尝试强制重连，其他错误建议直接停止录制。具体请参考testbed
#### 2. 是否支持更多自定义分辨率？
支持，通过`MediaPublisher_SetVideoInfo`和`MediaPublisher_SetClipInfo`设置结构体`CLIPINFO`的参数`lWidth `和`lHeight`，结构体`VIDEOINFO`的参数`lPicWidth`和`lPicHeight`为自定义的分辨率即可，为了保证观看端不变形，请保证`openPrew`传入的`view`宽高比和该自定义分辨率宽高比一致，为了保证成像质量，请保证`openCamera`传入`sessionPreset`比自定义分辨率更高的录制分辨率，例如：录制分辨率1280x720，`view`的宽高1920x1080，`VIDEOINFO`和`CLIPINFO`的宽高800x450，由于都是16：9的分辨率并且是720p预览分辨率，所以能保证成像质量和不变形，具体请参考`ArcVideo_LiveRecorder_SDK_v1.0_API_Reference_for_iOS_chs文档`的`MediaPublisher_SetVideoInfo`注释和`Appendix B:     推流编码分辨率码率对照表
#### 3. 是否支持软件编码？
目前不支持软件编码，后续会增加该功能。
#### 4. 录制时是否可以切换分辨率或者更改横竖屏？
录制过程中不允许切换分辨率或更改横竖屏，建议停止录制关闭摄像头后重新录制（预览时候根据app的导航栏旋转为准允许切换横竖屏分辨率）
#### 5. 推流如何支持秒开？
在播放器端调用`ARCPlayer.h`的函数`setInitBufferingTime: PlayingTime: MaxBufferingTime:`来设置相关的时间，`BufferingTime`表示启动时间（需要秒开建议填0），`PlayingTime`表示播放过程的缓冲时间（建议1500），`MaxBufferingTime`表示缓冲最大时间（超出将不再接收，建议5000），以上参数默认是5000（5秒）
#### 6. 是否支持ipv6和https？
支持https以及ipv6，满足苹果的审核要求
#### 7. App是否需要申请权限？
需要在App的工程文件info.plist添加麦克风权限：`Privacy - Microphone Usage Description`，摄像头权限：`Privacy - Camera Usage Description`
#### 8. 是否支持ARC工程调用？
ARC的iOS工程支持ARC或非ARC的库调用和释放，默认库支持的是非ARC，如果是ARC工程调用，请保证 1.调用的文件将.m改为.mm，2.将有关`self`传参修改`(__bridge void *)self`，3.将有关`callback`的`pObj`返回参数在使用时候修改`(__bridge void *)pObj`
#### 9. 是否支持帧率/码率自适应？
暂不支持，后续会增加，目前`mv3MediaPublisher_api.h`的函数`MediaPublisher_SetConfig`支持手动设置码率（类型`CFG_RECORDER_VIDEO_BITRATE`）
#### 10. 你们与第三方播放器的兼容性如何？
只要支持RTMP的播放器都兼容
#### 11. 是否支持后台推流？
技术上已经支持后台继续推流（由于系统限制，只有音频传输），由于流媒体服务器cdn存在音视频同步时间戳机制会导致音视频不同步问题，暂不包含，如有需要请联系我们（使用时请保证流媒体服务器支持长时间只推音频没有视频数据）
#### 12. 编译出错，提示无法找到libARCPlayerRecorderBeauty.a或libArcSoftSpotlight.a文件
请到SDK目录下找到对应的lib，并且拷贝到`\SampleCode\CameraRecoderOfBeauty\CameraRecoder`目录下。（如果仍然报错，请保证Build phases的`link Binary with Libraries`存在缺失的文件）
#### 13. 点击启动摄像头crash
请保证info.plist下面已经添加key-value（麦克风权限：`Privacy - Microphone Usage Description`，摄像头权限：`Privacy - Camera Usage Description`）
#### 14. 启动摄像头失败
请根据openCamera的返回值判断(-1：初始化失败，一般是申请系统的硬件资源失败，极小概率。-2：不支持的录制分辨率。-100：SDK过期)
#### 15. 点击录制失败
请检查当前网络是否正常或者该推流服务器是否正常
#### 16. 闪光灯打开失败
因为后置灯打开是对应后置的摄像头的，前置无法支持该设置
#### 17. 推流过程中弹出提示推流延迟超过5秒，请检查网络
当前设备与推流服务器之间的连接不稳定导致，请检查网络环境或推流服务器是否正常，建议不处理或降低码率（调用MediaPublisher_SetConfig，lCfgtype=CFG_RECORDER_VIDEO_BITRATE，pValue=对应码率）
#### 18. 推流过程中弹出提示connect failed，stop recorder
当前设备与推流服务器之间的连接不稳定导致，请检查网络环境或推流服务器是否正常，建议停止推流或重新启动推流
#### 19. 推流过程中弹出提示推流失败，重新推流 错误码=？
内部推流编解码出现了不能恢复的错误，建议停止推流或重新启动推流（可以将错误码给技术支持分析）
#### 20. 美颜版本启动摄像头crash 
* 保证库的完整性，添加`libstdc++,libresolv,videotoolbox,audiotoolbox,opengles,quartzcore,coregraphics`
* 保证美颜库`libArcSoftSpotlight.a`在Build phases的link binary with libraries里面位于`libARCPlayerRecoderBeauty.a`之前，达到预编译库目的
#### 21. 依赖了开源项目libevent 
请联系技术支持，我们会提供新的libevent替换解决库冲突问题
#### 22. 使用了AFNetwork开源项目 
请将工程用到的AFNetwork库或源码删除，只保留头文件引用即可（库已包含）
#### 23. 打开摄像头失败, 是什么原因?   
* 权限授权失败，app端检查申请系统麦克风或者摄像头权限方式是否正确（包括在弹出提示框后，是否点击允许打开权限）
* 前后置支持分辨率不同，选择不支持的分辨率导致失败（不同的设备对应不同的前置或后置方向，都有不同的录制分辨率选择，选择不支持的录制分辨率时候会初始化失败。如iphone6以上支持前后置720p，但是iphone4s后置支持，前置不支持）
#### 24. 麦克风初始化失败, 报音频不支持错误   
`MediaPublisher_SetAudioInfo`的`AUDIOINFO`传入参数设置不正确，`lAudioType`目前只支持`AUDIO_CODEC_TYPE_AAC`，`lSamplingRate`和`lBitrate`需要固定设置为`44100`和`64000`
#### 25. 预览的时候出现马赛克, 或者画面被拉伸   
* `setCameraDisplayModel`设置预览显示模式为拉伸充满区域`CameraDisplay_stretch`
* `openPreview`传入的preview区域宽高比与`openCamera`传入`sessionPreset`的录制分辨率宽高比不一致
#### 26. 推流失败   
* 参数设置不准确，具体参考testbed
* 初始化资源失败，可以取出返回值让技术支持分析
3.网络环境或推流服务器是否正常
#### 27. 启动推流时报connect failed错误
* 域名不对引起，即地址不正确
* 当前网络环境存在问题，无法链接到服务器
* 服务器没有启动，无法接收客户端的响应
* 依赖了开源的libevent.a与当前sdk的库产生冲突，请直接联系技术支持来处理
#### 28. 开启了美颜后，为什么我的画面里左/右下角有个“spotlight”水印？   
试用的美颜版本，默认会添加“spotlight”水印，不会影响正常使用，正式版本后，会去掉该水印

