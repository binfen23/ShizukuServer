# ShizukuServer

> 一个 **原生 Android 轻量 HTTP 服务**，通过 **Shizuku** 提供 ADB / 无线调试场景下的 **点击、滑动、Shell 执行** 能力，适合自动化、脚本控制、远程调试。

---

## ✨ 特性

- ✅ **完全原生**，不依赖任何第三方库（无 AppCompat、无 Retrofit、无 OkHttp）
- ✅ **轻量**，仅 3 个必要系统权限
- ✅ **内置便携环境**：Android SDK / Gradle / JDK 均本地化，**无需额外安装**
- ✅ **一键编译**：`./gradlew assembleDebug`
- ✅ **HTTP API**：
  - `GET  /`：返回 Shizuku 授权状态
  - `POST /tap`：点击屏幕
  - `POST /swipe`：滑动屏幕
  - `POST /exec`：执行 Shell 命令（通过 rish）
- ✅ **未授权保护**：未授权 Shizuku 时，敏感接口返回错误，服务仍可启动
- ✅ **沉浸式 UI**：
  - 无 ActionBar / 全屏
  - 圆角卡片、阴影、清爽配色
  - 状态栏显示 `0.0.0.0:port   ip:port`（可长按复制）
- ✅ **日志系统**：
  - 时间前缀 `[MM-dd HH:mm:ss]`
  - 状态前缀 `[调用]/[成功]/[失败]`
  - 顶部新增、可复制
- ✅ **端口输入防抖**：失焦或回车才重启服务
- ✅ **状态指示**：彩色圆点 + 文字

---

## 📱 权限说明（最小集）

| 权限 | 用途 |
|---|---|
| `INTERNET` | 监听 HTTP ServerSocket（系统限制） |
| `FOREGROUND_SERVICE` | 启动前台服务（Android 8+ 必需） |
| `FOREGROUND_SERVICE_SPECIAL_USE` | 对应 `specialUse` 服务类型 |

> ⚠️ **无法移除以上任何权限**，否则会导致服务启动失败或崩溃。

---

## 🚀 快速开始

### 1️⃣ 环境要求

- Android 设备已开启 **无线调试** 或 **USB 调试**
- 已安装并授权 **Shizuku**
- Windows / Linux / macOS（本项目已内置 Windows 便携环境）

---

### 2️⃣ 编译（一键）

```powershell
cd ShizukuServer-src
.\gradlew.bat assembleDebug
```

输出 APK：
```
app\build\outputs\apk\debug\app-debug.apk
```

---

### 3️⃣ 安装到手机

```powershell
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

或使用无线调试：
```powershell
adb connect 192.168.1.123:5555
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

---

### 4️⃣ 使用

1. 打开 **ShizukuServer**
2. 确保 Shizuku 已授权
3. 点击 **启动服务**
4. 查看状态栏获取地址，例如：
   ```
   0.0.0.0:8080   192.168.1.123:8080
   ```

---

## 🌐 HTTP API 示例

### 查看 Shizuku 状态

```bash
curl http://192.168.1.123:8080/
```

返回：
```json
{"shizuku":true}
```
或（未授权）：
```json
{"shizuku":false}
```

---

### 点击屏幕

```bash
curl -X POST http://192.168.1.123:8080/tap \
  -H "Content-Type: application/json" \
  -d "{\"x\":500,\"y\":1200}"
```

成功：
```json
{"ok":true,"action":"tap"}
```

未授权：
```json
{"error":"no shizuku permission"}
```

---

### 滑动屏幕

```bash
curl -X POST http://192.168.1.123:8080/swipe \
  -H "Content-Type: application/json" \
  -d "{\"x1\":500,\"y1\":2000,\"x2\":500,\"y2\":800,\"duration\":400}"
```

---

### 执行 Shell 命令

```bash
curl -X POST http://192.168.1.123:8080/exec \
  -H "Content-Type: application/json" \
  -d "{\"cmd\":\"ls /sdcard\"}"
```

返回：
```json
{"ok":true,"output":"..."}
```

---

## 📂 项目结构

```
ShizukuServer-src/
├── android-sdk/                          # 内置 Android SDK
├── app/
│   └── src/main/
│       ├── java/rikka/app/shizukuserver/   # 核心源码
│       ├── res/                            # 资源文件
│       └── AndroidManifest.xml
├── gradle-9.5.1-bin/                     # 内置 Gradle
├── OpenJDK17U-jdk_x64_windows_hotspot_17.0.19_10/  # 内置 JDK
├── build.gradle
├── gradle.properties
├── settings.gradle
├── gradlew                                # Linux/Mac
└── gradlew.bat                            # Windows
```

---

## ⚙️ 技术细节

- UI：原生 `android.widget`（无 AppCompat）
- HTTP Server：原生 `ServerSocket`
- Shizuku 通信：原生 `rish` 执行方式
- 日志：从顶部新增，带时间 & 状态前缀
- 端口防抖：失焦或回车触发，避免频繁重启
- 内网 IP：通过 `NetworkInterface` 原生获取

---

## ❤️ 致谢

- [Shizuku](https://github.com/RikkaApps/Shizuku)
- [rish](https://github.com/RikkaApps/rish)

---

## 📄 License

MIT
