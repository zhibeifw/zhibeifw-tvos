# 智悲佛网 · tvOS

面向 Apple TV。

## 本地构建

在 Xcode 中打开 `ios/ZhibeiFW.xcodeproj`，选择 `ZhibeiFWTV` 方案及对应设备。以下命令可在装有相应平台 SDK 的 Mac 上检查编译。

```sh
xcodebuild -project ios/ZhibeiFW.xcodeproj -scheme ZhibeiFWTV -configuration Debug -destination "generic/platform=tvOS Simulator" CODE_SIGNING_ALLOWED=NO build
```
