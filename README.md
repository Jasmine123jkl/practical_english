# Practical English

Practical English 是一套面向中文学习者的英语词汇精学技能。把手写词表、遗忘词清单或文档里的高亮词交给它，就可以从熟悉的词和用法出发，学会新词的发音、搭配和选词边界。

- **熟词带新词**　从 *available* 引入 *avail*，把常用结构 *be available*、*to no avail* 和 *avail yourself of* 分清。
- **同一场景里选词**　先讲共有的意思，再用成对例句看换词后语气、对象或句式如何变化。
- **顺着词族学**　把有用的名词、动词和形容词各自讲清，提供英式音标、常见搭配和双语例句。
- **原文和复习各有入口**　有原句时讲文中义。看到“这些词忘了”时，先用回忆题，再给对照和答案。

## 安装到 Codex

克隆仓库，将其中的 `practical-english` 目录复制到个人技能目录 `~/.agents/skills/`，或放入项目的 `.agents/skills/`。保持技能目录名和内部结构。如果列表里未立即出现，可以重启 Codex。 [Codex 技能文档](https://developers.openai.com/codex/skills/)

```sh
git clone https://github.com/Jasmine123jkl/practical_english.git
mkdir -p ~/.agents/skills
cp -R practical_english/practical-english ~/.agents/skills/
```

## 用法

- 上传词表后说“用 `$practical-english` 精学这些词。给英式音标，每组用同一个场景比较近义词。”
- 上传文档后说“用 `$practical-english` 整理正文的黄标词，加上原句和文中意。”
- 复习时说“用 `$practical-english` 让我先回忆这组词，答案放到最后。”
- 要文件时指定“可编辑 A4 Word”或“A4 PDF 打印稿和可编辑 Word”。PDF 按需导出。

技能入口见 [SKILL.md](practical-english/SKILL.md)，完整教学案例见 [词条示例](practical-english/references/word-study.md)。技能使用 [Agent Skills 格式](https://agentskills.io/specification)。
