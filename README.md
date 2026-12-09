# 学习通 Android App 逆向分析报告

## 基本信息

| 项目 | 值 |
|------|-----|
| **包名** | `com.chaoxing.mobile` |
| **版本名** | 7.0.6 |
| **版本号** | 10997 |
| **最小 SDK** | 23 (Android 6.0) |
| **目标 SDK** | 31 (Android 12) |
| **APK SHA-256** | `b1d19bd79d1a98c0e68da9672ec9377409ae3b4f74878f2b033d0cde04dba8d9` |
| **APK 大小** | 270.7 MB |
| **分析工具** | JADX 0.7.1 (via REA) |

---

## 权限分析

APK 共声明 **127 个权限**，主要分类如下：

### 核心权限
- `INTERNET` - 网络访问
- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` - 精确/粗略定位
- `CAMERA` - 相机访问
- `RECORD_AUDIO` - 录音
- `READ_PHONE_STATE` - 电话状态读取
- `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` - 存储读写

### 前台服务权限
- `FOREGROUND_SERVICE` (多个类型：MEDIA_PROJECTION, MEDIA_PLAYBACK, MICROPHONE, SPECIAL_USE, CONNECTED_DEVICE)

### 推送/通知相关
- `RECEIVE_BOOT_COMPLETED` - 开机自启
- `POST_NOTIFICATIONS` - 通知权限 (Android 13+)
- 厂商推送权限：华为、小米、OPPO、vivo、魅族、荣耀等

### 特殊权限
- `REQUEST_INSTALL_PACKAGES` - 请求安装包
- `SYSTEM_ALERT_WINDOW` / `SYSTEM_OVERLAY_WINDOW` - 悬浮窗
- `READ_LOGS` - 读取系统日志
- `KILL_BACKGROUND_PROCESSES` - 杀后台进程
- `CHANGE_CONFIGURATION` - 修改系统配置

---

## 组件清单

### Activities (512 个，已达容量上限)

#### 入口 Activity
| 组件名 | 导出 | 启动模式 | 说明 |
|--------|------|----------|------|
| `com.chaoxing.mobile.activity.SplashActivity` | ✅ | 标准 | 主启动页 |
| `SplashActivityAlias4` (alias) | ✅ | - | 别名，带 `tingyun.100883` Scheme |
| `SplashActivityAlias3` (alias) | ✅ | - | 别名，带 `tingyun.100883` Scheme |
| `SplashActivityAlias2` (alias) | ✅ | - | 别名，带 `tingyun.100883` Scheme |

#### 关键业务 Activity
| 组件名 | 导出 | Intent Filter | 说明 |
|--------|------|---------------|------|
| `JumpActivity` | ✅ | `VIEW` + `NDEF_DISCOVERED` | 深链跳转、NFC |
| `AuthActivity` | ✅ | `com.chaoxing.mobile.action.AUTH` | 认证授权 |
| `AuthUriActivity` | ✅ | `VIEW` + `BROWSABLE` | OAuth 回调 (`cxauthz://`, `xuexitong.com/authz`) |
| `LoginActivity` | ❌ | - | 登录页 |
| `PromotionActivity` | ❌ | - | 促销/活动页 |

#### 功能模块 Activity (部分)
- **直播**: `LiveActivity`, `ReplayActivity`, `LiveVerificationActivity`
- **群组**: `GroupListActivity`, `HomeGroupContainerActivity`, `GroupInviteActivity`
- **转发/分享**: `ForwardActivity`, `ShareToChatActivity`
- **设置**: `SettingsActivity`, `BackupActivity`, `PingActivity`
- **个人信息**: `PersonNameEditActivity`, `PersonSexEditActivity`, 等
- **下载**: `ChapterDownloadActivity`
- **任务/番茄**: `MissonGroupActivity`, `CreateMissonGroupActivity`

---

## JNI 原生库分析

APK 包含 **138 个原生库** (仅 arm64-v8a)，总计约 150 MB。

### 关键库分类

#### 1. 音视频处理
| 库文件 | 大小 | 导出符号 | 备注 |
|--------|------|----------|------|
| `libAudioCodecer.so` | 20 KB | 解析失败 | 音频编解码 |
| `libVideoCodecer.so` | 45 KB | 解析失败 | 视频编解码 |
| `libagora-rtc-sdk.so` | 24.8 MB | 0 | 声网 RTC SDK |
| `libagora-ffmpeg.so` | 6.2 MB | 0 | FFmpeg 封装 |
| `libswresample.so` | 195 KB | 0 | 重采样 |
| `libswscale.so` | 278 KB | 0 | 缩放/格式转换 |

#### 2. 百度 SDK
| 库文件 | 大小 | JNI_OnLoad | 导出符号 |
|--------|------|------------|----------|
| `libBaiduMapSDK_base_v7_6_1.so` | 506 KB | ❌ | 25 |
| `libBaiduMapSDK_map_v7_6_1.so` | 9.6 MB | ✅ | 12 (2 表, 616 项) |
| `libBaiduSpeechSDK.so` | 1.1 MB | 解析失败 | - |

#### 3. 人脸/活体检测 (超算/云从)
| 库文件 | 大小 | 状态 |
|--------|------|------|
| `libCrwDLiveDetect.so` | 1.8 MB | 解析失败 |
| `libCrwFastFaceDetect.so` | 1.7 MB | 解析失败 |
| `libCrwLiveDetect.so` | 1.7 MB | 解析失败 |
| `libCrwSpoof_dazzl.so` | 2.0 MB | 解析失败 |
| `libFaceDetectJni.so` | 69 KB | 解析失败 |
| `libLiveDazzleJni.so` | 41 KB | 解析失败 |
| `libLiveRgbMsJni.so` | 41 KB | 解析失败 |

#### 4. 安全/加固/反调试
| 库文件 | 大小 | 说明 |
|--------|------|------|
| `libsecurity8.so` | 1.6 MB | 安全库 |
| `libsecuritylib.so` | 1.1 MB | 5 导出符号 |
| `libxhook.so` | 28 KB | Hook 框架 |
| `libdexjni.so` | 3.9 MB | DEX 操作 |
| `libDexHelper.so` / `libDexHelper-x86.so` | ~1 MB | DEX 助手 |
| `libxcrash.so` / `libxcrash_dumper.so` | ~200 KB | 崩溃捕获 |
| `libtingyun-*.so` (3个) | ~1 MB | 听云 APM |

#### 5. 通用工具库
- `libyuv.so` / `libyuv_android.so` / `libyuv_shared.so` - YUV 处理
- `libssl.so` / `libcrypto.so` (推测) - OpenSSL
- `libspeex.so` - Speex 音频压缩
- `libzbar.so` - 条码/二维码扫描
- `libVuforiaEngine.so` - 34.5 MB, AR 引擎 (64 表, 129 项)
- `libUnityDriver.so` - Unity 交互

### 解析失败库统计
- **97 个库** ELF section name table 解析失败 (可能被加壳/混淆)
- **41 个库** 成功解析导出符号和重定向表

---

## 资源文件

- **总资源数**: 19,337 个
- **主要类型**: drawable (各密度), layout, values, anim, raw, assets
- **特殊资产**: 
  - `assets/oaid_cert/com.chaoxing.mobile.cert.pem` - OAID 证书
  - `assets/oaid_cert/com.chaoxing.mobileinhouse.cert.pem` - 企业版 OAID 证书

---

## 关键代码特征 (JADX 静态分析)

### 包结构 (336 个类)
```
com.chaoxing.mobile
├── activity/           # 512 个 Activity
├── auth/page/          # OAuth 认证页
├── live/               # 直播模块
├── group/              # 群组/圈子
├── forward/            # 转发分享
├── fanya/              # 番茄/任务
├── chat/               # 聊天/IM
├── settings/           # 设置
├── account/            # 账号体系
├── downloadspecial/    # 专题下载
├── resource/           # 资源管理
└── main/               # 主界面
```

### 网络通信特征
- **Scheme 深链**: `goethe://`, `cxstudy://`, `opencourse://`, `chaoxingshareback://`, `cxauthz://`, `tingyun.100883://`
- **Host 白名单**: `xuexitong.com`, `chaoxing.com` 及子域名
- **推送通道**: 华为/小米/OPPO/vivo/魅族/荣耀 + 自建长连接

### 加固/保护特征
1. **多重加固**: 听云 + 自研 + 百度安全 + 云从科技
2. **SO 加密**: 97/138 个 SO 解析失败
3. **DEX 保护**: `libdexjni.so` + `libDexHelper.so` 暗示运行时解密/加载
4. **反调试**: `libxhook.so` + `libsecurity*.so` + 听云 APM
5. **崩溃上报**: `libxcrash.so` + `libucrash*.so` 双套崩溃采集

---

## 逆向建议

### 优先分析目标
1. **`JumpActivity`** - 深链/NFC 入口，攻击面最大
2. **`AuthUriActivity`** - OAuth 回调，可能存在重定向/Token 泄露
3. **`libBaiduMapSDK_map_v7_6_1.so`** - 有 JNI_OnLoad，导出表完整
4. **`libsecuritylib.so`** - 核心安全逻辑，仅 5 导出符号
5. **`libxhook.so`** - Hook 框架，可能隐藏关键调用

### 动态分析环境
```bash
# 建议环境
- Android 12+ (targetSdk=31)
- Magisk + Zygisk + Shamiko (隐藏 Root)
- Frida 16.x + objection
- Xposed + JustTrustMe / SSLUnpinning
- 听云/百度 SDK 行为监控
```

### 关键 Hook 点
- `com.chaoxing.mobile.auth.page.AuthUriActivity.onNewIntent`
- `com.chaoxing.mobile.activity.JumpActivity.onCreate`
- `libsecuritylib.so` 导出函数
- `libBaiduMapSDK_map_v7_6_1.so` JNI_OnLoad
- `libxcrash.so` / `libucrash.so` 崩溃上报逻辑

---

## 证据链

本报告基于以下 REA 证据生成：

| 证据 ID | 操作 | 说明 |
|---------|------|------|
| `ev_af52c1a86fcb1d97bb1420271b6981a8bd568413155d1769ed929087eacd947d` | `inspect_android_package` | APK 清单、权限、组件完整清单 |
| `ev_1db362ca89bb9f8e2d45bfe5f355bb18cc0dd5b304a782b286d38d17700a778a` | `inspect_android_jni_bindings` | 138 个 JNI 库详细元数据 |

完整证据包可通过 REA `export_evidence_bundle` 导出。

---

## 免责声明

⚠️ **仅供安全研究与教学使用**

- 本分析基于静态逆向工程，未执行任何目标代码
- 所有发现均为公开 APK 文件的静态观测结果
- 请遵守当地法律法规及《网络安全法》《数据安全法》
- 严禁用于任何未授权访问、数据窃取或破坏服务行为
- 如涉及版权/商业秘密，请联系权利人处理

---

*报告生成时间: 2026-12-09*  
*分析环境: REA 6.10.1 + JADX 0.7.1 + Ghidra 12.2*