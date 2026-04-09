# 英语学习应用开发者手册

## 项目概述

基于 HTML/CSS/JavaScript 的单词拼写记忆训练应用，支持词库管理、拼写练习、OCR 识别和句子生成功能。

---

## 一、现有功能模块（保持不变）

### 1.1 词库选择界面 (Lobby)
- 显示多个词库卡片
- 每个卡片展示词库名称和单词数量
- 点击卡片进入练习模式

### 1.2 单词拼写练习 (Practice)
- **单词展示**：显示英文单词、例句、中文释义
- **输入检测**：实时检测拼写正确性
- **语音朗读**：使用 Web Speech API 朗读单词和例句
- **进度追踪**：显示当前进度、计时器、进度条
- **控制按钮**：上一个、朗读、跳过、快速模式

### 1.3 练习总结 (Summary)
- 显示用时、正确率、词/分钟、错误数
- 错词列表展示
- 支持"只练错词"重试

### 1.4 历史记录 (History)
- localStorage 存储练习记录
- 显示日期、词库、词数、用时、正确率

---

## 二、新增功能模块

### 2.1 OCR 图片识别模块

#### 功能描述
上传图片，识别其中的英语单词，自动添加到词库供练习使用。

#### 界面设计
- **调试窗口**：可折叠/展开的侧边栏或弹窗
- **上传区域**：支持拖拽上传或点击选择图片
- **预览区域**：显示上传的图片
- **识别结果**：展示识别出的单词列表，可编辑删除
- **确认按钮**：将单词添加到自定义词库

#### 技术方案
```
OCR 服务选项：
├── Tesseract.js（本地识别，无需 API）
├── 百度 OCR API
├── 腾讯云 OCR
└── Google Cloud Vision API
```

#### 数据流程
```
上传图片 → OCR识别 → 提取单词 → 去重过滤 → 用户确认 → 添加到词库
```

#### 单词数据结构
```javascript
{
  en: "example",           // 英文单词
  cn: "例子 / 榜样",       // 中文释义（需翻译API或手动输入）
  sentences: [             // 例句
    "This is an example.",
    "She set a good example."
  ]
}
```

#### 关键功能点
- 单词去重：检查词库中是否已存在
- 单词清洗：过滤非单词字符、短词（<2字符）
- 释义获取：可选集成翻译 API 或手动输入
- 持久化存储：localStorage 或导出为 JS 文件

---

### 2.2 句子生成模块

#### 功能描述
基于新添加的单词生成简单英语短句，支持朗读练习。

#### 生成规则
- 每个句子包含 **一个** 新单词
- 句子长度适中，朗读时间约 **15秒**
- 其他单词尽量使用简单词汇
- 每个新单词生成 **多个句子**（建议 3-5 句）

#### 播放模式
| 模式 | 说明 |
|------|------|
| 顺序读 | 按顺序播放所有句子，播完停止 |
| 单句循环 | 重复播放当前句子，手动切换 |

#### 界面设计
- **句子显示区**：当前句子、对应新单词高亮
- **播放控制**：播放/暂停、上一句、下一句
- **模式切换**：顺序/循环模式按钮
- **进度显示**：当前句/总句数

#### 技术方案
```
句子生成选项：
├── 本地模板（预设句型填空）
├── 调用 AI API（如 Claude API）
└── 混合方案（模板 + AI 润色）
```

#### 句子模板示例
```javascript
const templates = [
  "I use {word} every day.",
  "This is a {word}.",
  "She likes {word} very much.",
  "The {word} is very useful.",
  "Can you tell me about {word}?"
];
```

---

## 三、文件结构

```
english325/
├── index.html              # 主入口文件
├── word-typing.html        # 单词拼写练习（现有）
├── ocr-module.html         # OCR识别模块（新增）
├── sentence-module.html    # 句子生成模块（新增）
├── css/
│   └── style.css           # 公共样式
├── js/
│   ├── word-banks.js       # 词库数据
│   ├── ocr.js              # OCR识别逻辑
│   └── sentence.js         # 句子生成逻辑
└── DEVELOPER_MANUAL.md     # 本文档
```

---

## 四、开发计划

### Phase 1: OCR 模块
1. 创建 OCR 调试窗口界面
2. 集成 Tesseract.js 或第三方 OCR API
3. 实现图片上传和单词提取
4. 添加单词确认和词库导入功能

### Phase 2: 句子生成模块
1. 设计句子生成界面
2. 实现句子模板系统或 API 集成
3. 开发播放控制功能
4. 实现顺序/循环模式

### Phase 3: 整合优化
1. 统一界面风格
2. 数据持久化优化
3. 性能优化和测试

---

## 五、技术栈

| 类别 | 技术 |
|------|------|
| 前端框架 | 原生 HTML/CSS/JavaScript |
| 语音合成 | Web Speech API |
| OCR 识别 | Tesseract.js / 第三方 API |
| 翻译服务 | 可选：百度翻译 API |
| 句子生成 | 模板引擎 / AI API |
| 数据存储 | localStorage |

---

## 六、数据格式

### 词库格式
```javascript
const WORD_BANKS = [
  {
    id: 'bank_custom',
    name: '自定义词库',
    words: [
      {
        en: "word",
        cn: "单词",
        sentences: ["This is a word.", "Learn new words."]
      }
    ]
  }
];
```

### OCR 识别结果格式
```javascript
{
  originalText: "...",      // 原始识别文本
  words: ["word1", "word2"], // 提取的单词列表
  timestamp: 1234567890      // 识别时间
}
```

### 句子数据格式
```javascript
{
  word: "example",          // 对应新单词
  sentence: "This is an example.",
  audioUrl: null,           // 可选：预生成的音频URL
  duration: 15              // 预估时长（秒）
}
```

---

## 七、已确认技术方案

| 选项 | 决定 |
|------|------|
| OCR 服务 | Tesseract.js（本地识别，免费离线） |
| 句子生成 | AI API（如 Claude API） |
| 单词释义 | 手动输入（暂不集成翻译API） |
| 数据存储 | localStorage + 支持导出 |

### 句子生成规则
- 每个句子包含 **一个** 新单词
- 其他词汇尽量简单
- 单句不超过 **10 个单词**
- 每个新单词生成多个句子（3-5 句）

### AI API 配置
```javascript
const API_CONFIG = {
  url: 'https://api.deepseek.com/v1/chat/completions',
  apiKey: 'sk-34f099774144459da2b07baa2f859d69',
  model: 'deepseek-chat'
};
```

---

*文档版本: v1.1*
*最后更新: 2026-03-25*