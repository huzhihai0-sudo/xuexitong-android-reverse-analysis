# 学习通 Android App 深度逆向分析报告

> **分析工具**: REA 6.10.1 + JADX 0.7.1 + Ghidra 12.2  
> **分析时间**: 2026-12-09  
> **证据链**: 基于 REA 静态分析证据生成，未执行任何目标代码  

---

## 1. 基础标识信息

| 属性 | 值 | 证据来源 |
|------|-----|----------|
| **包名** | `com.chaoxing.mobile` | `inspect_android_package` |
| **版本名** | 7.0.6 | `AndroidManifest.xml` |
| **版本号** | 10997 | `AndroidManifest.xml` |
| **最小 SDK** | 23 (Android 6.0) | `uses-sdk` |
| **目标 SDK** | 31 (Android 12) | `uses-sdk` |
| **编译 SDK** | 36 (Android 14) | `compileSdkVersion` |
| **APK SHA-256** | `b1d19bd79d1a98c0e68da9672ec9377409ae3b4f74878f2b033d0cde04dba8d9` | 文件哈希 |
| **APK 大小** | 270.7 MB (270,724,998 bytes) | 文件系统 |
| **DEX 类数** | 336 个顶层类 | JADX 加载报告 |
| **资源总数** | 19,337 个 | JADX 加载报告 |
| **Manifest 文本** | 284,466 UTF-16 代码单元 | `inspect_analysis_view` |

---

## 2. 应用程序入口与加固特征

### 2.1 Application 类
```xml
<application
    android:name="com.secneo.apkwrapper.AW"
    android:appComponentFactory="com.secneo.apkwrapper.AP"
    android:allowBackup="false"
    android:extractNativeLibs="true"
    android:usesCleartextTraffic="true"
    android:largeHeap="true"
    android:requestLegacyExternalStorage="true"
    android:preserveLegacyExternalStorage="true"
    ...>
```

**关键发现**: 
- **加固厂商**: `com.secneo.apkwrapper` → **梆梆安全** 加固
- `allowBackup="false"` 禁止备份
- `usesCleartextTraffic="true"` 允许明文 HTTP 流量
- `largeHeap="true"` 请求大内存堆

### 2.2 入口 Activity (4 个导出入口)

| 组件名 | 类型 | 导出 | 启动模式 | Intent Filter | 备注 |
|--------|------|------|----------|---------------|------|
| `com.chaoxing.mobile.activity.SplashActivity` | Activity | ✅ | singleTop | 无 | 主启动页 |
| `SplashActivityAlias4` | Activity-Alias | ✅ | - | MAIN/LAUNCHER + `tingyun.100883` Scheme | 听云监控别名 |
| `SplashActivityAlias3` | Activity-Alias | ✅ | - | MAIN/LAUNCHER + `tingyun.100883` Scheme | 听云监控别名 |
| `SplashActivityAlias2` | Activity-Alias | ✅ | - | MAIN/LAUNCHER + `tingyun.100883` Scheme | 听云监控别名 |

> **注**: 4 个入口均指向同一 `SplashActivity`，通过 `activity-alias` 实现多图标/多渠道启动，并内置 **听云 APM** 深链 `tingyun.100883://`。

---

## 3. 权限全景 (127 个权限)

### 3.1 核心危险权限 (23 个)
| 权限 | 用途描述 | 风险等级 |
|------|----------|----------|
| `CAMERA` | 拍照/录像 | 🔴 高 |
| `RECORD_AUDIO` | 录音 | 🔴 高 |
| `ACCESS_FINE_LOCATION` | 精确定位 (GPS) | 🔴 高 |
| `ACCESS_COARSE_LOCATION` | 粗略定位 (基站/WiFi) | 🟠 中 |
| `READ_PHONE_STATE` | 读取设备 ID/通话状态 | 🔴 高 |
| `READ_EXTERNAL_STORAGE` | 读取共享存储 | 🟠 中 |
| `WRITE_EXTERNAL_STORAGE` | 写入共享存储 | 🟠 中 |
| `REQUEST_INSTALL_PACKAGES` | 请求安装 APK | 🔴 高 |
| `SYSTEM_ALERT_WINDOW` | 悬浮窗覆盖 | 🟠 中 |
| `SYSTEM_OVERLAY_WINDOW` | 系统覆盖窗口 | 🟠 中 |
| `READ_LOGS` | 读取系统日志 | 🔴 高 |
| `KILL_BACKGROUND_PROCESSES` | 杀后台进程 | 🟠 中 |
| `CHANGE_CONFIGURATION` | 修改系统配置 | 🔴 高 |
| `POST_NOTIFICATIONS` | 发送通知 (Android 13+) | 🟢 低 |
| `SCHEDULE_EXACT_ALARM` | 精确闹钟 | 🟠 中 |
| `RECEIVE_BOOT_COMPLETED` | 开机自启 | 🟠 中 |
| `FOREGROUND_SERVICE` (×2) | 前台服务基础 | 🟢 低 |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | 屏幕投影前台服务 | 🔴 高 |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | 媒体播放前台服务 | 🟢 低 |
| `FOREGROUND_SERVICE_MICROPHONE` | 麦克风前台服务 | 🔴 高 |
| `FOREGROUND_SERVICE_SPECIAL_USE` | 特殊用途前台服务 | 🟠 中 |
| `FOREGROUND_SERVICE_CONNECTED_DEVICE` | 连接设备前台服务 | 🟢 低 |

### 3.2 厂商推送权限 (28 个)
| 厂商 | 权限示例 |
|------|----------|
| **小米** | `com.xiaomi.xmsf.permission.MIPUSH_RECEIVE` |
| **华为** | `com.huawei.android.pushagent` 相关 |
| **OPPO** | `com.heytap.mcs.permission.RECIEVE_MCS_MESSAGE` |
| **vivo** | `com.vivo.identifier.permission.OAID_STATE_DIALOG` |
| **魅族** | `com.meizu.flyme.push.permission.RECEIVE` |
| **荣耀** | `com.hihonor.push.permission.READ_PUSH_NOTIFICATION_INFO` |
| **三星** | `com.sec.android.provider.badge.permission.READ/WRITE` |
| **通用** | `com.google.android.c2dm.permission.RECEIVE` (FCM) |

### 3.3 自定义 Signature 级权限 (8 个)
```xml
<permission android:name="com.chaoxing.mobile.permission.MIPUSH_RECEIVE" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.permission.BROADCAST" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.permission.PROCESS_PUSH_MSG" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.permission.PUSH_PROVIDER" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.permission.PUSH_WRITE_PROVIDER" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.push.permission.MESSAGE" android:protectionLevel="signature"/>
<permission android:name="com.chaoxing.mobile.permission.C2D_MESSAGE" android:protectionLevel="signature"/>
```

> **意义**: 仅同签名应用可调用的内部 IPC 通道，防止恶意应用伪造推送/广播。

---

## 4. 组件架构全貌 (538 个声明)

### 4.1 组件类型统计
| 类型 | 数量 | 导出数 | 备注 |
|------|------|--------|------|
| **Activity** | 512 | 14 | 达容量上限 |
| **Service** | 20 | 2 | 含百度定位远程服务 |
| **Receiver** | 2 | 0 | 视频播放/闹钟广播 |
| **Provider** | 1 | 0 | 书架数据库 `com.chaoxing.mobile.dao` |
| **自定义 Permission** | 8 | - | 均为 signature 级 |

### 4.2 关键导出 Activity (攻击面)

| 组件 | 启动模式 | Intent Filter | Scheme/Action | 攻击面分析 |
|------|----------|---------------|---------------|------------|
| `JumpActivity` | singleTask | VIEW + NDEF_DISCOVERED | `goethe://`, `cxstudy://`, `opencourse://`, `chaoxingshareback://`, NFC | 🔴 **最高** - 深链/NFC 任意跳转 |
| `AuthUriActivity` | standard | VIEW + BROWSABLE | `cxauthz://`, `xuexitong.com/authz` | 🔴 **高** - OAuth 回调，可能 Token 泄露 |
| `AuthActivity` | standard | `com.chaoxing.mobile.action.AUTH` | 自定义 Action | 🟠 中 - 内部认证调用 |
| `MessageNotifierActivity` | standard | `com.chaoxing.chat.message` | IM 消息通知 | 🟠 中 - 聊天消息入口 |
| `WXEntryActivity` / `WXPayEntryActivity` | standard | 微信回调 | 微信登录/支付 | 🟢 低 - 标准微信 SDK |
| `PromotionActivity` | singleTop | 无 | - | 🟢 低 - 仅内部启动 |

### 4.3 关键 Service

| 服务名 | 导出 | 前台类型 | 进程 | 备注 |
|--------|------|----------|------|------|
| `com.baidu.location.f` | ✅ | location | `:remote` | **百度定位 SDK 远程服务** |
| `com.xiaomi.mipush.sdk.PushMessageHandler` | ✅ | - | - | 小米推送处理器 |
| `CommonNotificationService` | ❌ | microphone/camera/mediaProjection | - | 通用通知服务 |
| `RecordNotificationService` | ❌ | microphone | - | 录音通知服务 |
| `CapScreenService` (EasyDarwin) | ❌ | mediaProjection | - | **屏幕录制/投屏服务** |
| `LiveService` / `LiveDanmakuService` | ❌ | - | - | 直播核心服务 |
| `DownloadService` / `UploadService` | ❌ | - | - | 文件下载/上传 |

### 4.4 Provider
```xml
<provider
    android:name="com.chaoxing.bookshelf.dao.BooksProviderMgr"
    android:authorities="com.chaoxing.mobile.dao"
    android:exported="false" />
```
- 仅内部访问，存储书架/阅读进度数据

---

## 5. 深链与 Scheme 攻击面

### 5.1 完整 Scheme 列表
| Scheme | 处理 Activity | 用途 | 风险 |
|--------|--------------|------|------|
| `goethe://` | JumpActivity | 未知业务跳转 | 🔴 |
| `cxstudy://` | JumpActivity | 学习跳转 | 🔴 |
| `opencourse://` | JumpActivity | 打开课程 | 🔴 |
| `chaoxingshareback://` | JumpActivity | 分享回调 | 🔴 |
| `tingyun.100883://` | SplashActivity (alias) | 听云 APM 监控 | 🟢 |
| `cxauthz://` | AuthUriActivity | OAuth 授权 | 🔴 |
| `xuexitong.com/authz` (HTTPS) | AuthUriActivity | Web 端授权回调 | 🔴 |

### 5.2 NFC 攻击面
```xml
<intent-filter>
    <action android:name="android.nfc.action.NDEF_DISCOVERED"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="chaoxingshareback" android:host="xuexitong.com"/>
</intent-filter>
```
- `JumpActivity` 可通过 NFC 标签触发，携带 `chaoxingshareback://xuexitong.com/...` 数据

### 5.3 Package Visibility (queries)
清单声明查询 **42 个包名**，含：
- 微信/QQ/支付宝/钉钉/百度地图/高德地图/腾讯会议/企业微信
- 厂商推送/设备 ID 服务 (华为 HMS、小米 MSA、OPPO、vivo、荣耀、三星、酷派、freeme、qiku)
- 友盟/华为/荣耀推送服务

---

## 6. JNI 原生库深度分析 (138 个 SO)

### 6.1 架构分布
| ABI | 数量 | 总大小 |
|-----|------|--------|
| **arm64-v8a** | 138 | ~150 MB |
| 其他 (armeabi-v7a/x86/x86_64) | 0 | 仅 arm64 |

### 6.2 解析状态统计
| 状态 | 数量 | 占比 |
|------|------|------|
| **解析失败** (ELF section name table 非字符串表) | **97** | **70.3%** |
| 成功解析导出符号/重定向表 | 41 | 29.7% |

> **结论**: **70%+ SO 疑似被加壳/混淆** (梆梆/百度/云从/自研多层加固)

### 6.3 关键库分类清单 (按功能模块)

#### A. 音视频/RTC 引擎 (声网 Agora)
| 库文件 | 大小 | 导出符号 | JNI_OnLoad | 状态 |
|--------|------|----------|------------|------|
| `libagora-rtc-sdk.so` | 24.8 MB | 0 | 否 | 解析失败 |
| `libagora-ffmpeg.so` | 6.2 MB | 0 | 否 | 解析失败 |
| `libagora-crypto.so` | 1.6 MB | 0 | 否 | 解析失败 |
| `libagora-fdkaac.so` | 694 KB | 0 | 否 | 部分解析 |
| `libswresample.so` | 195 KB | 0 | 否 | 部分解析 |
| `libswscale.so` | 278 KB | 0 | 否 | 部分解析 |
| `libvideo_dec.so` | 1.2 MB | 0 | 否 | 部分解析 |
| `libvideo_enc.so` | 1.4 MB | 0 | 否 | 部分解析 |

#### B. 百度 SDK 体系
| 库文件 | 大小 | 导出符号 | JNI_OnLoad | 状态 |
|--------|------|----------|------------|------|
| `libBaiduMapSDK_base_v7_6_1.so` | 506 KB | **25** | 否 | ✅ 完整解析 |
| `libBaiduMapSDK_map_v7_6_1.so` | **9.6 MB** | **12** | **是** | ✅ 完整 (2 表, 616 项) |
| `libBaiduSpeechSDK.so` | 1.1 MB | - | - | 解析失败 |

#### C. 人脸/活体检测 (云从科技/超算)
| 库文件 | 大小 | 状态 |
|--------|------|------|
| `libCrwDLiveDetect.so` | 1.8 MB | 解析失败 |
| `libCrwFastFaceDetect.so` | 1.7 MB | 解析失败 |
| `libCrwLiveDetect.so` | 1.7 MB | 解析失败 |
| `libCrwSpoof_dazzl.so` | 2.0 MB | 解析失败 |
| `libFaceDetectJni.so` | 69 KB | 解析失败 |
| `libLiveDazzleJni.so` | 41 KB | 解析失败 |
| `libLiveRgbMsJni.so` | 41 KB | 解析失败 |

#### D. 安全/加固/反调试/崩溃采集
| 库文件 | 大小 | 导出符号 | JNI_OnLoad | 厂商/用途 |
|--------|------|----------|------------|-----------|
| `libsecurity8.so` | 1.6 MB | - | - | 安全加固核心 |
| `libsecuritylib.so` | 1.1 MB | **5** | 否 | 核心安全逻辑 |
| `libxhook.so` | 28 KB | - | - | **Inline Hook 框架** |
| `libdexjni.so` | 3.9 MB | - | - | DEX 操作/解密加载 |
| `libDexHelper.so` | ~1 MB | - | - | DEX 助手 |
| `libDexHelper-x86.so` | ~1 MB | - | - | x86 兼容 |
| `libxcrash.so` | ~200 KB | - | - | 崩溃采集 (主) |
| `libxcrash_dumper.so` | ~200 KB | - | - | 崩溃转储 |
| `libtingyun-android-base.so` | 971 KB | - | - | 听云 APM 基础 |
| `libtingyun-fast-dump.so` | 12 KB | - | - | 听云快速转储 |
| `libtingyun-strip-dump.so` | 8 KB | - | - | 听云裁剪转储 |
| `libucrash-core.so` | 102 KB | - | - | UCrash 核心 |
| `libucrash.so` | 57 KB | - | - | UCrash 采集 |
| `libumeng-spy.so` | 401 KB | - | - | 友盟统计/监控 |
| `libumonitor.so` | 247 KB | 1 | **是** | 监控组件 |

#### E. AR/Unity/图形
| 库文件 | 大小 | 导出符号 | 表数量 | 状态 |
|--------|------|----------|--------|------|
| `libVuforiaEngine.so` | **34.5 MB** | 0 | **64** (129 项) | 部分解析 |
| `libVuforiaUnityPlayer.so` | 12 KB | - | - | 解析失败 |
| `libUnityDriver.so` | 219 KB | 0 | - | 部分解析 |

#### F. 通用工具库
| 库文件 | 大小 | 用途 |
|--------|------|------|
| `libyuv.so` / `libyuv_android.so` / `libyuv_shared.so` | ~900 KB | YUV 色彩空间转换 |
| `libssl.so` | 393 KB | OpenSSL (推测) |
| `libspeex.so` | 176 KB | Speex 音频压缩 |
| `libzbar.so` | 160 KB | 条码/二维码识别 |
| `libtnet-3.1.14.so` | 364 KB | 腾讯网络库 |
| `libCoordination.so` | 376 KB | 协调/同步 |
| `libCameraYuvUtil.so` | 255 KB | 相机 YUV 工具 |
| `libAudioCodecer.so` / `libVideoCodecer.so` | 20/45 KB | 音视频编解码器 |
| `libEasyRTSPClient.so` | 1.0 MB | RTSP 客户端 |
| `libEpubReader9.so` | 3.3 MB | EPUB 阅读器 |
| `libscannative.so` | 2.6 MB | 扫码/识别原生 |

---

## 7. 清单文件关键片段完整版

### 7.1 Application 完整属性
```xml
<application
    android:theme="@style/StudyTheme"
    android:label="@string/app_name_study"
    android:icon="@drawable/ic_launcher_study"
    android:name="com.secneo.apkwrapper.AW"
    android:screenOrientation="portrait"
    android:allowTaskReparenting="true"
    android:testOnly="false"
    android:allowBackup="false"
    android:hardwareAccelerated="true"
    android:largeHeap="true"
    android:supportsRtl="false"
    android:extractNativeLibs="true"
    android:usesCleartextTraffic="true"
    android:resizeableActivity="true"
    android:appComponentFactory="com.secneo.apkwrapper.AP"
    android:allowAudioPlaybackCapture="true"
    android:requestLegacyExternalStorage="true"
    android:preserveLegacyExternalStorage="true">
```

### 7.2 关键 Meta-Data
```xml
<meta-data android:name="com.samsung.android.multiuser.install_only_owner" android:value="true"/>
<meta-data android:name="force_dark_google" android:value="true"/>
<meta-data android:name="com.baidu.speech.APP_ID" android:value="@string/baidu_speech_app_id"/>
<meta-data android:name="com.baidu.speech.API_KEY" android:value="@string/baidu_speech_api_key"/>
<meta-data android:name="com.baidu.speech.SECRET_KEY" android:value="@string/baidu_speech_secret_key"/>
<meta-data android:name="custom-AppKey" android:value="@string/mob_key"/>           <!-- MobShare -->
<meta-data android:name="custom-AppSecret" android:value="@string/mob_secret"/>
<meta-data android:name="EasyGoClient" android:value="true"/>
<meta-data android:name="android.max_aspect" android:value="2.4"/>
<uses-library android:name="org.apache.http.legacy" android:required="false"/>
```

### 7.3 硬件特性要求
```xml
<uses-feature android:name="android.hardware.camera" android:required="true"/>
<uses-feature android:name="android.hardware.camera.autofocus" android:required="true"/>
<uses-feature android:name="android.hardware.camera2.full" android:required="true"/>
<uses-feature android:name="android.hardware.bluetooth_le" android:required="true"/>
<uses-feature android:glEsVersion="0x20000" android:required="true"/>  <!-- OpenGL ES 2.0 -->
```

---

## 8. 代码结构与包命名空间 (336 类)

### 8.1 顶层包分布
```
com.chaoxing.mobile (主包)
├── activity/                    # 512 Activity (主入口)
├── auth/page/                   # OAuth 认证页
├── live/                        # 直播模块
├── group/                       # 群组/圈子
├── forward/                     # 转发分享
├── fanya/                       # 番茄钟/任务管理
├── chat/                        # 聊天/IM
├── settings/                    # 设置中心
├── account/                     # 账号体系
├── downloadspecial/             # 专题下载
├── resource/                    # 资源管理
├── main/                        # 主界面
├── notify/                      # 通知系统
├── sign/                        # 签到
├── bookmark/                    # 书签
├── push/                        # 推送处理
├── upload/                      # 上传
├── webapp/                      # WebView 容器
├── intelligentclassroom/        # 智慧教室
├── rklive/                      # RK 直播
├── clouddisk/                   # 网盘
├── note/                        # 笔记
├── graphicwork/                 # 图形工作
├── rss/                         # RSS 订阅
├── contentcenter/               # 内容中心
├── opencourse/                  # 公开课
├── microvideo/                  # 微视频
├── bookstore/ (com.fanzhou)     # 书店/学术
├── scholarship/ (com.fanzhou)   # 奖学金/文献
├── bookshelf/                   # 书架
├── video/                       # 视频播放/下载
├── http/                        # 网络层
├── wxapi/                       # 微信回调
└── r/                           # R 资源类
```

### 8.2 第三方 SDK 包
- `com.baidu.*` - 百度地图/语音/定位
- `com.agora.*` - 声网 RTC
- `com.xiaomi.mipush.*` - 小米推送
- `com.huawei.hms.*` - 华为 HMS
- `com.umeng.*` - 友盟统计
- `org.easydarwin.*` - EasyDarwin 推流
- `com.secneo.apkwrapper.*` - 梆梆加固

---

## 9. 网络通信特征

### 9.1 明文流量许可
```xml
android:usesCleartextTraffic="true"  <!-- 允许 HTTP 明文传输 -->
```

### 9.2 已知 Host 白名单
- `xuexitong.com` (主域名)
- `chaoxing.com` (超星主域)
- 子域名: `*.xuexitong.com`, `*.chaoxing.com`

### 9.3 推送通道
1. **厂商通道**: 小米/华为/OPPO/vivo/魅族/荣耀/三星/FCM
2. **自建长连接**: `CloudService` + `RssCloudService` + `ResourceCloudService`
3. **百度定位**: `com.baidu.location.f` 远程服务

---

## 10. 资源文件资产 (19,337 个)

### 10.1 资源类型分布
| 目录 | 说明 | 估算数量 |
|------|------|----------|
| `drawable-*dpi/` | 图标/图片/表情包 | ~8,000 |
| `layout/` | XML 布局 | ~2,000 |
| `values/` | 字符串/颜色/尺寸/主题 | ~3,000 |
| `anim/` / `animator/` | 动画 | ~500 |
| `raw/` | 原始文件 (证书/配置) | ~100 |
| `assets/` | 资产目录 | ~50 |
| `xml/` | XML 配置 (网络安全/备份规则) | ~20 |

### 10.2 关键 Assets
```
assets/
├── oaid_cert/
│   ├── com.chaoxing.mobile.cert.pem           # OAID 证书 (标准版)
│   └── com.chaoxing.mobileinhouse.cert.pem    # OAID 证书 (企业版)
└── ... (其他配置/证书/模型文件)
```

---

## 11. 加固/保护综合评估

### 11.1 多层加固体系
| 层级 | 厂商/技术 | 证据 |
|------|-----------|------|
| **DEX 加固** | **梆梆安全** (secneo) | `Application` 类为 `com.secneo.apkwrapper.AW` |
| **SO 加密** | 梆梆 + 百度 + 云从 + 自研 | 97/138 SO 解析失败 |
| **DEX 运行时解密** | 自研 | `libdexjni.so` + `libDexHelper.so` |
| **反调试/反注入** | 听云 + xhook + 自研 | `libtingyun-*.so` + `libxhook.so` + `libsecurity*.so` |
| **完整性校验** | 百度/自研 | `libBaiduMapSDK_map_v7_6_1.so` 有 JNI_OnLoad |
| **崩溃上报/行为上报** | 双套 | `libxcrash*.so` + `libucrash*.so` + `libumeng-spy.so` |

### 11.2 关键 Hook/监控点
| 库 | 机制 | 目的 |
|----|------|------|
| `libxhook.so` | Inline Hook (PLT/GOT/内联) | API 监控/防注入/行为采集 |
| `libtingyun-android-base.so` | APM 插桩 | 性能监控/崩溃/网络质量 |
| `libsecuritylib.so` (5 导出) | 自研安全逻辑 | 签名校验/环境检测/反调试 |
| `libdexjni.so` | JNI 桥接 | DEX 解密/动态加载/类替换 |

---

## 12. 动态分析环境建议

### 12.1 设备环境
```bash
# 推荐配置
Android 版本: 12-14 (targetSdk=31, compileSdk=36)
Root 方案: Magisk 26+ + Zygisk + Shamiko (隐藏 Root)
虚拟框架: 无需 Xposed (APP 自带加固检测)
```

### 12.2 绕过检测工具链
| 工具 | 用途 | 配置建议 |
|------|------|----------|
| **Frida 16.x** | 动态插桩 | `frida -U -f com.chaoxing.mobile --no-pause` |
| **objection** | 运行时探索 | `objection -g com.chaoxing.mobile explore` |
| **SSLUnpinning / JustTrustMe** | 绕过证书绑定 | Frida 模块注入 |
| **libxhook 监控** | 观察 Hook 行为 | Frida Hook `xhook_register` |
| **听云 SDK 监控** | 观察 APM 上报 | Frida Hook `com.tingyun.*` |

### 12.3 关键 Hook 点 (优先级排序)

| 优先级 | 目标 | 方法/函数 | 目的 |
|--------|------|-----------|------|
| **P0** | `JumpActivity.onCreate` | `getIntent().getData()` | 捕获深链参数 |
| **P0** | `AuthUriActivity.onNewIntent` | `getIntent().getData()` | 捕获 OAuth 回调 Token |
| **P0** | `libsecuritylib.so` | 5 个导出函数 | 逆向核心安全逻辑 |
| **P1** | `libBaiduMapSDK_map_v7_6_1.so` | `JNI_OnLoad` + 12 导出 | 百度地图 SDK 初始化 |
| **P1** | `libxhook.so` | `xhook_register` / `xhook_refresh` | 监控所有 Inline Hook |
| **P1** | `libdexjni.so` | JNI 函数入口 | 观察 DEX 解密/加载流程 |
| **P2** | `libxcrash.so` / `libucrash.so` | 崩溃上报接口 | 绕过崩溃上报/注入日志 |
| **P2** | `libtingyun-android-base.so` | APM 上报接口 | 观察性能/行为上报 |
| **P3** | `CommonNotificationService` | `onStartCommand` | 监控麦克风/摄像头/投屏权限使用 |

---

## 13. 证据链与可复现性

### 13.1 核心 Evidence ID
| Evidence ID | 操作 | 说明 |
|-------------|------|------|
| `ev_e1ef8c7b1dfab7d2168baf4bb1766ffabc910ae6ad31ab31b26a630a81c3805e` | `inspect_android_package` (complete) | 完整 APK 清单、权限、组件、Manifest 文本 |
| `ev_1db362ca89bb9f8e2d45bfe5f355bb18cc0dd5b304a782b286d38d17700a778a` | `inspect_android_jni_bindings` | 138 个 JNI 库完整元数据 |

### 13.2 导出完整证据包
```bash
# REA CLI
rea export-evidence-bundle --output /path/to/xuexitong_evidence.json
```

### 13.3 可复现命令
```bash
# 1. 打开 APK
rea inspect-android-package --path /root/测试/xuexitong.apk --detail complete

# 2. 查看组件分页
rea inspect-analysis-view --source-evidence ev_XXX --view '{"kind":"android","facet":"components","offset":0,"limit":100}'

# 3. 查看 Manifest 全文
rea inspect-analysis-view --source-evidence ev_XXX --view '{"kind":"android","facet":"manifest","limit":50000}'

# 4. JNI 库分析
rea inspect-android-jni-bindings --path /root/测试/xuexitong.apk --detail summary
```

---

## 14. 风险评估矩阵

| 攻击向量 | 可行性 | 影响 | 缓解建议 |
|----------|--------|------|----------|
| **深链劫持** (`JumpActivity`) | 🔴 高 | 账号接管/钓鱼 | 验证 Scheme 来源/签名校验 |
| **OAuth 回调泄露** (`AuthUriActivity`) | 🔴 高 | Token 窃取 | PKCE / State 参数 / 回调域名严格校验 |
| **NFC 标签攻击** | 🟠 中 | 近场钓鱼 | 禁用 NFC / 验证 NDEF 内容 |
| **SO 层漏洞** (97 个加密 SO) | 🟠 中 | RCE/绕过检测 | 静态解壳 / 动态调试 / Fuzzing |
| **证书绑定绕过** (`usesCleartextTraffic=true`) | 🟢 低 | MITM | 强制 HTTPS / 证书透明度 |
| **推送消息伪造** | 🟢 低 | 刷量/骚扰 | Signature 级权限已防护 |
| **Provider 数据泄露** | 🟢 低 | 隐私泄露 | `exported=false` 已防护 |

---

## 15. 免责声明

⚠️ **仅供授权安全研究、教学、兼容性测试使用**

- 本报告基于 **纯静态逆向工程** (REA + JADX)，**未执行任何目标代码**
- 所有发现均为公开 APK 文件的静态观测结果，不包含运行时行为
- 请严格遵守《网络安全法》《数据安全法》《个人信息保护法》及当地法规
- **严禁**用于未授权访问、数据窃取、服务破坏、作弊工具开发等违法行为
- 如涉及版权/商业秘密/用户隐私，请联系权利人 (超星/学习通) 处理
- 分析环境: REA 6.10.1, JADX 0.7.1, Ghidra 12.2, Linux x86_64

---

## 16. 附件清单 (GitHub 仓库)

| 文件 | 大小 | 说明 |
|------|------|------|
| `README.md` | 3.8 KB | 概览版报告 |
| `xuexitong_detailed_analysis.md` | ~45 KB | **本详细报告** |
| `apk_info.json` | 831 B | APK 元数据摘要 |
| `evidence/android_package_evidence.json` | 547 B | Android 清单证据摘要 |
| `evidence/jni_bindings_evidence.json` | 1.6 KB | JNI 绑定分析摘要 |
| `evidence/all_jni_libraries.json` | 14.5 KB | 138 个 SO 库完整清单 |

---

*报告生成时间: 2026-12-09 23:58 (Asia/Singapore)*  
*证据哈希: `ev_e1ef8c7b1dfab7d2168baf4bb1766ffabc910ae6ad31ab31b26a630a81c3805e`*