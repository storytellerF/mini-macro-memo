# 开发指南

## SDK 与构建要求

应用使用 Expo SDK 58、React Native 0.88.2，以及 Node.js 26 或更新版本。AsyncStorage 保持 SDK 58 推荐的 2.2.0。CI 和 Web Docker 构建使用 Node.js 26；Expo 58 不支持 Node.js 25。Expo prebuild 根据 SDK 58 模板生成 Gradle 9.4.1。不要通过修改被忽略的原生目录，脱离 SDK 单独升级 Wrapper。

React 与 React DOM 保持 19.3.1，Worklets 保持 0.13.1，以保留 Dependabot 的补丁更新。这些版本满足 React Native 的 React peer 版本范围，以及 Reanimated 4.7 对 Worklets 0.13.x 的兼容范围。SDK 当前精确推荐 19.3.0 和 0.13.0，因此 `expo.install.exclude` 只针对这两项具体推荐设置例外。Expo 推荐变化时重新评估这些例外，不要用它们绕过其他发布系列的检查。

## 从源码运行

在仓库根目录运行 `npm ci`。准备好 JDK 17 和 Android SDK，并启动模拟器或连接已启用 USB 调试的设备，执行 `npm run android` 构建并启动应用。Android 环境的配置步骤见 [Expo Android 指南](https://docs.expo.dev/workflow/android-studio-emulator/)。

在配有 Xcode 的 macOS 上，可运行 `npm run ios` 启动 iOS 构建。在浏览器中预览界面可运行 `npm run web`。在已安装兼容版本 Expo Go 的设备上，可用 `npm start` 启动开发服务器，再按终端提示打开应用。

界面路由位于 `app/`，Apify API 和下载历史的实现位于 `services/`。

## 检查与 Android 构建

安装依赖后，在仓库根目录运行以下命令，执行与 Android CI 一致的源码和 Web 检查。

```sh
npx expo install --check
npx expo-doctor
npx tsc --noEmit
npm run lint
npx expo export --platform web
```

如需验证所有平台的打包，可另外运行 `npx expo export --platform all`。如需生成 Android release APK，从仓库根目录运行以下命令。

```sh
npx expo prebuild --platform android --no-install
cd android
./gradlew assembleRelease
```

在 Windows PowerShell 中将最后一条命令换成 `.\gradlew.bat assembleRelease`。APK 位于 `android/app/build/outputs/apk/release/`。

[测试工作流](.github/workflows/test.yml)在面向 `main` 的 PR 中执行无签名验证，主分支和手动构建先调用同一套检查。

[Android 工作流](.github/workflows/build-android.yml) 通过 `COM_STORYTELLER_F_SIGN_*` secrets 向 [Expo 签名插件](plugins/with-android-signing.js) 提供发布签名配置。签名插件将诊断输出到 stderr，确保 `npx expo config --json` 等命令在 stdout 输出有效 JSON。

SDK 58 Router 组件使用 `expo-router/tabs` 和 `expo-router/react-navigation` 导出的导航类型与基础组件。Router 自定义标签按钮应使用这些导出，确保类型与 Router 内置导航组件匹配。

## Windows Android Release 构建排障

先运行 `npx expo install --check` 验证 SDK 依赖兼容性。如果原生构建在 React Native codegen 阶段报 `ninja: error: mkdir(...): No such file or directory` 或文件名过长，检查 `android/app/.cxx` 下 `CMakeCache.txt` 记录的 `CMAKE_MAKE_PROGRAM` 和失败目标的完整路径。CMake 生成的对象文件路径可能超过 Windows 工具链支持的长度。

确认 Windows 已启用长路径。优先安装包含 Ninja 1.12 或更新版本的 Android SDK CMake，再用本机 Gradle 用户目录的 `android.cmakeVersion` 属性选择它。切换后，在干净的临时构建副本重新运行 Expo prebuild，以便 CMake 使用新的工具链。具体安装和配置步骤见 [Expo 的 Windows 长路径说明](https://docs.expo.dev/troubleshooting/windows-long-paths/)。

如果本机仍使用 SDK 自带的旧版 Ninja，可以在短路径的临时副本运行 `npx expo prebuild --platform android --no-install`，再把以下参数加到生成的 `android/app/build.gradle` 中 `android.defaultConfig.externalNativeBuild.cmake` 配置块：

```groovy
arguments "-DCMAKE_OBJECT_PATH_MAX=245"
```

从生成的 `android` 目录运行 `gradlew.bat --no-daemon assembleRelease`，检查 `app/build/outputs/apk/release/` 下的 APK。这个组合已在 Windows 上生成包含 arm64-v8a、armeabi-v7a、x86 和 x86_64 的 Release APK。将上述参数和生成文件留在临时构建副本。

## Android CI 缓存

Android 工作流使用 `gradle/actions/setup-gradle` 缓存 Gradle User Home，包括 Wrapper 分发包和下载的依赖。只有 `main` 推送写入依赖缓存。PR 和手动检查只读恢复。[发布工作流](.github/workflows/release.yml)从标签调用同一个[构建流程](.github/workflows/build.yml)，跳过重复的 Expo 和源代码检查，只读恢复 npm 与 Gradle 的 Actions 缓存。Gradle 版本仍由 `npx expo prebuild` 生成的 Wrapper 决定。生成的 Android 项目和签名文件不包含在此缓存中。

验证变更时，先在 `main` 运行工作流填充缓存，再打开 pull request，查看 setup-gradle 恢复日志和作业摘要。两次运行都必须从干净检出完成 prebuild 和 `assembleRelease`。PR 不传入签名凭据，也不上传 APK，主分支构建后验证 APK artifact。比较构建耗时和缓存传输大小；仅命中缓存不能证明提速。更改 Expo 依赖或生成的 Wrapper 版本后，确认构建正确解析所需版本。

## 依赖更新

Dependabot 每周检查根目录 npm 依赖、GitHub Actions 和 Docker 基础镜像。每种生态最多允许五个未关闭的版本更新 pull request。npm 的 minor 和 patch 更新合并分组，Actions 的 minor 和 patch 更新也分别合并分组；major 更新保持独立，便于审查。更新不会自动合并。Expo、React Native 和原生模块更新必须根据目标 SDK 的兼容性表一起审查，即使 Dependabot 将其标记为 minor 更新，例如 React Native 0.x 版本。

npm 更新先运行 `npm ci` 和 `npx expo install --check`，确认 Expo SDK 兼容性，再审查 Android 构建。Dependabot 不管理 Expo prebuild 生成的 Gradle 文件。只有 `.github/dependabot.yml` 出现在仓库默认分支时配置才会生效；fork 仓库还需要在 Settings 中启用 Dependabot 版本更新。
