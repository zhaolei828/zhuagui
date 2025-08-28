# σ₂: System Patterns
*v1.0 | Created: 2024-12-19 | Updated: 2024-12-19*
*Π: INITIALIZING | Ω: PLAN*

## 🏛️ Architecture Overview
**抓鬼游戏 - Unity 2D MVC架构**

采用模块化设计，核心系统松耦合，便于扩展和维护。每个系统负责特定功能，通过事件系统和管理器进行通信。

## 🔧 核心系统模块

### 🎮 游戏核心 (Game Core)
```
GameManager
├── SceneManager      - 场景管理和切换
├── PlayerManager     - 玩家数据和等级
├── UIManager         - 界面管理
└── AudioManager      - 音效和音乐
```

### 👻 鬼宠系统 (Ghost Pet System)
```
GhostPetModule
├── GhostPetData      - 鬼宠属性数据
├── GhostSpawner      - 鬼宠生成控制
├── GhostBehavior     - 鬼宠AI行为
└── GhostCollection   - 收集记录管理
```

### 🔧 工具系统 (Tool System)
```
ToolModule
├── ToolData          - 工具属性配置
├── ToolInventory     - 工具背包管理
├── CaptureLogic      - 捕获成功率计算
└── ToolEffects       - 工具特效表现
```

### 🗺️ 场景系统 (Scene System)
```
SceneModule
├── SceneData         - 场景配置信息
├── UnlockSystem      - 解锁条件检查
├── EnvironmentCtrl   - 环境交互控制
└── SceneTransition   - 场景切换效果
```

## 📐 Design Patterns

### 🎯 设计模式应用
- **单例模式** - GameManager, AudioManager等核心管理器
- **观察者模式** - 事件系统，UI更新响应
- **工厂模式** - 鬼宠生成，特效创建
- **状态机模式** - 游戏状态，鬼宠行为状态
- **对象池模式** - 鬼宠复用，特效粒子复用
- **策略模式** - 不同工具的捕获算法

### 🔄 数据驱动设计
- **ScriptableObject** - 游戏配置数据
- **JSON配置** - 数值平衡，本地化文本
- **资源热更新** - Addressables动态加载

## 🔄 Data Flow
```
用户输入 → UI交互 → 游戏逻辑 → 数据更新 → 视觉反馈
    ↓
本地存储 ← 数据持久化 ← 状态变更
```

### 🎮 核心游戏循环
1. **场景加载** → 显示场景和可用鬼宠
2. **选择工具** → 玩家从背包选择捕鬼工具  
3. **发现鬼宠** → 鬼宠随机出现在场景中
4. **捕获操作** → 玩家点击使用工具捕获
5. **结果计算** → 根据工具和鬼宠计算成功率
6. **反馈展示** → 播放动画和音效
7. **数据更新** → 更新收集进度和玩家等级

## 🏗️ Unity项目结构
```
ZhuaGui_Project/
├── Assets/
│   ├── Scripts/          # C#脚本代码
│   │   ├── Core/         # 核心管理器
│   │   ├── GhostPet/     # 鬼宠系统
│   │   ├── Tools/        # 工具系统
│   │   ├── Scenes/       # 场景相关
│   │   ├── UI/           # 用户界面
│   │   └── Utils/        # 工具类
│   ├── Art/              # 美术资源
│   │   ├── Characters/   # 角色和鬼宠
│   │   ├── Backgrounds/  # 背景场景
│   │   ├── Effects/      # 特效资源  
│   │   └── UI/           # UI图标
│   ├── Audio/            # 音频资源
│   │   ├── Music/        # 背景音乐
│   │   └── SFX/          # 音效
│   ├── Data/             # 配置数据
│   │   ├── GhostData/    # 鬼宠配置
│   │   ├── ToolData/     # 工具配置
│   │   └── SceneData/    # 场景配置
│   └── Scenes/           # Unity场景文件
└── memory-bank/          # 开发记录
```

## 🛡️ 代码保护区域

### 🔒 核心系统保护
```csharp
// PROTECTED - DO NOT MODIFY
// 核心游戏管理器，稳定后需要保护
public class GameManager : MonoBehaviour { }
// END-P - PROTECTED REGION END
```

### 🛡️ 配置数据保护  
```csharp
// GUARDED - ASK BEFORE MODIFYING
// 数据平衡配置，修改需谨慎
[CreateAssetMenu]
public class GhostPetData : ScriptableObject { }
// END-G - GUARDED REGION END
```

## 📦 模块组织原则

### 🎯 模块职责分离
- **数据层** - ScriptableObject配置，本地存储
- **逻辑层** - 游戏规则，状态管理  
- **表现层** - UI显示，动画特效
- **输入层** - 用户交互处理

### 🔄 模块通信
- **事件总线** - 跨模块消息传递
- **管理器模式** - 统一访问接口
- **依赖注入** - 减少硬编码依赖

### 📊 数据管理
- **配置分离** - 游戏数值独立配置
- **本地化支持** - 多语言文本管理
- **版本控制** - 数据版本兼容性

---
*Next: Technology selection and detailed architecture design*
