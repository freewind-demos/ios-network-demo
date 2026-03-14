# iOS Network Demo

## 简介

展示 iOS 网络请求：URLSession 基本用法。

## 启动和使用

在 Xcode 中打开 `ios-network-demo.xcodeproj`，运行即可。

## 教程

### 发送网络请求

```swift
URLSession.shared.dataTask(with: url) { data, response, error in
    // 处理响应
}.resume()
```

### 注意事项

- 网络请求需要在后台执行
- 回到主线程更新 UI
