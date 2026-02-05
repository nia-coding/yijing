# 易经占卜游戏设计文档

## 一、项目概述

本项目是一个单 HTML 文件的易经占卜游戏，提供沉浸式的传统文化体验与现代手势交互。玩家通过摄像头手势模拟"摇卦"过程，依次生成六爻组成卦象，完成起卦后通过 AI 解读卦辞与爻辞。项目融合古典美学与 3D 视觉效果，让用户在互动中感受易经智慧。

## 二、目标与非目标

### 目标
- 单 HTML 文件即可运行，无需后端服务
- 完整实现六爻起卦流程，符合传统"金钱卦"规则
- 支持本卦与变卦的生成与展示
- 古典东方美学视觉风格（水墨、古纸、书法）
- 3D 铜钱翻转动画与爻线书写特效
- 摄像头手势控制：摇动起卦、张开手掌确认
- 集成 DeepSeek API 流式解读卦象
- 本地存储 API Key，保护用户隐私

### 非目标
- 复杂的排盘系统（如梅花易数、六爻纳甲）
- 多人互动或社交功能
- 后端服务部署
- 多语言支持（界面为简体中文）

## 三、用户体验与流程

### 状态流转
```
IDLE → INTRO → SHAKING(×6) → REVEALING → INTERPRETING
```

### 详细流程

1. **启动 [IDLE]**
   - 进入页面，古纸纹理背景 + 淡墨晕染动画
   - 用户允许摄像头权限
   - 提示"张开手掌，开启问卦之旅"
   - **张开五指保持 3 秒**启动游戏

2. **引导 [INTRO]**
   - 显示引导文字："心中默念所问之事，诚心方能感应天机"
   - 三枚铜钱从上方飘落至屏幕中央
   - 提示"握拳摇动，开始起卦"

3. **摇卦 [SHAKING]** (重复 6 次)
   - 用户**握拳并上下摇动**模拟摇铜钱
   - 检测到有效摇动后，触发铜钱翻转动画
   - 三枚铜钱落定，根据正反面计算爻值
   - 生成的爻以毛笔书写动画呈现，从下往上依次堆叠
   - 显示当前爻数（第一爻、第二爻...第六爻）
   - 每爻生成后短暂停顿，等待下一次摇动

4. **揭示 [REVEALING]**
   - 六爻完成，卦象整体呈现
   - 显示卦名、卦象符号
   - 若有变爻，同时显示变卦
   - 印章盖印动画 + 金光特效
   - 提示"张开手掌，聆听卦象解读"

5. **解读 [INTERPRETING]**
   - 用户**张开五指保持 2 秒**
   - 弹出模态框，流式展示 AI 解读
   - 解读内容包括：卦象概述、卦辞、变爻分析、综合建议

## 四、核心玩法规则

### 金钱卦法（三枚铜钱法）

传统金钱卦使用三枚铜钱，每次投掷记录正反面：
- **字面（有字）= 阳 = 3**
- **花面（无字）= 阴 = 2**

三枚铜钱之和决定爻的类型：

| 组合 | 数值 | 爻类型 | 符号 | 是否变爻 |
|------|------|--------|------|----------|
| 3字0花 | 9 | 老阳 | ⚊ → ⚋ | 是（阳变阴） |
| 2字1花 | 8 | 少阴 | ⚋ | 否 |
| 1字2花 | 7 | 少阳 | ⚊ | 否 |
| 0字3花 | 6 | 老阴 | ⚋ → ⚊ | 是（阴变阳） |

### 卦象生成

- 共投掷 6 次，生成 6 个爻
- 爻的顺序：**从下往上**（初爻 → 上爻）
- 下三爻组成**下卦（内卦）**
- 上三爻组成**上卦（外卦）**
- 上卦 + 下卦 = 六十四卦之一

### 变卦规则

- 若存在老阳（9）或老阴（6），则产生变卦
- 变卦：将所有变爻取反后得到的新卦
- 解读时需同时参考本卦与变卦

## 五、视觉与交互设计

### 视觉风格

| 元素 | 设计 |
|------|------|
| **背景** | 古宣纸纹理 + 淡墨晕染动态效果 |
| **配色** | 主色：墨黑、朱红、金色；辅色：米白、青灰 |
| **字体** | 标题：书法字体（ZCOOL XiaoWei）；正文：思源宋体 |
| **装饰** | 云纹、回纹边框、印章元素 |

### 核心动画

1. **铜钱翻转**
   - 3D rotateX 翻转动画
   - 随机旋转圈数 + 落地弹跳
   - 落定时轻微晃动 + 金属音效提示

2. **爻线书写**
   - SVG stroke-dashoffset 动画模拟毛笔书写
   - 阳爻：一条长横线
   - 阴爻：两条短横线，中间断开
   - 变爻：额外添加红色圆点标记

3. **卦象完成**
   - 整体卦象金光闪烁
   - 印章从上方落下，盖印效果
   - 卦名以书法动画呈现

4. **粒子特效**
   - 摇动时：金色光点围绕手部
   - 爻生成时：墨点飞溅效果
   - 卦象完成：祥云升腾

### 3D 效果

- 铜钱使用 CSS 3D transform
- perspective: 1000px 营造纵深感
- 铜钱正反面使用 backface-visibility 控制显示

### 响应式布局

| 屏幕 | 适配策略 |
|------|----------|
| 桌面 (>1024px) | 铜钱与卦象左右分布 |
| 平板 (768-1024px) | 垂直布局，铜钱在上 |
| 手机 (<768px) | 紧凑布局，缩小铜钱尺寸 |

## 六、技术方案

### 单 HTML 文件架构

所有 CSS 与 JS 内联，外部资源通过 CDN 加载：

```html
<!-- 手势识别 -->
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>

<!-- Markdown 渲染 -->
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

<!-- 中文字体 -->
<link href="https://fonts.googleapis.com/css2?family=ZCOOL+XiaoWei&family=Noto+Serif+SC&display=swap" rel="stylesheet">
```

### 核心模块划分

```
┌─────────────────────────────────────────────────────────┐
│                      index.html                          │
├─────────────────────────────────────────────────────────┤
│  1. 初始化模块     - MediaPipe 设置、资源预加载          │
│  2. 状态管理       - 状态机、游戏流程控制                │
│  3. 手势识别       - 握拳检测、摇动检测、张开手掌检测    │
│  4. 卦象引擎       - 爻生成、卦象计算、变卦推导          │
│  5. 渲染引擎       - 3D 动画、粒子系统、UI 更新          │
│  6. AI 服务        - DeepSeek API 调用、流式响应处理     │
└─────────────────────────────────────────────────────────┘
```

### 游戏循环

```javascript
function gameLoop() {
  updateHandTracking();      // 更新手势数据
  handleGestureByState();    // 根据状态处理手势
  updateAnimations();        // 更新动画
  renderParticles();         // 渲染粒子
  requestAnimationFrame(gameLoop);
}
```

## 七、数据结构设计

### 八卦基础数据

```javascript
const BAGUA = {
  '111': { name: '乾', nature: '天', symbol: '☰', element: '金' },
  '000': { name: '坤', nature: '地', symbol: '☷', element: '土' },
  '100': { name: '震', nature: '雷', symbol: '☳', element: '木' },
  '010': { name: '坎', nature: '水', symbol: '☵', element: '水' },
  '001': { name: '艮', nature: '山', symbol: '☶', element: '土' },
  '011': { name: '巽', nature: '风', symbol: '☴', element: '木' },
  '101': { name: '离', nature: '火', symbol: '☲', element: '火' },
  '110': { name: '兑', nature: '泽', symbol: '☱', element: '金' }
};
```

### 六十四卦数据

```javascript
const HEXAGRAMS = {
  '111111': {
    number: 1,
    name: '乾',
    title: '乾为天',
    judgment: '元亨利贞。',
    image: '天行健，君子以自强不息。',
    lines: [
      '初九：潜龙勿用。',
      '九二：见龙在田，利见大人。',
      '九三：君子终日乾乾，夕惕若厉，无咎。',
      '九四：或跃在渊，无咎。',
      '九五：飞龙在天，利见大人。',
      '上九：亢龙有悔。'
    ]
  },
  '000000': {
    number: 2,
    name: '坤',
    title: '坤为地',
    judgment: '元亨，利牝马之贞。',
    image: '地势坤，君子以厚德载物。',
    lines: [
      '初六：履霜，坚冰至。',
      '六二：直方大，不习无不利。',
      '六三：含章可贞，或从王事，无成有终。',
      '六四：括囊，无咎无誉。',
      '六五：黄裳，元吉。',
      '上六：龙战于野，其血玄黄。'
    ]
  },
  // ... 其余 62 卦
};
```

### 爻数据结构

```javascript
const YAO_TYPES = {
  6: { name: '老阴', symbol: '⚋', binary: 0, changes: true,  changeTo: 1 },
  7: { name: '少阳', symbol: '⚊', binary: 1, changes: false, changeTo: 1 },
  8: { name: '少阴', symbol: '⚋', binary: 0, changes: false, changeTo: 0 },
  9: { name: '老阳', symbol: '⚊', binary: 1, changes: true,  changeTo: 0 }
};
```

### 游戏状态

```javascript
const gameState = {
  currentState: 'IDLE',        // 当前状态
  yaoList: [],                 // 已生成的爻 [6,7,8,9,7,8]
  currentYaoIndex: 0,          // 当前爻索引 (0-5)
  hexagram: null,              // 本卦
  changedHexagram: null,       // 变卦
  changingLines: [],           // 变爻位置
  shakeProgress: 0,            // 摇动进度
  palmHoldProgress: 0,         // 张开手掌蓄力进度
  handLandmarks: null,         // 手部关键点
  prevHandLandmarks: null      // 上一帧手部关键点
};
```

## 八、手势识别

### 手势定义

#### 1. 握拳检测
```javascript
function isFist(landmarks) {
  // 计算四指指尖到手掌中心的平均距离
  const palmCenter = landmarks[9]; // 中指根部
  const fingertips = [8, 12, 16, 20]; // 四指指尖

  let avgDist = 0;
  fingertips.forEach(i => {
    avgDist += distance(landmarks[i], palmCenter);
  });
  avgDist /= 4;

  return avgDist < 0.15; // 阈值
}
```

#### 2. 摇动检测
```javascript
function isShaking(landmarks, prevLandmarks) {
  if (!prevLandmarks || !isFist(landmarks)) return false;

  const wrist = landmarks[0];
  const prevWrist = prevLandmarks[0];

  // Y轴位移检测
  const deltaY = Math.abs(wrist.y - prevWrist.y);

  // 需要足够的位移量
  return deltaY > 0.03;
}
```

#### 3. 张开手掌检测
```javascript
function isOpenPalm(landmarks) {
  const palmCenter = landmarks[9];
  const fingertips = [8, 12, 16, 20];

  let avgDist = 0;
  fingertips.forEach(i => {
    avgDist += distance(landmarks[i], palmCenter);
  });
  avgDist /= 4;

  return avgDist > 0.35; // 阈值
}
```

### 摇动计数机制

```javascript
let shakeCount = 0;
let lastShakeDirection = null; // 'up' | 'down'
let lastShakeTime = 0;

function handleShakeDetection(landmarks, prevLandmarks) {
  if (!isShaking(landmarks, prevLandmarks)) {
    // 超时重置
    if (Date.now() - lastShakeTime > 1000) {
      shakeCount = 0;
    }
    return;
  }

  const direction = landmarks[0].y < prevLandmarks[0].y ? 'up' : 'down';

  // 方向改变才计数（一上一下算一次）
  if (direction !== lastShakeDirection) {
    lastShakeDirection = direction;
    lastShakeTime = Date.now();

    if (direction === 'down') { // 完成一次完整摇动
      shakeCount++;
      spawnShakeParticles();

      if (shakeCount >= 3) { // 3次完整摇动生成一爻
        generateYao();
        shakeCount = 0;
      }
    }
  }
}
```

### 状态与手势映射

| 状态 | 响应手势 | 触发动作 |
|------|----------|----------|
| IDLE | 张开手掌 3秒 | 进入 INTRO |
| INTRO | 握拳 | 进入 SHAKING |
| SHAKING | 握拳摇动 | 生成爻 |
| REVEALING | 张开手掌 2秒 | 进入 INTERPRETING |
| INTERPRETING | 握拳 | 关闭解读，重新开始 |

## 九、AI 解读模块

### 触发条件
- 六爻全部生成
- 卦象揭示完成
- 用户张开手掌确认
- localStorage 中存在有效 API Key

### 系统提示词

```javascript
const SYSTEM_PROMPT = `你是一位精通周易的国学大师，学贯古今，既深谙易经原典，又能以现代视角阐释古老智慧。

你的解读风格：
- 语言典雅而不晦涩，融合文言韵味与白话表达
- 注重义理阐发，不流于迷信
- 结合现代生活场景，给出实用建议
- 态度温和中正，不危言耸听

请使用 Markdown 格式输出，结构清晰。`;
```

### 用户提示词模板

```javascript
function buildUserPrompt(hexagram, changedHexagram, changingLines) {
  let prompt = `请为我解读以下卦象：

## 所得卦象
- **本卦**：${hexagram.title}（第${hexagram.number}卦）
- **卦辞**：${hexagram.judgment}
- **大象**：${hexagram.image}
`;

  if (changedHexagram) {
    prompt += `
## 变卦信息
- **变卦**：${changedHexagram.title}
- **变爻位置**：${changingLines.map(i => `第${i+1}爻`).join('、')}
- **变爻爻辞**：
${changingLines.map(i => `  - ${hexagram.lines[i]}`).join('\n')}
`;
  }

  prompt += `
## 请解读
1. **卦象总论**：此卦的核心含义与象征
2. **卦辞详解**：卦辞的深层解读
${changedHexagram ? '3. **变爻分析**：变爻的特殊启示\n4. **变卦指引**：从本卦到变卦的演变含义' : ''}
5. **实践建议**：结合现代生活的具体指导`;

  return prompt;
}
```

### API 调用

```javascript
async function getAIInterpretation(hexagram, changedHexagram, changingLines) {
  const apiKey = localStorage.getItem('deepseek_token');
  if (!apiKey) {
    showFallbackInterpretation(hexagram);
    return;
  }

  const response = await fetch('https://api.deepseek.com/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      model: 'deepseek-chat',
      messages: [
        { role: 'system', content: SYSTEM_PROMPT },
        { role: 'user', content: buildUserPrompt(hexagram, changedHexagram, changingLines) }
      ],
      stream: true
    })
  });

  // 流式处理响应
  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    // 解析 SSE 数据并更新 UI
    processStreamChunk(chunk);
  }
}
```

## 十、安全与隐私

- **摄像头数据**：仅在浏览器本地处理，不上传任何服务器
- **API Key**：存储于 localStorage，直接请求 DeepSeek API
- **无后端**：纯前端应用，无中间服务器
- **无追踪**：不集成任何分析或追踪代码

## 十一、性能与兼容性

### 性能优化
- CSS transform 使用 GPU 加速
- 粒子数量限制（最多 50 个同屏）
- 图片资源预加载
- requestAnimationFrame 控制渲染频率

### 浏览器兼容
- Chrome 80+（推荐）
- Firefox 75+
- Safari 13+
- Edge 80+

### 设备要求
- 需要摄像头权限
- 建议光线充足的环境
- 最低分辨率：375px 宽度

## 十二、资源清单

### 必需资源

| 资源 | 说明 | 来源 |
|------|------|------|
| 铜钱正面图 | 有字面 | 自制或素材网站 |
| 铜钱背面图 | 花纹面 | 自制或素材网站 |
| 古纸背景 | 宣纸纹理 | 素材网站 |
| 印章图片 | 红色方印 | 自制 |

### 可选资源

| 资源 | 说明 |
|------|------|
| 铜钱碰撞音效 | 增强沉浸感 |
| 毛笔书写音效 | 爻线生成时播放 |
| 背景古琴音乐 | 氛围营造 |

## 十三、开发里程碑

### Phase 1: 基础框架
- [ ] HTML 结构搭建
- [ ] 基础样式（背景、字体、配色）
- [ ] 状态机实现
- [ ] MediaPipe 集成

### Phase 2: 核心交互
- [ ] 手势识别（握拳、摇动、张开）
- [ ] 摇卦流程实现
- [ ] 爻生成逻辑
- [ ] 卦象计算

### Phase 3: 视觉效果
- [ ] 铜钱 3D 翻转动画
- [ ] 爻线书写动画
- [ ] 粒子特效
- [ ] 印章盖印效��

### Phase 4: AI 集成
- [ ] DeepSeek API 对接
- [ ] 流式响应处理
- [ ] 解读 UI 设计
- [ ] 降级方案（无 API 时显示原文）

### Phase 5: 优化完善
- [ ] 响应式适配
- [ ] 性能优化
- [ ] 兼容性测试
- [ ] 用户体验打磨

## 十四、扩展可能

未来可考虑的功能扩展：
- **历史记录**：保存每次占卜结果
- **卦象图鉴**：浏览六十四卦详解
- **学习模式**：易经基础知识教学
- **分享功能**：生成卦象图片分享
- **语音播报**：AI 解读语音朗读
- **多种起卦法**：支持蓍草法、时间起卦等

---

*文档版本：1.0*
*最后更新：2026-02-05*
