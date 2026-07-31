# WebAppWrapper — 网址封装 APP

把 `https://47.242.128.61:8000` 封装成手机 APP，打开即用。

---

## 方案一：添加到主屏幕（推荐，零成本立即可用）

不需要编译任何东西，1 分钟搞定。

### 小米澎湃OS 3 操作步骤：

1. 打开手机自带的 **「浏览器」**（小米浏览器）
2. 地址栏输入 `https://47.242.128.61:8000` 访问
3. 因为是自签名证书，会弹出「您的连接不是私密连接」警告
   - 点击 **「高级」** → **「继续前往」**（信任证书）
4. 网页加载出来后，点浏览器底部的 **「菜单」**（三条杠图标）
5. 选择 **「添加到主屏幕」** 或 **「添加快捷方式」**
6. 命名（比如「魔戒」），确认

桌面就会出现一个图标，点开就是全屏网页，体验接近原生 APP。

---

## 方案二：编译 APK（用 Android Studio）

适合有电脑且愿意装开发工具的人。

### 步骤：
1. 安装 [Android Studio](https://developer.android.com/studio)（免费）
2. 打开 Android Studio → `File` → `Open` → 选 `WebAppWrapper` 文件夹
3. 等 Gradle 同步完成
4. `Build` → `Build Bundle(s)/APK(s)` → `Build APK(s)`
5. 点通知里的 `locate` 找到 APK，传手机安装

---

## 方案三：GitHub 云端编译（免安装，免费，推荐！）

不想装 Android Studio？用 GitHub 云端帮你编译，全程不装任何软件。

### 步骤：

1. **注册 GitHub**：去 [github.com](https://github.com) 注册免费账号
2. **创建仓库**：点右上角 `+` → `New repository`
   - 名字随便填，比如 `mojie`
   - 选 **Public**（免费私有仓库也能编译，但 Public 更方便）
   - 勾选 `Add a README file`
   - 点 `Create repository`
3. **上传项目文件**：
   - 在仓库页面点 `Add file` → `Upload files`
   - 把 `WebAppWrapper` 文件夹里**所有文件和文件夹**拖进去
   - 包括 `.github` 文件夹（隐藏文件夹，别漏了！）
   - 点 `Commit changes` 提交
4. **等自动编译**：提交后 GitHub 会自动开始编译
   - 点仓库上方的 **`Actions`** 标签查看进度
   - 黄色转圈 = 编译中，绿色勾 = 成功，红色叉 = 失败
   - 大约 3-5 分钟
5. **下载 APK**：
   - 编译成功后，点进这次构建记录
   - 页面最下方 **`Artifacts`** 区域有个 `mojie-apk`
   - 点击下载，得到一个 zip
   - 解压后就是 `app-debug.apk`
6. **装手机**：APK 传到手机，点击安装（需开启"允许未知来源"）

> Debug 版已自带签名，可直接安装。

---

## 如何修改？

### 改目标网址
打开 `app/src/main/java/com/webapp/wrapper/MainActivity.java`，找到：
```java
private static final String TARGET_URL = "https://47.242.128.61:8000";
```
改成你想要的任何网址即可。

### 改 APP 名字
打开 `app/src/main/res/values/strings.xml`，修改 `app_name` 的值。

### 改图标
替换 `app/src/main/res/drawable/ic_launcher_foreground.xml` 里的矢量图形，
或把 `app/src/main/res/values/colors.xml` 里的 `launcher_bg` 颜色改掉。

---

## 技术说明

- 最低系统：Android 8.0（API 26），澎湃OS 3 完全兼容
- 已处理自签名证书信任（`onReceivedSslError` → `proceed`）
- **沉浸式透明状态栏** + 导航栏（Edge-to-edge 全屏体验）
- **加载进度条**（顶部金色进度条，加载完成自动隐藏）
- **网络错误页**（连接失败显示提示 + 重试按钮）
- **Splash 启动背景**（冷启动不白屏闪烁）
- **双击退出**（返回到底后提示"再按一次退出"，防误触）
- 支持网页内文件上传选择（多选）
- 返回键优先网页后退
- **WebView 内存泄漏防护**（onDestroy 先 removeView 再 destroy）
- **ProGuard 混淆规则**（release 构建安全）
- **GitHub Actions 自动编译**（云端生成 APK，无需本地开发环境）

---

_由 WorkBuddy 生成_
