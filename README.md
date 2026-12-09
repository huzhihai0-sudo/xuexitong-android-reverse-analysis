# 学习通 Android App 逆向分析报告

## 基本信息

| 项目 | 值 |
|------|-----|
| **包名** | `com.chaoxing.mobile` |
| **版本名** | 7.0.6 |
| **版本号** | 10997 |
| **最小 SDK** | 23 (Android 6.0) |
| **目标 SDK** | 31 (Android 12) |
| **编译 SDK** | 36 (Android 14) |
| **APK SHA-256** | `b1d19bd79d1a98c0e68da9672ec9377409ae3b4f74878f2b033d0cde04dba8d9` |
| **APK 大小** | 270.7 MB |
| **分析工具** | REA 6.10.1 + JADX 0.7.1 + Ghidra 12.2 |
| **分析时间** | 2026-12-09 |

---

## 核心发现摘要

| 维度 | 关键数据 | 风险等级 |
|------|----------|----------|
| **加固厂商** | 梆梆安全 (`com.secneo.apkwrapper`) | 🔴 |
| **权限总数** | 127 个 (含 23 个危险权限) | 🔴 |
| **导出组件** | 14 个 Activity + 2 个 Service | 🔴 |
| **深链 Scheme** | 7 个 (`goethe://`, `cxstudy://`, `cxauthz://` 等) | 🔴 |
| **JNI 库总数** | 138 个 (仅 arm64-v8a) | 🟠 |
| **SO 解析失败** | 97/138 (70.3%) 疑似加壳/混淆 | 🔴 |
| **关键安全库** | `libsecuritylib.so` (5导出), `libxhook.so`, `libdexjni.so` | 🔴 |
| **崩溃/行为上报** | 双套系统 (xcrash + ucrash + 友盟) | 🟠 |

---

## 详细报告文件

| 文件 | 说明 |
|------|------|
| [`xuexitong_detailed_analysis.md`](xuexitong_detailed_analysis.md) | **完整深度分析报告** (含组件全貌、JNI库清单、Hook点、动态分析建议) |
| [`apk_info.json`](apk_info.json) | APK 元数据摘要 |
| [`evidence/android_package_evidence.json`](evidence/android_package_evidence.json) | Android 清单证据摘要 |
| [`evidence/jni_bindings_evidence.json`](evidence/jni_bindings_evidence.json) | JNI 绑定分析摘要 |
| [`evidence/all_jni_libraries.json`](evidence/all_jni_libraries.json) | 138 个 SO 库完整清单 |

---

## 快速导航

### 🎯 优先逆向目标
1. **`JumpActivity`** - 深链/NFC 入口，Scheme: `goethe://`, `cxstudy://`, `opencourse://`, `chaoxingshareback://`
2. **`AuthUriActivity`** - OAuth 回调，Scheme: `cxauthz://`, `xuexitong.com/authz`
3. **`libBaiduMapSDK_map_v7_6_1.so`** - 有 JNI_OnLoad，12 导出符号，2 表 616 项
4. **`libsecuritylib.so`** - 核心安全逻辑，仅 5 导出符号
5. **`libxhook.so`** - Inline Hook 框架，监控所有 API 拦截

### 🔧 动态分析环境
```bash
# 设备: Android 12+ (targetSdk=31)
# Root: Magisk + Zygisk + Shamiko
# 工具: Frida 16.x + objection + SSLUnpinning

# 关键 Hook 点
frida -U -f com.chaoxing.mobile \
  -e "Java.perform(() => { \
    const JumpActivity = Java.use('com.chaoxing.mobile.activity.JumpActivity'); \
    JumpActivity.onCreate.implementation = function(bundle) { \
      console.log('[JumpActivity] Intent:', this.getIntent().getDataString()); \
      return this.onCreate(bundle); \
    }; \
  })"
```

### 📋 证据链
| Evidence ID | 操作 | 说明 |
|-------------|------|------|
| `ev_e1ef8c7b1dfab7d2168baf4bb1766ffabc910ae6ad31ab31b26a630a81c3805e` | `inspect_android_package` (complete) | 完整 APK 清单、权限、组件、Manifest 文本 |
| `ev_1db362ca89bb9f8e2d45bfe5f355bb18cc0dd5b304a782b286d38d17700a778a` | `inspect_android_jni_bindings` | 138 个 JNI 库完整元数据 |

---

## 免责声明

⚠️ **仅供授权安全研究、教学、兼容性测试使用**

- 本分析基于 **纯静态逆向工程**，**未执行任何目标代码**
- 所有发现均为公开 APK 文件的静态观测结果
- 请严格遵守《网络安全法》《数据安全法》《个人信息保护法》
- **严禁**用于未授权访问、数据窃取、服务破坏、作弊工具开发
- 如涉及版权/商业秘密，请联系权利人 (超星/学习通) 处理

---

*仓库: https://github.com/huzhihai0-sudo/xuexitong-android-reverse-analysis*  
*生成时间: 2026-12-09*