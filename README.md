# 词语森林 · 每日闯关

一个单文件的英语单词闯关小应用：每天一点点，词汇大冒险。闯关失败没有惩罚，从当前关卡重新开始就好。

## 功能

- **单词卡速记** —— 每词答对 3 次才算掌握（共 30 题）
- **看词义补全单词** —— 听发音、补全拼写（随机挖空；答错两次给音标）
- **语法小课堂** —— 一般现在时 / 现在进行时，6 个例句 + 标志词对照
- **语法练习** —— 6 道题，逐题推进、答错给提示、每题带解析，可听选项和答案句
- **复习关卡** —— 错过的词重复 5 次，答对过的词重复 3 次
- **错题本** —— 每个错词显示音标、释义，点一下可听发音；错超过 3 次标红
- **次日强制复习** —— 点"进入下一天"后，如果错题本非空，会先插入一关"错题强制复习"
- **血条** —— 3 颗爱心，答错扣一颗并震动；答对回一颗，最多回满；扣光本关从头再来
- **积分与跳关** —— 答对 +1 分，累计 10 分弹出"要不要跳过本关"（跳过会放弃本关剩余内容）
- **存档** —— 导出 / 导入 JSON，换设备或换浏览器可搬运进度；也可一键重置
- **5 天 × 10 词**，每天一组新词，全部取自高中 3500 词表
- 进度用 `localStorage` 保存在本地，不需要账号、没有后端

## 运行

没有任何依赖和构建步骤，直接打开 `index.html` 就行：

```bash
start index.html            # Windows
python -m http.server 8000  # 或者起个本地服务器，访问 http://localhost:8000
```

## 技术说明

- 单文件（HTML + 内联 CSS + 内联 JS）+ 一组静态音频，零依赖、零构建
- 词库内联在脚本里：`DAYS` 是 5 组、每组 10 个 `{w, p, m}`
- 状态键：`localStorage["wordForest"]`，结构
  `{v:2, day, stage, hearts, points, cards, wrong, days, dayDone, force}`
- 响应式，窄屏（≤760px）为单列布局；弹窗最高 86vh，内容超出可滚动

## 目录

```
index.html        # 页面与全部逻辑
audio/*.mp3       # 单词发音（50 个）+ 语法题朗读（gq{n}_opts / gq{n}_ans）
img/wrong*.webp   # 答错时随机弹的表情（5 张）
img/right*.webp   # 答对时随机弹的表情（4 张）
```

## 发音

优先播放 `audio/<单词>.mp3`，任何浏览器都能放。没有音频时退回浏览器 `speechSynthesis`；两者都不可用时在卡片下方给出提示。

新增单词时要补音频并按单词命名：

```bash
python -m edge_tts --voice en-US-AriaNeural --rate=-10% --text "word." --write-media audio/word.mp3
```

语法题的两段音频：`audio/gq{n}_opts.mp3`（读两个选项）、`audio/gq{n}_ans.mp3`（读正确句子）。

## 数据来源

词表（判断"这些词是否属于高中 3500"）参考自
[KyleBing/english-vocabulary](https://github.com/KyleBing/english-vocabulary)
（BSD 3-Clause License, Copyright (c) 2022-2026, KyleBing）。
释义与音标为本项目自行校订。

## 许可

仅供学习使用。
