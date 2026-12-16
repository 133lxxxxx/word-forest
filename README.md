# 词语森林 · 每日闯关

一个零依赖的单页英语单词闯关小应用：每天一点点，词汇大冒险。闯关失败没有惩罚，从当前关卡重新开始就好。

## 词库（可选，三个词库独立记录进度）

| 词库 | 规模 | 说明 |
| --- | --- | --- |
| 英语B级 | 约 3900 词 | 高等学校英语应用能力考试（PRETCO）B 级词汇 |
| 高中3500词 | 约 3700 词 | 高中英语 3500 词表 |
| 大学英语四六级 | 约 4800 词 | 大学英语四级 + 六级词汇 |

词库数据在单独的 `words.js` 文件里，与页面逻辑分离，方便随时替换、扩充。每个词库独立保存闯关天数、学习状态与错题本，切换词库互不影响。

## 记忆与复习频率

每个词按下面的记忆曲线安排复习：

1. **新词当天复习** —— 新学的词会在当天的「今日复习」关里再过一遍。
2. **答错第二天强制回顾** —— 答错的词进入错题本，第二天强制复习。
3. **答对三天后回顾一次** —— 答对的词三天后复习一次；复习再答对即标记为「已掌握」。

一条词的生命周期：`新词 → 当天复习 → 答对 → 三天后复习 → 答对 → 已掌握`；中途答错就回到「第二天强制回顾」，重新来过。

## 功能

- **单词卡速记 / 看词义补全** —— 每天 10 个新词，看词选义 + 听发音补全拼写
- **今日复习** —— 按记忆曲线自动收集今天到期的词（含当天新词、昨天答错词、三天前答对词）
- **语法小课堂 + 语法练习** —— 每天自动换题，错题优先、语法点轮换，不再重复同一批
- **进度可视化** —— 连续打卡天数、已掌握词数、今日正确率，一目了然
- **错题本** —— 按天数分类（今天 / 昨天 / N 天前）；点击单词可听发音；支持「移除已掌握词」和「一键清空（需确认）」
- **默写框** —— 已关闭自动大写、自动纠错（`autocapitalize="none" autocorrect="off" spellcheck="false"`）
- **血条 + 分数 + 撒花** —— 3 颗爱心，答对 +2 分、答错 −4 分，满分 100
- **存档** —— 导出 / 导入 JSON，换设备或换浏览器可搬运进度；也可一键重置
- 进度用 `localStorage` 保存在本地，不需要账号、没有后端

## 运行

没有任何依赖和构建步骤，直接打开 `index.html` 就行（`words.js`、`grammar.js` 需要和它放在同一个文件夹）：

```bash
start index.html            # Windows
python -m http.server 8000  # 或者起个本地服务器，访问 http://localhost:8000
```

## 技术说明

- 页面逻辑在 `index.html`（HTML + 内联 CSS + 内联 JS），词库在 `words.js`，语法题在 `grammar.js`（本地）与 `grammar-cloud.json`（云端自动同步），另有一组静态音频和表情图，零构建。
- 状态键：`localStorage["wordForest"]`，结构（v3）：
  `{v:3, bank, days, stats, hearts, points, score, banks:{ [词库]: {day, stage, dayDone, words, wrong, newQueue, newQueueDay} }, grammar:{done,wrong,pointCorrect,recentPoints,prevDaily,daily,dailyDay}, customGrammar:[], cloudGrammar:[]}`
- 每个词的状态：`{status: new|learning|review|mastered, due, right, wrong, first, last}`，`due` 为到期日期（`YYYY-MM-DD`）。
- 兼容旧版 v2 存档：导入或升级时会自动把旧的 `day / days / cards / wrong` 迁移到新结构，不丢打卡记录与错题。
- 响应式，窄屏（≤760px）为单列布局；弹窗最高 86vh，内容超出可滚动。

## 目录

```
index.html        # 页面与全部逻辑
words.js          # 三个词库（与逻辑分离）
grammar.js        # 语法基础题库（JSON 数组，可编辑扩充）
grammar-cloud.json# 云端语法题库（打开页面自动拉取合并）
README.md
audio/*.mp3       # 单词发音（50 个）+ 语法题朗读（gq{n}_opts / gq{n}_ans，语法题现在默认走语音合成）
img/wrong*.webp   # 答错时随机弹的表情（5 张）
img/right*.webp   # 答对时随机弹的表情（4 张）
```

## 发音

按三级顺序尝试，优先保证安卓浏览器也能出声：

1. **本地音频** —— 项目自带的 50 个单词优先播放 `audio/<单词>.mp3`（离线可用）；
2. **浏览器语音合成** —— 其余单词走 `speechSynthesis`，会轮询等待 `voices` 加载、在首次用户交互时解锁，并监听 `onstart/onerror`；
3. **在线兜底** —— 语音合成不可用、报错或 1.3 秒内没开始播放时，自动改用在线 TTS（单词优先有道 `dict.youdao.com/dictvoice`，句子优先百度 `fanyi.baidu.com/gettts`；两者都会再尝试 Google 翻译 TTS 兜底）。

> 页面 `<head>` 已加 `<meta name="referrer" content="no-referrer">`：百度/Google 的在线 TTS 在收到非本站 Referer 时会拒绝返回音频，这正是语法题句子发音失败的原因；去掉 Referer 后即可正常播放。

每次点击会作废上一次的播放任务（防连点串音）。若三级都失败，会提示检查网络后再点一次。

## 语法题库（每天自动换题、不再重复）

语法题存在独立的 `grammar.js`（本地基础题库）里，页面会自动按「错题优先 → 新题其次 → 语法点轮换」抽取每天的题目，不再每天重复同一批题。**每次打开页面还会自动从云端 `grammar-cloud.json` 拉取新题并合并**，无需手动导入；断网时使用本地基础题库 + 上次同步的缓存。

### 抽取规则

1. **优先抽错题** —— 答错的题第二天优先再次出现；
2. **其次抽没做过的新题**；
3. **每天覆盖 2~3 个不同语法点**（最多 3 个，避免单点刷屏）；
4. **同一语法点尽量不连续两天重复**；
5. **某语法点连续答对 3 次以上** → 降低该点出现频率。

学习进度（做过的题 / 错题 / 每个语法点的连续答对次数 / 最近出现的语法点）都记在 `localStorage["wordForest"].grammar` 里。

### 语法题 JSON 导入格式

每道题一个对象，字段如下（`answer` 是正确选项的**下标**，从 0 开始）：

```json
{
  "id": "past-simple-7",
  "grammarPoint": "一般过去时",
  "difficulty": 1,
  "question": "She ___ a letter to me last week.",
  "options": ["writes", "wrote"],
  "answer": 1,
  "analysis": "last week 是过去时间，用一般过去时；write 的过去式是 wrote。",
  "answerText": "She wrote a letter to me last week."
}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 全局唯一，用于去重与记录进度 |
| `grammarPoint` | string | 是 | 语法点名称（用于轮换与掌握统计） |
| `difficulty` | number | 否 | 1 易 / 2 中 / 3 难，默认 1 |
| `question` | string | 是 | 题干（可含 `___` 填空） |
| `options` | string[] | 是 | 至少 2 个选项 |
| `answer` | number | 是 | 正确选项下标（0 起） |
| `analysis` | string | 是 | 解析，答对后展示 |
| `answerText` | string | 否 | 完整正确句，用于朗读（缺省用 `options[answer]`） |

补题方式：

- **云端自动更新（推荐）**：编辑仓库根目录的 `grammar-cloud.json`（就是上面这种 JSON 数组），提交推送到 GitHub 后，用户下次打开页面会自动拉到新题；页面「语法小课堂」里也有 **云端同步语法题** 按钮可手动立即拉取。云端地址在 `index.html` 的 `GRAMMAR_CLOUD_URLS` 里（GitHub raw 为主，jsDelivr 兜底）。
- **本地导入**：页面「语法小课堂」里点 **本地导入 JSON**（追加到本地存档，按 `id` 去重）。
- **改基础题库**：直接编辑 `grammar.js`（把新题追加进数组）。
- 点 **导出 JSON** 可拿到当前合并后的题库做模板。

云端题库只会追加新 `id`，不会覆盖 `grammar.js` 里的基础题；同步到新题后当天的每日题目会自动重新抽取。

### 当前语法点缺口

本地基础题库 4 个语法点、24 题；云端 `grammar-cloud.json` 已补充 6 个语法点、12 题（过去进行时 / 情态动词 / 被动语态 / 定语从句 / 时间状语从句 / 比较级与最高级）。以下高频考点还缺题，建议按上面的格式补：

- 宾语从句 / 名词性从句
- 条件状语从句（if / unless）
- 原因状语从句（because / since / as）
- 主谓一致
- 非谓语动词（to do / doing / done）
- 虚拟语气（if 条件句）
- 介词与固定搭配

## 数据来源与许可

- 高中3500词、大学英语四六级：来自 [KyleBing/english-vocabulary](https://github.com/KyleBing/english-vocabulary)（BSD 3-Clause License，Copyright (c) 2022-2026, KyleBing）。
- 英语B级：来自 [jytsdsg/blevel](https://github.com/jytsdsg/blevel)（PRETCO-B 单词本），并保留了项目原有的 50 个带发音词。
- 音标与释义均已清洗整理；音频为项目自带。

仅供学习使用。
