# Yi Jing Divination | 易经占卜

![License](https://img.shields.io/badge/license-MIT-blue.svg)

一个基于 Web 的沉浸式易经占卜体验，融合传统金钱卦法、MediaPipe 手势控制与 DeepSeek AI 解读。

## ✨ 特性

- **☰ 传统金钱卦法**：完整实现三枚铜钱起卦，支持本卦与变卦推演。
- **🎨 古典东方美学**：水墨晕染背景、书法字体、古纸纹理，沉浸式国风体验。
- **✋ 手势交互控制**：通过摄像头手势进行占卜，无需鼠标点击。
  - **张开手掌**：启动游戏 / 确认解读
  - **握拳摇动**：模拟摇铜钱，生成爻象
- **🪙 3D 铜钱动画**：CSS 3D 翻转效果，真实模拟铜钱落定。
- **📜 完整六十四卦**：包含所有卦辞与爻辞数据。
- **🤖 AI 智能解读**：集成 DeepSeek API，提供专业的卦象解读与人生建议。
- **🔒 隐私安全**：摄像头数据仅在本地处理，API Key 存储于本地。

## 🚀 快速开始

### 前置要求
- 现代浏览器（Chrome 80+, Firefox 75+, Safari 13+, Edge 80+）
- 摄像头权限（用于手势控制）
- [DeepSeek API Key](https://platform.deepseek.com/api_keys)（用于 AI 解读，可选）

### 运行方式

本项目为单文件 HTML 应用，无需构建流程。

1. **克隆项目**
   ```bash
   git clone https://github.com/nia-coding/yijing.git
   cd yijing
   ```

2. **启动**
   直接在浏览器中打开 `index.html` 文件即可。
   或使用本地服务器：
   ```bash
   python3 -m http.server 8000
   ```
   访问 `http://localhost:8000`。

## 🎮 操作指南

### 状态流程
```
IDLE → INTRO → SHAKING(×6) → REVEALING → INTERPRETING
```

### 详细步骤

1. **启动 [IDLE]**
   - 允许摄像头权限
   - 对着摄像头**张开五指并保持 3 秒**

2. **引导 [INTRO]**
   - 心中默念所问之事
   - **握拳**进入摇卦状态

3. **摇卦 [SHAKING]**（重复 6 次）
   - **握拳并上下摇动**模拟摇铜钱
   - 三枚铜钱翻转落定，生成一爻
   - 爻象从下往上依次堆叠（初爻 → 上爻）

4. **揭示 [REVEALING]**
   - 六爻完成，显示本卦与变卦
   - 印章盖印动画

5. **解读 [INTERPRETING]**
   - 自动弹出 AI 解读（需配置 API Key）
   - 无 API Key 时显示原始卦辞与爻辞

### 配置 API Key
点击右上角齿轮图标，输入您的 DeepSeek API Key 并保存。

## 📖 金钱卦法说明

使用三枚铜钱，每次投掷记录正反面：
- **字面（有字）= 阳 = 3**
- **花面（无字）= 阴 = 2**

| 组合 | 数值 | 爻类型 | 是否变爻 |
|------|------|--------|----------|
| 3字0花 | 9 | 老阳 ⚊ | 是（阳变阴） |
| 2字1花 | 8 | 少阴 ⚋ | 否 |
| 1字2花 | 7 | 少阳 ⚊ | 否 |
| 0字3花 | 6 | 老阴 ⚋ | 是（阴变阳） |

## 🛠 技术栈

- **手势识别**：MediaPipe Hands
- **AI 解读**：DeepSeek API
- **Markdown 渲染**：marked.js
- **字体**：ZCOOL XiaoWei（书法）、Noto Serif SC（正文）
- **动画**：CSS 3D Transform、SVG stroke-dashoffset

## 📁 项目结构

```
yijing/
├── index.html      # 主应用文件（单文件架构）
├── design.md       # 设计文档
├── README.md       # 项目说明
└── LICENSE         # MIT 许可证
```

## 📚 参考资料

- 《周易》原典
- 传统金钱卦法（三枚铜钱法）

## 🙏 致谢

本项目基于 [ricky-ai/tarot](https://gitee.com/ricky-ai/tarot) 开源项目开发，感谢原作者的贡献。

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。
您可以免费使用、修改和分发本项目，但请保留原始版权声明。
