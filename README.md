# 词语森林 · 每日闯关

一个单文件的英语单词闯关小应用：每天一点点，词汇大冒险。闯关失败没有惩罚，从当前关卡重新开始就好。

## 功能

- **单词卡速记** —— 每词答对 5 次才算掌握，答错重新累计
- **看词义补全单词** —— 根据中文提示拼写
- **语法小课堂** —— 一般现在时 / 现在进行时讲解
- **语法练习** —— 选择题巩固
- **每日打卡** —— 连续天数、本周进度环形图
- **发音** —— 调用浏览器 SpeechSynthesis 朗读英文单词
- 进度用 `localStorage` 保存在本地，不需要账号、没有后端

## 运行

没有任何依赖和构建步骤，直接打开 `index.html` 就行：

```bash
# 随便哪种都可以
start index.html            # Windows
python -m http.server 8000  # 或者起个本地服务器，访问 http://localhost:8000
```

## 技术说明

- 单文件：HTML + 内联 CSS + 内联 JS，零依赖
- 字体走 Google Fonts（DM Sans / Noto Sans SC），离线时回退到系统字体
- 状态键：`localStorage["wordForest"]`（`level` / `done` / `counts` / `date`）
- 响应式，窄屏（≤760px）为单列布局

## 目录

```
index.html        # 页面与全部逻辑
audio/*.mp3       # 每个单词一段发音（en-US 神经语音）
```

## 发音

优先播放 `audio/<单词>.mp3`，任何浏览器都能放。若该单词没有对应音频，退回浏览器 `speechSynthesis` 朗读；两者都不可用时会在卡片下方给出提示。

新增单词时，把音频放进 `audio/` 并按单词命名即可：

```bash
python -m edge_tts --voice en-US-AriaNeural --rate=-10% --text "word." --write-media audio/word.mp3
```

## 许可

仅供学习使用。
