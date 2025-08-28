# 🚀 抓鬼游戏开发环境设置指南

## 📋 环境要求

### 🖥️ 系统要求
- **操作系统**: Windows 10/11 (64位)
- **内存**: 最少8GB，推荐16GB
- **存储**: 至少10GB可用空间
- **显卡**: 支持DirectX 11或OpenGL 3.3

### 🛠️ 必需软件

#### 1. Unity Hub 和 Unity Editor
```bash
# 1. 下载Unity Hub
# 访问：https://unity3d.com/get-unity/download

# 2. 安装Unity 2022.3 LTS
# 在Unity Hub中选择：Installs -> Add -> Unity 2022.3.x LTS
# 必须勾选的模块：
# - Android Build Support (包含Android SDK & NDK)
# - iOS Build Support (如果要发布iOS)
# - Microsoft Visual Studio Community 2022
```

#### 2. 代码编辑器
**推荐选项A: Visual Studio 2022 Community** (免费)
```bash
# 访问：https://visualstudio.microsoft.com/downloads/
# 安装时勾选：
# - .NET桌面开发
# - 使用Unity的游戏开发
```

**选项B: JetBrains Rider** (付费，功能更强大)
```bash
# 访问：https://www.jetbrains.com/rider/
# 30天免费试用
```

#### 3. 版本控制
```bash
# Git for Windows
# 访问：https://git-scm.com/download/win

# 配置Git (首次使用)
git config --global user.name "您的用户名"
git config --global user.email "您的邮箱"
```

#### 4. 可选工具
```bash
# GitHub Desktop (可视化Git客户端)
# 访问：https://desktop.github.com/

# Unity包管理器需要的工具
# Node.js (如果使用Web相关包)
# 访问：https://nodejs.org/
```

## 🎮 Unity项目设置

### 1. 创建新项目
1. 打开Unity Hub
2. 点击"New project"
3. 选择"2D Core"模板
4. 项目名称：ZhuaGui_Project
5. 位置：D:\codes\zhuagui\
6. 点击"Create project"

### 2. 配置项目设置
```csharp
// 1. File -> Project Settings

// Platform Settings 平台设置
Build Settings -> Platform: Android
Player Settings -> Company Name: [您的公司名]
Player Settings -> Product Name: 抓鬼 ZhuaGui
Player Settings -> Bundle Identifier: com.yourcompany.zhuagui

// Quality Settings 质量设置
Quality -> 创建Low/Medium/High三个质量级别

// Graphics Settings 图形设置
Graphics -> Scriptable Render Pipeline Settings
选择URP Asset (如果没有则创建)
```

### 3. 安装必要插件
```bash
# 在Unity中打开Package Manager (Window -> Package Manager)

# 必装插件：
1. 2D Animation - 2D骨骼动画
2. 2D Pixel Perfect - 像素完美渲染
3. 2D PSD Importer - Photoshop文件导入
4. Cinemachine - 摄像机控制
5. Universal RP - 通用渲染管线

# 推荐插件：
6. Visual Scripting - 可视化脚本（新手友好）
7. Unity Analytics - 数据分析
8. Addressables - 资源管理
```

### 4. 项目结构导入
1. 将已创建的文件夹结构复制到Unity项目
2. 在Unity中刷新项目 (Ctrl+R)
3. 确保所有文件夹在Project窗口中显示

## 🔧 开发工具配置

### Visual Studio 配置
```csharp
// 1. 安装Unity扩展
// Extensions -> Manage Extensions
// 搜索"Unity" -> 安装"Visual Studio Tools for Unity"

// 2. 设置代码格式
// Tools -> Options -> Text Editor -> C# -> Code Style
// 启用EditorConfig支持

// 3. 调试配置
// Debug -> Attach to Unity
// 或使用Unity编辑器内的调试功能
```

### Unity编辑器配置
```csharp
// 1. 界面布局
// Window -> Layouts -> 2 by 3 (推荐新手)
// 或自定义布局

// 2. 编辑器设置
// Edit -> Preferences
// - External Tools -> External Script Editor: Visual Studio
// - Colors -> 选择喜欢的主题

// 3. 项目设置
// Edit -> Project Settings
// - Editor -> Version Control: Visible Meta Files
// - Editor -> Asset Serialization: Force Text
```

## 📱 移动端测试环境

### Android测试
```bash
# 1. 启用开发者选项
# 设置 -> 关于手机 -> 连续点击版本号7次

# 2. 启用USB调试
# 设置 -> 开发者选项 -> USB调试

# 3. 连接设备测试
# File -> Build Settings -> Android
# Build and Run (连接手机时)
```

### iOS测试 (需要Mac)
```bash
# 1. Xcode安装 (仅Mac)
# 2. Apple Developer账号
# 3. iOS设备配置描述文件
```

## ✅ 环境验证清单

### 基础环境
- [ ] Unity Hub已安装
- [ ] Unity 2022.3 LTS已安装
- [ ] Visual Studio 2022已安装并配置
- [ ] Git已安装并配置

### Unity项目
- [ ] 项目已创建 (ZhuaGui_Project)
- [ ] URP渲染管线已配置
- [ ] 必要插件已安装
- [ ] 项目文件夹结构已导入

### 移动端支持
- [ ] Android Build Support已安装
- [ ] Android设备已连接并可调试
- [ ] iOS Build Support已安装 (如需iOS支持)

### 开发工具
- [ ] Visual Studio Unity扩展已安装
- [ ] 代码调试功能正常
- [ ] Git版本控制可用

## 🚨 常见问题解决

### 1. Unity无法启动
```bash
# 解决方案：
# - 检查显卡驱动是否最新
# - 关闭杀毒软件重试
# - 以管理员身份运行
```

### 2. 编译错误
```bash
# 解决方案：
# - 清除Library文件夹重新导入
# - 检查C#脚本语法错误
# - 重启Unity编辑器
```

### 3. Android构建失败
```bash
# 解决方案：
# - 更新Android SDK
# - 检查JDK版本兼容性
# - 清除Build文件夹重新构建
```

---
完成环境设置后，您就可以开始开发抓鬼游戏了！🎮
