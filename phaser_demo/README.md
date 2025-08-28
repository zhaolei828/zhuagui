# 🎮 抓鬼游戏 Phaser.js Demo

这是一个使用 Phaser.js 开发的简单抓鬼游戏原型演示。

## 🎯 功能特性

- ✅ 鬼宠随机生成和消失
- ✅ 4种不同成功率的捕鬼工具
- ✅ 点击捕获机制
- ✅ 分数系统
- ✅ 简单的成功/失败反馈

## 🚀 运行方法

### 方法1: 直接打开 (推荐)
```
双击 index.html 文件
浏览器会自动打开游戏
```

### 方法2: 本地服务器
```bash
# 使用Python (如果已安装)
python -m http.server 8000

# 然后访问: http://localhost:8000
```

### 方法3: 在线预览
将文件上传到任何静态网站托管服务：
- GitHub Pages
- Netlify
- Vercel

## 🎮 游戏玩法

1. **观察**: 红色方块代表鬼宠，会随机出现
2. **选择工具**: 点击"切换工具"按钮选择捕鬼工具
3. **捕获**: 点击鬼宠尝试捕获
4. **成功率**: 不同工具有不同的成功率
   - 符纸: 30%
   - 桃木剑: 50%
   - 八卦镜: 70%
   - 封魂瓶: 90%

## 💻 技术栈

- **HTML5**: 游戏容器和界面
- **Phaser.js 3.70**: 游戏引擎
- **JavaScript**: 游戏逻辑
- **CSS3**: 样式美化

## 🔧 代码结构

```
phaser_demo/
├── index.html          # 主游戏文件
└── README.md          # 说明文档
```

## 🎨 可扩展功能

基于这个原型，您可以继续添加：

### 简单扩展
- 真实的鬼宠图片和动画
- 背景音乐和音效
- 更多场景和鬼宠类型
- 保存/加载游戏进度

### 高级扩展
- 鬼宠AI行为
- 粒子特效系统
- 关卡和解锁系统
- 多人在线功能

## 📚 学习资源

如果您想深入学习 Phaser.js:

- 📖 [Phaser 3 官方文档](https://photonstorm.github.io/phaser3-docs/)
- 🎥 [Phaser 3 中文教程](https://www.bilibili.com/video/BV1sJ411N7cT/)
- 🎮 [官方示例](https://phaser.io/examples)
- 💬 [中文社区](https://www.phaser-china.com/)

## 🌐 部署到网络

### GitHub Pages 部署
1. 将代码上传到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
3. 访问 `https://用户名.github.io/仓库名`

### Netlify 部署
1. 将文件夹拖拽到 Netlify
2. 获得自动生成的域名
3. 可以自定义域名

---

这个Demo展示了H5游戏开发的基础概念，您可以基于此继续完善您的抓鬼游戏！🎮👻
