# iOS Network Demo

## 简介

本 Demo 展示 iOS 网络请求的基本用法，使用 URLSession 发送 HTTP 请求并获取响应。URLSession 是 iOS 原生网络编程的核心 API。

## 基本原理

URLSession 是 iOS 中处理网络请求的官方 API，其核心机制包括：

1. **会话管理**：通过 URLSession 管理网络请求的生命周期
2. **任务类型**：支持数据任务、下载任务、上传任务等
3. **异步执行**：网络请求在后台线程执行，避免阻塞主线程
4. **回调处理**：通过闭包（Closure）处理请求结果
5. **线程安全**：需要在主线程更新 UI，后台线程处理网络数据

## 教程

### 1. 创建 URL

```swift
guard let url = URL(string: "https://httpbin.org/json") else { return }
```

### 2. 创建网络请求任务

```swift
URLSession.shared.dataTask(with: url) { data, response, error in
    // 处理响应
}.resume()
```

### 3. 处理响应

```swift
URLSession.shared.dataTask(with: url) { data, response, error in
    // 错误处理
    if let error = error {
        print("请求错误: \(error.localizedDescription)")
        return
    }

    // 数据处理
    if let data = data {
        let str = String(data: data, encoding: .utf8)
        print(str)
    }
}.resume()
```

### 4. 更新 UI

```swift
DispatchQueue.main.async {
    // 在主线程更新 UI
    self.resultLabel.text = "请求完成"
}
```

### 5. URLSession 配置

```swift
let config = URLSessionConfiguration.default
let session = URLSession(configuration: config)
```

## 关键代码详解

本 Demo 完整展示了网络请求的完整流程：

### UI 组件初始化

```swift
private let resultLabel = UILabel()
private let activityIndicator = UIActivityIndicatorView(style: .large)
```

**说明**：
- `resultLabel`：显示请求结果
- `activityIndicator`：显示加载中的旋转指示器

### 发起请求

```swift
@objc private func sendRequest() {
    resultLabel.text = "请求中..."
    activityIndicator.startAnimating()

    guard let url = URL(string: "https://httpbin.org/json") else { return }

    URLSession.shared.dataTask(with: url) { [weak self] data, response, error in
        // 处理完成后的回调
    }.resume()
}
```

**关键点说明**：
- `guard let url = URL(...) else { return }`：安全地创建 URL
- 使用 `URLSession.shared` 获取共享会话实例
- 调用 `.resume()` 启动任务（这是最容易被忘记的一步！）
- 使用 `[weak self]` 避免循环引用

### 响应处理

```swift
URLSession.shared.dataTask(with: url) { [weak self] data, response, error in
    DispatchQueue.main.async {
        self?.activityIndicator.stopAnimating()

        if let error = error {
            self?.resultLabel.text = "错误: \(error.localizedDescription)"
            return
        }

        if let data = data, let str = String(data: data, encoding: .utf8) {
            self?.resultLabel.text = "响应:\n\(str)"
        }
    }
}.resume()
```

**代码解析**：

1. **回到主线程**：`DispatchQueue.main.async { }` 确保 UI 更新在主线程执行
2. **停止加载指示器**：`activityIndicator.stopAnimating()`
3. **错误处理**：检查 `error` 是否存在
4. **数据解析**：将 `Data` 转换为字符串显示

### 使用 httpbin.org

本 Demo 使用 httpbin.org 作为测试 API，这是一个免费的 HTTP 请求测试服务：
- https://httpbin.org/json：返回 JSON 格式的响应
- 请求简单，无需认证

### Auto Layout 约束

```swift
NSLayoutConstraint.activate([
    button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    button.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 30),

    activityIndicator.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    activityIndicator.centerYAnchor.constraint(equalTo: view.centerYAnchor),

    resultLabel.topAnchor.constraint(equalTo: button.bottomAnchor, constant: 30),
    resultLabel.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20),
    resultLabel.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20)
])
```
- 加载指示器居中显示
- 结果标签左右有边距，确保多行文本有合适留白

## 运行效果

1. 屏幕显示"发送请求"按钮和"等待请求..."状态文本
2. 点击按钮后：
   - 状态变为"请求中..."
   - 加载指示器开始旋转
3. 请求完成后：
   - 加载指示器停止
   - 状态区域显示 JSON 响应内容
4. 如果请求失败，显示错误信息

## 注意事项

1. **必须调用 resume()**：URLSession 任务是暂停状态创建的，需要调用 resume() 开始执行
2. **主线程更新 UI**：网络回调在后台线程，必须手动切换到主线程更新 UI
3. **内存管理**：使用 `[weak self]` 避免循环引用
4. **网络权限**：iOS 默认允许网络请求，但注意 App Transport Security 配置
