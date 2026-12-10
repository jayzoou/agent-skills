# Agent Skills

可独立安装的 Codex 技能，以及用真实文档检验技能表现的示例。

| 技能 | 类别 | 适用场景 | 安装 | 示例 |
| --- | --- | --- | --- | --- |
| [`web-doc-study`](skills/web-doc-study/SKILL.md) | 学习 | 把网页文章、官方指南、API 参考或教程整理成可复述、可验证的学习笔记 | `gh skill install jayzoou/agent-skills web-doc-study --agent codex --scope user` | [Datawhale「什么是 RAG」](examples/web-doc-study/rag.md) |
| [`web-doc-miner`](skills/web-doc-miner/SKILL.md) | 学习 | 把网页文章、本地文件或主题压缩成结构化学习报告，保存为 Markdown 文件并打开 | `gh skill install jayzoou/agent-skills web-doc-miner --agent codex --scope user` | - |

## 安装 `web-doc-study`

使用支持 `gh skill` 的 GitHub CLI。用户级安装可跨项目使用，团队也可把 `--scope user` 改成 `--scope project` 安装到当前项目。需复现首版时，将技能名写成 `web-doc-study@v0.1.0`。[GitHub CLI 安装命令](https://cli.github.com/manual/gh_skill_install)

```sh
gh skill install jayzoou/agent-skills web-doc-study --agent codex --scope user
```

也可以在 Codex 中发送下面的指令，从 `v0.1.0` 安装。

```text
$skill-installer install https://github.com/jayzoou/agent-skills/tree/v0.1.0/skills/web-doc-study
```

手动安装时，从 [v0.1.0 源码](https://github.com/jayzoou/agent-skills/tree/v0.1.0)复制整个 `skills/web-doc-study/` 目录到 `~/.agents/skills/`，或者复制到目标项目的 `.agents/skills/`。已有同名目录时，先核对其来源再决定是否更新。安装成功后，下一轮即可调用。技能未出现在选择器里时，重启 Codex。[Codex 技能存放位置](https://learn.chatgpt.com/docs/build-skills)

## 调用并验证

在 Codex 发送以下请求。笔记应概括 RAG，解释检索片段如何进入生成环节，给出原文章节链接和一个有验收标准的练习。

```text
$web-doc-study 帮我研读 Datawhale All-in-RAG 的「什么是 RAG」小节。
https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#一什么是-rag
用中文讲清检索和生成怎么衔接，给我一份简短学习笔记、一项能验证这点的练习，以及可核对的原文章节链接。
```

用 [RAG 示例](examples/web-doc-study/rag.md)对照输出，并验收只贴摘录和只要求翻译的情况。

仓库 `main` 提供更详细的文章研读流程。想精读博客、报道或论文时，可以这样调用，输出包括论证链、证据能支撑的范围、迁移练习和自测。[文章研读指南](skills/web-doc-study/references/article-review.md)

```text
$web-doc-study 帮我精读这篇文章 <URL 或正文>。梳理作者的主张和论证，指出最重要的证据能支持什么、哪些条件会改变结论。给我一份学习报告，最后用一个新情境和三道自测题检验理解。
```

原创内容按 [MIT](LICENSE) 授权。
