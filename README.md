# 四级每日打卡 · 艾宾浩斯记忆页面

纯静态单文件学习页面（HTML + CSS + 原生 JS，无构建、无后端），手机浏览器直接打开，也可部署到 GitHub Pages。

## 功能

- **四类题型**
  - `choice` 选择问答：短语、同义替换、语法、写作衔接
  - `cloze` 单词填空：句子挖空选词
  - `dictation` 单词默写：看中文拼英文，忽略大小写与标点，支持发音朗读
  - `translate` 句型翻译默写：汉译英，按关键词命中率判定（≥80% 通过）
- **每日 30 题**（可在设置里调整）：先排到期复习题，再补新题。
- **艾宾浩斯间隔重复**：答对后按 `1 → 2 → 4 → 7 → 15 天` 间隔再次出现；答错回到第 1 天，次日重练。
- **错题自动同步到独立 GitHub 仓库**：答错即写入错题仓库的 JSON 文件；离线时先存在本地队列，联网后一键/下次自动补齐。
- **本地留存**：学习进度、连续打卡、错题队列、GitHub 配置都存在浏览器 localStorage，刷新不丢当天会话。

## 目录

```
new-chat/
├── index.html   # 全部页面、样式、题库与逻辑（自包含，139 题）
├── push.js      # 本地一键推送 index.html 到主页仓库（REST，免 git / 免浏览器登录）
├── gh-token.txt # 本地存放推送用 PAT（自行创建，勿提交）
└── README.md
```

题库分布：选择问答 34 · 单词填空 20 · 单词默写 60 · 翻译默写 25。

## 本地使用

直接双击 `index.html` 用浏览器打开即可，手机与电脑均可。

## 部署到 GitHub Pages（手机链接访问）

1. 主页仓库 `xiaoweng-beikao`，`index.html` 位于仓库根目录。
2. 本地一键推送：把 PAT 写入 `gh-token.txt`（仅 `Contents` 读写权限），运行 `node push.js`；脚本会自动取 sha、提交并校验远程文件大小与本地一致。
3. 仓库 **Settings → Pages**，分支选 `main`、目录选 `/ (root)`，保存后得到 `https://<用户名>.github.io/xiaoweng-beikao/` 链接，手机浏览器打开即可。

## 错题仓库配置（页面内完成）

1. 独立错题仓库 `xiaoweng-wrongbook`，错题写入其中的 `wrong-book.json`。
2. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens**，仅给该错题仓库 `Contents` 读写权限，生成 Token。
3. 打开页面 → **设置**，填写：
   - 仓库所有者（用户名）
   - 错题仓库名
   - 分支（默认 `main`）
   - 错题文件路径（默认 `wrong-book.json`）
   - Token
4. 保存后点“测试连接并同步一次”。之后每答错一题，页面通过 GitHub REST API 把记录追加到该 JSON。

> 安全说明：Token 只保存在你当前浏览器的 localStorage 中，不写进页面代码；页面是静态站点，不要把 Token 提交进仓库。

## 扩充题库

打开 `index.html`，找到顶部 `const BANK = [...]`，按现有条目格式追加即可：

```js
{id:'w33', type:'dictation', pos:'n.', prompt:'示例中文', answer:'example', alt:[''], example:'例句', note:'解析'},
{id:'t13', type:'translate', topic:'话题', zh:'中文句子', en:'English reference.', keywords:['english','reference'], note:'解析'}
```

- `choice / cloze`：`options` 数组 + `answer`（正确项下标）
- `dictation`：`answer` 标准答案，`alt` 可接受的拼写变体
- `translate`：`keywords` 判分关键词，`en` 参考译文

## 复习节奏说明

| 级别 | 答对后间隔 | 含义 |
| --- | --- | --- |
| 0 | 次日 | 新学 / 答错后重新开始 |
| 1 | 1 天 | 第一次复习 |
| 2 | 2 天 | 第二次复习 |
| 3 | 4 天 | 第三次复习 |
| 4 | 7 天 | 第四次复习 |
| 5 | 15 天 | 第五次复习，标记为已掌握 |

## 首批素材来源

依据公开的四级题型分值、高频词、短语、写作衔接与翻译话题整理（听力 35%、阅读 35%、写作 15%、翻译 15%；选词填空分值最低建议后置；翻译常考传统文化、城乡发展、历史人文）。
