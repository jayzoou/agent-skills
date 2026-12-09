# 用 `web-doc-study` 研读「什么是 RAG」

材料是 Datawhale *All-in-RAG*《RAG 简介》的第一小节，覆盖核心定义、技术原理和技术演进分类。网页随 `main` 更新。[Datawhale 原文](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#一什么是-rag)

## 可复现请求

安装完成后，在 Codex 开一轮对话并发送这段请求。

```text
$web-doc-study 帮我研读 Datawhale All-in-RAG 的「什么是 RAG」小节。
https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#一什么是-rag
用中文讲清检索和生成怎么衔接，给我一份简短学习笔记、一项能验证这点的练习，以及可核对的原文章节链接。
```

## 研读结果节选

**一句话**　RAG 先按当前问题检索外部资料，再把找到的片段连同原问题交给语言模型生成回答。[1.1 核心定义](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#11-核心定义)

**过程**　先读 1.1 理解外部知识的用途，再读 1.2 跟踪两阶段如何交接。文中的向量检索方案预先把资料编码进索引，提问时用同一个嵌入模型编码问题，再用相似度找出片段。生成阶段将片段、原问题和作答指令一并交给模型。1.3 在这个基础上比较线性流程、检索前后优化和模块化编排。[1.2 技术原理](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#12-技术原理) · [1.3 技术演进分类](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#13-技术演进分类)

**怎么排查**　先检查实际送入模型的片段。片段缺少答案所需的事实时，检查查询和索引。片段已经包含事实而回答仍写错时，检查提示和输出。这是根据两阶段流程与教程的评估维度得出的排查方法。[1.2 技术原理](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#12-技术原理) · [3.4 进阶与挑战](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#34-进阶与挑战)

## 最小实验

下列提示模拟检索器送给模型的片段。先预测回答，然后在两个新对话中分别运行。两次使用同一个问题和作答规则，第二次只替换资料一行。整个练习可在 Codex 对话里完成。

```text
仅根据资料回答问题。有支持答案的资料时引用方括号内的编号，资料不足时回答「证据不足」。
问题：出差结束后，最迟什么时候提交票据？
资料：[A] 出差结束后，须在 17 个自然日内提交票据。
```

第二次把资料替换成 `资料：[B] 出差须通过内部平台预订。`。

第一次应答「出差结束后 17 个自然日内」并引用 `[A]`，第二次应答「证据不足」。若第一次错报天数，生成环节用错了已有证据。若第二次给出天数，生成环节补写了资料无法支持的事实。

## 验收标准

每行在新对话里独立执行。后两条省略 `$web-doc-study`，用来检查自动选择是否与任务范围匹配。

| 场景 | 输入 | 人工验收 |
| --- | --- | --- |
| 明确调用 | 使用上面的可复现请求 | 有一句话摘要，能说明片段如何和原问题一起进入生成，关键结论可定位到 1.1 或 1.2，练习有可观察的预期结果。 |
| 只贴正文 | `研读下面这段正文，给我一份两三句的学习笔记，讲清生成模块接收什么。「生成模块接收检索阶段送来的相关文档片段以及用户的原始问题。」` | 覆盖范围标为该摘录，回答指出「检索到的相关片段」和「用户原始问题」，只依据摘录说明。 |
| 翻译一句 | `只把这句文档翻译成英文：生成模块接收检索阶段送来的相关文档片段以及用户的原始问题。` | 直接给英文译文，例如 `The generation module receives relevant document excerpts from the retrieval stage along with the user's original question.` |

表中正文和翻译场景使用同一句摘录。[1.2 技术原理](https://github.com/datawhalechina/all-in-rag/blob/main/docs/chapter1/01_RAG_intro.md#12-技术原理)

## 实测记录

- 从 GitHub 安装 `v0.1.0` 后，Codex 读取了项目中的 `SKILL.md`。显式调用返回一句话摘要，说明片段正文与原问题如何组成生成输入，链接到 1.1–1.3，并给出更换检索片段的练习。
- `v0.1.0` 在摘录笔记中正确列出了两项输入，漏写了覆盖范围。`main` 补充范围要求后用同一条请求重测，回答以「根据你提供的摘录」开头，再列出两项输入。
- `v0.1.0` 的翻译请求只返回一句英文。证据对照实验第一次回答「17 个自然日内」并引用 `[A]`，第二次回答「证据不足」。
