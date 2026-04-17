---
title: "Andrej Karpathy Killed RAG. Or Did He? The LLM Wiki Pattern | by Mandar Karhade, MD. PhD. | in Towards AI"
source: "https://freedium-mirror.cfd/https://pub.towardsai.net/andrej-karpathy-killed-rag-or-did-he-the-llm-wiki-pattern-7824d876e790"
author:
published:
created: 2026-04-16
description: "5,000 stars in 48 hours. A GitHub Gist. No code. Just an idea file. And the entire AI community..."
tags:
  - "clippings"
---
[< Go to the original](https://pub.towardsai.net/andrej-karpathy-killed-rag-or-did-he-the-llm-wiki-pattern-7824d876e790#bypass)

![Preview image](https://miro.medium.com/v2/resize:fit:700/0*rIAb4pfGKsHhRFfX.jpg)

## Andrej Karpathy Killed RAG. Or Did He? The LLM Wiki Pattern

## 5,000 stars in 48 hours. A GitHub Gist. No code. Just an idea file. And the entire AI community lost its collective mind.

[![Mandar Karhade, MD. PhD.](https://miro.medium.com/v2/resize:fill:88:88/1*Z4yG0-xCzgmOcPZaI7a77Q.jpeg)](https://medium.com/@ithinkbot "Life Sciences AI/ML/GenAI advisor")

[Mandar Karhade, MD. PhD.](https://medium.com/@ithinkbot "Life Sciences AI/ML/GenAI advisor")[Towards AI](https://medium.com/towards-artificial-intelligence "We build Enterprise AI.")a11y-light ~14 min read · April 8, 2026 (Updated: April 8, 2026) · Free: No

**TLDR**

- Andrej Karpathy published a GitHub Gist describing "LLM Wiki," a pattern where the LLM builds and maintains a persistent, compounding markdown knowledge base instead of re-retrieving documents on every query like traditional RAG.
- The architecture has three layers: raw sources (immutable), a wiki (LLM-maintained markdown with cross-references), and a schema (configuration directing agent behavior). No vector database required at personal scale.
- The community is split: half thinks RAG is officially dead, the other half thinks Karpathy just gave a fancy name to a cache layer. Both sides have a point.
- The real insight isn't "RAG bad, wiki good." It's that knowledge should compound, not evaporate. And LLMs are finally good enough at bookkeeping to make that practical.
- Enterprise scalability is the elephant in the room: no RBAC, no ACID transactions, no concurrency controls. This is a personal knowledge weapon, not an enterprise platform. Yet.

**[Free Link](https://medium.com/towards-artificial-intelligence/7824d876e790?sk=9c06eac415393ca020d4f777fb6aaad2)** for everyone: **Clap 50, Follow and Subscribe to me.** Follow the **publication**. Join Medium to support other writers too! Cheers

***Please subscribe to my new profile*** ***[https://medium.com/@ThisWorld](https://medium.com/@ThisWorld)*** *where I am covering* ***Health tech, Global tech, and AI Governance*** *through multi-part deep investigative articles.*

**Link to the Gist:**

<iframe src="https://freedium-mirror.cfd/render_iframe/ae04df1bcc6d439d579166943ee2a628" width="100%" height="100%" allowfullscreen="" frameborder="0"></iframe>

### A Gist That Built The Product

Andrej Karpathy, the man who taught the world how neural networks actually work with his Stanford lectures, who co-founded OpenAI, who built Tesla's Autopilot vision stack, who left OpenAI (again) and has been quietly shipping open-source gold ever since; he dropped a GitHub Gist. Not a repo. Not a framework. Not a library with 47 dependencies and a YAML config that makes you question your career choices.

A Gist.

A markdown file.

And the AI community collectively lost it. 5,000+ stars. 1,294 forks. In 48 hours. For a document that contains zero code.

Here's the thing: the document describes something called "LLM Wiki," a pattern for building personal knowledge bases where the LLM doesn't just retrieve information; it compiles, maintains, cross-references, and continuously enriches a structured markdown wiki. The knowledge compounds with every source you add. Nothing disappears into chat history.

And people are calling it the RAG killer.

Let's dig in.

![None](https://miro.medium.com/v2/resize:fit:700/0*5tNW2k3l6DjLipd2.gif)

[https://galileo.ai/blog/mastering-rag-how-to-architect-an-enterprise-rag-system](https://galileo.ai/blog/mastering-rag-how-to-architect-an-enterprise-rag-system)

### What RAG Actually Does (and Why People Are Fed Up)

Truth be told, most people's experience with RAG is… underwhelming. Here's the flow everyone knows: you upload documents. The system chunks them into fragments, sometimes intelligently, usually not. Those chunks get embedded into vectors and stored in a database. When you ask a question, the system retrieves the "most similar" chunks, stuffs them into context, and the LLM generates an answer.

It works. Sort of.

The problem is subtle but devastating. Every query is a fresh start. The LLM rediscovers knowledge from scratch every single time. There's no accumulation. No synthesis. No memory of what it figured out last time. Ask the same question tomorrow and the system goes through the identical retrieval dance, finding the same chunks (if you're lucky) or different ones (if you're not).

But wait.

#### The chunking problem is even worse than the statelessness.

When you split a 40-page research paper into 512-token fragments, you're destroying context. A paragraph about transformer attention mechanisms gets ripped away from the paragraph that defines the notation. A conclusion references findings from section 3, but section 3 is in a completely different chunk. The embedding might say "this is relevant," but the LLM is reading a sentence with no beginning and no end.

The community has been screaming about this for over a year. Sophisticated chunking strategies, overlapping windows, hierarchical retrieval, re-ranking pipelines; the RAG ecosystem has become a Rube Goldberg machine of workarounds for a fundamental architectural problem.

The information has structure. Chunking destroys that structure. Then we spend enormous engineering effort trying to reconstruct what we already had.

### Enter LLM Wiki

#### The Compiler, before the Search Engine

Karpathy's insight is elegant in its simplicity: what if the LLM didn't retrieve raw documents at query time? What if, instead, it had already read everything, extracted the key information, organized it into a structured wiki with cross-references and entity pages, and kept the whole thing continuously updated?

> The metaphor he uses is perfect: Obsidian is the IDE. The LLM is the programmer. The wiki is the codebase.

You never write the wiki yourself.

You source. You explore. You ask questions. The LLM does all the grunt work.

The architecture has three layers, and their simplicity is what makes the pattern powerful:

#### Layer 1: Raw Sources

This is your immutable collection of original materials. Articles, papers, transcripts, notes, images. They go into a `raw/` directory and stay there, untouched. Think of them as your source of truth.

#### Layer 2: The Wiki

This is where the magic happens. The LLM reads raw sources and produces structured markdown files: summaries of each source, encyclopedia-style articles for key concepts and entities, cross-references between related ideas, and a master index that catalogs everything. One source can touch 10 to 15 wiki pages simultaneously. Contradictions between sources get flagged. The synthesis reflects everything the system has ever consumed.这里就是创造奇迹的地方。大语言模型读取原始资料，生成结构化的 Markdown 文件：包括每份资料的摘要、针对关键概念和实体的百科全书式文章、相关观点之间的交叉引用，以及对所有内容进行编目的总索引。一份资料可同时关联10到15个维基页面。资料间的矛盾会被标记出来。最终的综合内容涵盖了该系统曾经处理过的所有信息。

#### Layer 3: The Schema 第三层：架构

A configuration document (Karpathy uses CLAUDE.md) that tells the LLM agent how to behave: what the wiki's structure should look like, how to format pages, what to do during ingestion, how to handle conflicts. It's the constitution the agent operates under.一份配置文档（Karpathy 使用的是 CLAUDE.md），用于告知 LLM 智能体其行为准则：维基的结构应是什么样、页面的格式要求、数据摄取过程中的操作步骤以及冲突处理方式。这是智能体运行所遵循的基本准则。

This isn't the usual RAG pipeline. Not even close.这可不是普通的 RAG 管道，差得远着呢。

### The Three Operations That Make It Work让它生效的三个核心操作

The system runs on three core operations, and they form a self-reinforcing loop that gets smarter over time:该系统基于三大核心功能运行，这些功能构成了一个自我强化的循环，且会随着时间推移变得愈发智能：

#### Ingest is where sources enter the system.数据摄取是各类数据源接入系统的环节。

You drop a new article, paper, or transcript into the raw collection. The LLM reads it, discusses the key takeaways, writes a summary page, updates the master index, and then; here's the critical part; revises every relevant entity and concept page across the wiki. A single paper about transformer efficiency might update pages on attention mechanisms, model compression, inference optimization, and three different researcher entity pages. All automatically. All cross-linked.你将一篇新的文章、论文或文稿添加到原始资料集中。大语言模型会阅读该内容，探讨核心要点，撰写总结页面、更新主索引，而关键步骤在于：它还会修订维基中所有相关的实体和概念页面。一篇关于Transformer效率的论文，就能自动更新注意力机制、模型压缩、推理优化这三类页面，以及三位不同研究者的实体页面，且所有内容均实现交叉链接。

#### Query is how you interrogate the wiki.查询就是你用来查询这个维基知识库的方式。

You ask a question. The LLM searches the wiki index, pulls up relevant pages, and synthesizes an answer from structured, pre-compiled knowledge. Not fragments. Not chunks. Full, coherent articles that it wrote itself. And here's where it gets really interesting: if the answer is valuable, it becomes a new wiki page. Your exploration compounds in the knowledge base.你提出一个问题。大语言模型会搜索维基索引，调出相关页面，再从结构化、预先整理好的知识中整合出答案。不是零散片段，也不是分块内容，而是由它自行撰写的完整、连贯的文章。而真正有意思的地方在于：如果这个答案有价值，它就会成为一个新的维基页面。你的探索会在知识库中不断累积。

Read that again. 再读一遍。

Your questions make the wiki smarter.你的提问会让这个维基变得更智能。

#### Lint is the maintenance cycle. 代码检查就是维护周期。

Periodically, the LLM scans the entire wiki for contradictions, stale claims, orphan pages, missing concepts, and data gaps. It's a health check for your knowledge base. The wiki heals itself.大模型会定期扫描整个维基，查找其中的矛盾之处、过时表述、孤立页面、缺失概念以及数据缺口。这是对你的知识库的一次健康检查。维基会自行修复。

This is his first research pattern since leaving OpenAI that feels genuinely paradigm-shifting. Not because the technology is new; markdown files and LLM agents have existed for a while. But because the framing redefines how we think about knowledge management with AI.这是他离开 OpenAI 后首个真正具有范式变革意义的研究方向。并非因为技术本身是全新的——markdown 文件与大语言模型智能体早已存在——而是因为这一研究视角重新定义了我们借助人工智能进行知识管理的思维方式。

### The Vannevar Bush Connection Nobody Is Talking About没人在谈论的万尼瓦尔·布什关联

Oh! 哦！

Vannevar Bush 范尼瓦尔布什

Karpathy explicitly references Vannevar Bush's Memex from 1945. For those who don't know, Bush was the director of the U.S. Office of Scientific Research and Development during World War II, and he wrote a prophetic essay called "As We May Think" that essentially described the modern internet, personal knowledge management, and hyperlinked information systems; 50 years before the web existed.卡帕西明确提及了万尼瓦尔·布什1945年提出的麦麦克斯系统。很多人可能不知道，布什是二战期间美国科学研究与发展局的局长，他撰写了一篇极具前瞻性的文章《我们可以这样思考》，这篇文章在万维网诞生的50年前，就从本质上描绘出了现代互联网、个人知识管理以及超链接信息系统的雏形。

Bush's Memex was a hypothetical device where a researcher could store all their books, records, and communications, with "associative trails" linking related ideas across documents. The vision was a personal, curated knowledge store that grew more valuable as you used it.布什的Memex是一种假想设备，研究人员可在其中存储所有书籍、唱片和通信资料，还能通过“关联轨迹”将不同文档中的相关想法连接起来。这一构想旨在打造一个个性化、经精心整理的知识库，你使用得越多，它的价值就越高。

#### The problem Bush couldn't solve was maintenance.布什无法解决的问题就是维护工作。

Who keeps all those cross-references updated? Who reads every new paper and links it to every relevant existing document? Who flags when a new finding contradicts an old one?谁负责更新所有这些交叉引用？谁阅读每一篇新论文并将其与每一篇相关的现有文献关联起来？谁会在新发现与旧结论相矛盾时做出标记？

Humans. And humans abandon wikis. Every single time.是人类。而人类会放弃维基百科。每一次都是如此。

But LLMs don't get bored. They don't forget to update the index. They don't skip the cross-referencing because it's Friday afternoon. The tedious bookkeeping that kills every personal knowledge base in practice; that's precisely what LLMs are uniquely good at.但大语言模型不会感到无聊。它们不会忘记更新索引，也不会因为周五下午就跳过交叉引用。那些在实际应用中会毁掉所有个人知识库的繁琐记录工作，恰恰是大语言模型独有的强项。

> Karpathy didn't just build a better RAG.卡尔帕西不只是打造了一个更优秀的检索增强生成系统。

> He solved Bush's 80-year-old maintenance problem.他解决了布什那个存在了80年的维护难题。

If life was this easy, then we would have had it decades ago. But it wasn't. We needed the LLM.如果生活能这么简单，我们几十年前就该做到了。但事实并非如此。我们需要大语言模型。

### Community Reacted 社区反响

The discourse around this gist is… fascinating. The thread has been dissected, debated, forked, and meme'd across the internet within hours. And the reactions fall into distinct camps.关于这一核心观点的讨论……十分有意思。这条帖子在几小时内就被全网拆解分析、争论不休、衍生出各种变体，还成了网络梗。而网友的反应也分成了截然不同的阵营。

#### The Enthusiasts see this as the future of knowledge work.爱好者们认为这是知识工作的未来。

People are pointing out that the persistent, compounding nature of the wiki solves the exact wall they've been hitting with traditional RAG: asking the same questions, getting inconsistent answers, never building on previous insights. Some are already building their own implementations.人们指出，维基百科持续且不断累积的特性，恰好解决了他们在传统检索增强生成（RAG）中一直遇到的难题：反复提出相同问题、得到不一致的答案，且无法基于过往的见解进行深入探讨。已有一些人开始搭建自己的解决方案。

One developer open-sourced llmwiki.app, connecting directly to Claude via MCP. Another shared a "knowledge synthesis engine" they'd been building independently. Someone literally fed the gist to Hermes and had it start building a wiki for them on the spot.有开发者开源了 llmwiki.app，通过 MCP 直接连接 Claude。还有人分享了自己独立开发的“知识合成引擎”。还有人直接把要点喂给 Herme，让它当场为自己搭建一个维基。

## [GitHub - lucasastorian/llmwiki: Open Source Implementation of Karpathy's LLM Wiki. Upload…GitHub - lucasastorian/llmwiki：Karpathy 的 LLM Wiki 开源实现。上传……](https://github.com/lucasastorian/llmwiki)

### Open Source Implementation of Karpathy's LLM Wiki. Upload documents, connect your Claude account via MCP, and have it…Karpathy 的 LLM Wiki 开源实现。上传文档，通过 MCP 连接你的 Claude 账号，然后就能……

github.com

#### The Skeptics called it reinvention of Cache layer.怀疑论者称这是对缓存层的重新发明。

They have legitimate points. The sharpest critique? That Karpathy didn't kill RAG; he just renamed the cache layer. And anyone shipping LLM Wiki as the new orthodoxy is going to rediscover deduplication and stale invalidation the hard way in six months.他们的观点有合理之处。最尖锐的批评是什么？是卡帕西并没有颠覆检索增强生成（RAG），他只是给缓存层换了个名字。而任何将大语言模型维基百科当作新正统去推广的人，六个月后都会艰难地重新发现去重和失效处理的问题。

They also pointed out that Claude Code already uses with its agentic search: models are good at file search now, and letting them search for files with more context beats chunked text search embeddings in many use cases.他们还指出，Claude Code 已经在其智能体搜索中采用了这一思路：目前的模型已经能够很好地进行文件搜索，并且在许多使用场景中，让模型在更丰富的上下文下搜索文件，效果优于分块文本搜索嵌入。

#### The missing piece was compounding memory.缺失的关键在于叠加式记忆。

**The Pragmatists** have perhaps the most useful take: RAG is fine for what it does. The missing piece was compounding memory. Curated notes plus citations plus periodic refresh beats re-retrieving every turn. RAG and LLM Wiki aren't necessarily enemies; they're different tools for different scales and use cases.**实用主义者** 的观点或许最有价值：RAG 适用于其所能实现的功能。缺失的环节在于复合记忆。精选笔记加上引用并定期更新，比每次都重新检索效果更好。RAG 与 LLM Wiki 并非必然对立；它们是适用于不同规模和使用场景的不同工具。

And then there's the skeptic who called it "superficial hype," arguing that every time you start Claude Code, the model has only its training knowledge, and reading through skills and configs first doesn't make it an inch smarter.还有一位怀疑者称其为“肤浅的炒作”，他认为每次启动 Claude Code 时，模型都只有其训练时的知识，先浏览技能和配置并不能让它变得聪明哪怕一点点。

Umm:( No. 嗯：( 不是的。

That misses the entire point. The wiki isn't making the model smarter. It's making the knowledge accessible and structured so the model can reason about it effectively. There's a profound difference between stuffing 50 random document chunks into context and giving the model a well-organized encyclopedia it compiled itself.这完全偏离了重点。维基百科并没有让模型变得更聪明，而是让知识变得可获取且有条理，从而让模型能够有效地对其进行推理。将50个随机的文档片段塞进上下文，和给模型一个它自己整理的、条理清晰的百科全书，这两者之间有着天壤之别。

### The Scale Question: 100 Articles Is Not Enterprise规模问题：100篇文章并非企业级规模

Here's where we need to be honest.在这里我们需要坦诚地说明。

Karpathy reports using this pattern at a scale of approximately 100 articles and roughly 400,000 words. At this size, the model's ability to navigate via summaries and index pages is more than sufficient. The LLM can read the index, identify relevant pages, and pull them into context because modern context windows are large enough to hold an index plus several full articles simultaneously.卡尔帕西（Karpathy）报告称，他以约100篇文章、大约40万字的规模使用了这种模式。在这个规模下，模型通过摘要和索引页面进行导航的能力完全足够。大语言模型能够读取索引、识别相关页面并将其纳入上下文，因为现代上下文窗口的容量足以同时容纳一个索引和多篇完整文章。

#### What happens at 10⁴, 10⁵, 10⁶ files当文件数量达到10的4次方、10的5次方、10的6次方时会发生什么

… A petabyte-scale enterprise knowledge base with compliance requirements, role-based access controls, and 50 agents writing simultaneously?……一个拥有合规要求、基于角色的访问控制，且有50个智能体同时进行编写的PB级企业知识库？

The enterprise scalability gaps are real and well-documented.企业可伸缩性差距是真实的并且有据可查。

- File-based markdown systems have no RBAC mechanism; you can't restrict agents from sensitive data categories.基于文件的降价系统没有RBAC机制；您不能将代理限制在敏感数据类别中。
- There are no ACID transaction guarantees; multiple simultaneous agents writing to the same wiki pages will produce race conditions.没有ACID交易保证；多个同时写入同一个wiki页面的代理将产生竞争条件。
- There's no tamper-proof audit trail for regulated industries.受监管行业没有防篡改的审计线索。
- And flat-file systems simply cannot handle the performance demands of large-scale data.平面文件系统根本无法处理大规模数据的性能需求。

This is not a criticism of Karpathy's work. He explicitly states that the document is intentionally abstract, describing a pattern rather than prescribing an implementation.这并不是对卡尔帕西工作的批评。他明确表示该文档是故意抽象的，描述了一种模式而不是规定了一种实现。

The directory structure, schema conventions, and tooling depend on your domain. He knows this is a personal knowledge weapon, not an enterprise platform.目录结构、架构约定和工具依赖于你的领域。他知道这是个人知识利器，而非企业平台。

But the tech world buzzes with excitement, and excitement has a way of turning personal tools into overpromised enterprise products. We've seen this movie before.但科技界一片沸腾，而这种兴奋感往往会将个人工具变成承诺过度的企业级产品。这样的戏码我们早已见过。

### Why "Just Better RAG" Is the Wrong Frame为什么“只是更好的RAG”是错误的定义

Some in the community are dismissing this as "still RAG, just better sorted." 社区里一些人对此不屑一顾，认为这“还是RAG，只是排序更优罢了”。

Not really. 并非如此。

The distinction matters, and it's more than semantic. Traditional RAG is a retrieval operation at query time. You search, you find chunks, you generate. The system is stateless. Every query is day one.这种区别至关重要，而且远不只是语义上的差异。传统的检索增强生成（RAG）是在查询时执行检索操作。你进行搜索，找到文本片段，然后生成内容。该系统是无状态的，每一次查询都相当于从头开始。

LLM Wiki is a compilation operation at ingest time. When a new source enters the system, the LLM doesn't just index it; it reads it, understands it, integrates it into existing knowledge, updates cross-references, flags contradictions, and strengthens the synthesis. The knowledge exists in structured, pre-compiled form before you ever ask a question.LLM Wiki 是在数据摄入阶段进行的一项整合操作。当有新的数据源接入系统时，大语言模型（LLM）并非仅对其建立索引，而是会读取数据、理解内容、将其整合到现有知识库中、更新交叉引用、标记矛盾之处，并强化内容的综合分析。在你提出任何问题之前，这些知识就已经以结构化、预先整合的形式存在了。

> This is the difference between a search engine and an encyclopedia.这就是搜索引擎和百科全书的区别。

> Google (search) helps you find pages that might contain your answer. Wikipedia (compiled knowledge) gives you a structured article that synthesizes information from hundreds of sources, with cross-references, citations, and editorial oversight.谷歌（搜索）帮助你找到可能包含你答案的页面。维基百科（编译知识）为你提供了一篇结构化的文章，综合了数百个来源的信息，具有交叉引用、引用和编辑监督。

RAG is the search engine. RAG是搜索引擎。

LLM Wiki is the encyclopedia. LLM Wiki是百科全书。

Both useful. Fundamentally different architectures solving fundamentally different problems.两者都很有用。根本不同的架构解决了根本不同的问题。

### The Use Cases That Actually Make Sense真正有意义的应用场景

Karpathy outlines several use cases, and some are more compelling than others:Karpathy 列举了几种应用场景，其中有些比其他的更有吸引力：

**Personal knowledge management** is the killer app.**个人知识管理** 是核心应用。

Track goals, health metrics, psychology notes. File journal entries alongside research articles. Build a structured picture of yourself over time. This works because the scale is inherently personal (hundreds, not millions of documents) and the value of compounding knowledge is highest when there's one user whose context the system learns over months.追踪目标、健康指标和心理笔记。将日记条目与研究文章一同归档。长期构建属于你的结构化个人画像。这一方法之所以有效，是因为其规模具有天然的个人属性（数百份文档，而非数百万份），而当系统在数月时间里针对单一用户的背景持续学习时，知识积累的价值会达到顶峰。

#### Research synthesis is where this pattern genuinely outperforms RAG.研究综合是这种模式真正优于检索增强生成（RAG）的地方。

Reading papers for months, building a comprehensive wiki with an evolving thesis, watching how new findings modify or contradict earlier ones; this is the dream workflow for any researcher. The wiki becomes your externalized understanding, maintained by an agent that never forgets to update the cross-references.连续数月研读论文，搭建一个能不断完善核心论点的综合性维基，观察新的研究发现如何修正或反驳先前的观点——这是所有科研人员梦寐以求的工作流程。这个维基会成为你外化的知识体系，由一个始终不忘更新交叉引用的智能体来维护。

#### Reading a book is surprisingly powerful.阅读书籍的效果出奇地强大。

Build a fan wiki as you read. Characters, themes, plot threads, all cross-referenced, all updated as new chapters reveal new information. For dense fiction or complex non-fiction, this is genuinely useful.阅读时搭建一份粉丝维基。将人物、主题、情节线索全部交叉引用，并随着新章节披露新信息持续更新。对于内容密集的小说或复杂的非虚构作品而言，这种方法确实非常实用。

#### Business operations Manager 业务运营经理

This is where it gets interesting and where the scalability concerns bite but still could be perfectly useful. Feeding Slack threads, meeting transcripts, and customer calls into a wiki sounds incredible. The wiki stays current because the AI does the maintenance nobody wants to do. But this is also where you need RBAC, audit trails, and concurrency controls. The gap between "cool pattern" and "production system" is an enterprise engineering moat.这就是事情变得有意思的地方，也是可扩展性问题凸显的时候，但它依然能发挥极大的实用价值。将 Slack 对话线程、会议记录和客户通话内容录入维基，听起来简直不可思议。维基能保持内容更新，因为人工智能承担了没人愿意做的维护工作。但也正是在这个环节，你需要基于角色的访问控制、审计追踪和并发控制。“酷炫模式”与“生产系统”之间的差距，是一道企业工程领域的护城河。

### The Obsidian Bet and the Tooling Ecosystem黑曜石之赌与工具生态系统

It's not the size, it's the ecosystem.关键不在规模，而在生态。

Karpathy's choice of Obsidian as the human interface is deliberate and smart. Why reinvent something when it already exists. (Although I have an issue with Obsidian's closed source model… that rant some other day).卡尔帕西选择将 Obsidian 作为人机界面是经过深思熟虑且十分明智的。既然已有现成工具，何必再重新开发。（不过我对 Obsidian 的闭源模式有不同看法……改天再好好吐槽一番）。

Obsidian's graph view reveals structural patterns in the wiki: which concepts are hubs (highly connected), which are orphans (disconnected), where the wiki has dense knowledge clusters and where it has gaps. The Dataview plugin enables dynamic queries against page frontmatter. Marp generates slide decks from wiki content. And because the wiki is just markdown files in a folder, it's automatically a git repository with full version history.Obsidian 的图谱视图可揭示知识库中的结构模式：哪些概念是核心节点（连接度高）、哪些是孤立节点（无连接）、知识库中哪些地方存在密集的知识集群，又有哪些地方存在知识空白。Dataview 插件支持针对页面前置内容进行动态查询。Marp 可根据知识库内容生成幻灯片演示文稿。此外，由于该知识库本质上只是文件夹中的 Markdown 文件，它会自动成为一个拥有完整版本历史的 Git 仓库。

The community is already extending this in interesting directions. Multiple implementations have popped up within days: llmwiki.app, obsidian-wiki integrations, and enterprise teams adapting the pattern for semiconductor knowledge management and service delivery documentation. Someone connected it directly to Claude via MCP servers, meaning you can talk to your wiki from inside your AI agent.该社区已在有趣的方向上对此进行拓展。短短几天内便涌现出多种实现方案：llmwiki.app、Obsidian 维基集成工具，还有企业团队将这一模式应用于半导体知识管理和服务交付文档的开发。有人通过 MCP 服务器将其直接与 Claude 对接，这意味着你可以在智能体内部与自己的维基知识库进行交互。

The tooling convergence is real. Local hybrid search tools like qmd provide BM25/vector search with LLM re-ranking. Obsidian Web Clipper converts any web article to markdown with one click. The entire pipeline from "I found an interesting article" to "my wiki is updated with new knowledge" is approaching zero friction.工具整合已成趋势。像 qmd 这类本地混合搜索工具，提供了结合大模型重排序的 BM25/向量搜索功能。Obsidian 网页剪藏工具可一键将任意网页文章转换为 Markdown 格式。从“发现一篇有趣的文章”到“我的维基百科更新了新知识”的整个流程，正逐步实现零摩擦。

But if you're about to build your entire company's knowledge infrastructure on markdown files in an Obsidian vault… maybe take a breath first.但如果你打算把整个公司的知识基础设施都建立在 Obsidian 库的 Markdown 文件上……或许先缓一缓。

#### The Fine-Tuning Endgame Nobody Is Discussing没人在讨论的微调终局

Here's where it gets really wild. 事情到这里就变得非常有意思了。

One of the most underappreciated aspects of Karpathy's pattern is the future direction he hints at: generating synthetic training data from the wiki to fine-tune models. Think about what that means. You spend months building a comprehensive, cross-referenced, contradiction-flagged wiki about your domain. Then you use that wiki to generate training examples. Then you fine-tune a model on those examples.卡尔帕西模式中最被低估的一个方面是他暗示的未来方向：从wiki生成合成训练数据以微调模型。想想这意味着什么。你花了几个月的时间建立一个关于你的领域的全面、交叉引用、contradiction-flagged的wiki。然后你用那个wiki生成训练示例。然后你根据这些示例微调模型。

> The knowledge moves from context window to model weights.知识从上下文窗口转移到模型权重。

> Your personal wiki becomes a personal model.您的个人wiki成为个人模型。

The logical next step is to have the model rebuild its weights with new knowledge. The wiki is the intermediate representation. The compiled knowledge base is a dataset waiting to become a model.合乎逻辑的下一步是让模型用新知识重建其权重。wiki是中间表示。编译后的知识库是等待成为模型的数据集。

### What This Means for the RAG Industry这对RAG行业意味着什么

Let's be clear about something. RAG isn't dead. Not even close. RAG solves real problems at scales where LLM Wiki can't operate: millions of documents, unpredictable queries, real-time data, multi-tenant enterprise deployments with strict security requirements.我们先把话说清楚。RAG 并未消亡，远未如此。RAG 能在 LLM Wiki 无法运作的规模下解决实际问题：数百万份文档、不可预测的查询、实时数据、有着严格安全要求的多租户企业部署。

#### But the critique is valid 但这一批评是合理的

But the critique is valid. For personal knowledge bases, research projects, small team wikis, and domain-specific knowledge management at the scale of hundreds to low thousands of documents? The LLM Wiki pattern is demonstrably superior.但这一批评是合理的。对于个人知识库、研究项目、小型团队维基以及规模达数百到数千份文档的领域特定知识管理而言，LLM 维基模式的优势是显而易见的。

> The pre-compiled, structured knowledge eliminates the chunking problem entirely.预先编译且结构化的知识彻底解决了分块问题。

The compounding loop means the system gets better with use. The maintenance automation solves the abandonment problem that kills every personal wiki.复利循环意味着系统会随着使用而变得更好。维护自动化解决了导致所有个人维基都走向废弃的问题。

The RAG vendors building billion-dollar businesses on vector databases and retrieval pipelines should be paying attention. Not because LLM Wiki replaces their enterprise products today. But because the pattern exposes a truth the industry has been dodging:那些凭借向量数据库和检索管道打造数十亿美元业务的RAG供应商，理应密切关注。并非因为LLM Wiki如今会取代他们的企业级产品，而是因为这一模式揭示了行业一直回避的一个真相：

***most RAG implementations are over-engineered for what users actually need, and under-engineered for what users actually want.大多数RAG实现对于用户的实际需求来说过度设计了，而对于用户的真正期望却又设计不足。***

***Users don't want retrieval. They want knowledge. There's a difference.用户想要的不是检索，而是知识。这两者是有区别的。***

Innovation never fails to deliver. But sometimes it comes from a single markdown file on GitHub, not from a startup with $50 million in Series B funding.创新总能带来惊喜。但有时它源自 GitHub 上的一个 Markdown 文件，而非一家获得5000万美元B轮融资的初创公司。

### The Pattern Is the Product 模式即产品

Here's what I keep coming back to. Karpathy didn't release software. He released a pattern. An idea file. A document you're supposed to hand to your LLM agent and say "build this with me." The implementation details are left deliberately vague because the specifics depend on your domain, your tools, your scale, your preferences.这就是我一直反复思考的。卡帕西并没有发布软件，他发布的是一种模式、一份思路文档，一份你需要交给你的大语言模型智能体并说“和我一起把它实现出来”的文件。具体实现细节被有意模糊，因为具体内容取决于你的领域、工具、规模和个人偏好。

Some people find this frustrating. They want a repo they can clone, a docker-compose they can run, a SaaS they can sign up for. And those are coming; the community is already building them.有些人觉得这很令人沮丧。他们想要一个可以克隆的代码仓库、一个可以运行的 docker-compose 配置，以及一个可以注册的 SaaS 服务。而这些东西正在开发中；社区已经在着手构建了。

But the power of publishing a pattern instead of a product is that it invites adaptation rather than adoption. Every implementation will be different because every knowledge domain is different. The semiconductor engineer's wiki won't look like the fiction reader's wiki won't look like the startup founder's wiki. And that's the point.但发布模式而非产品的优势在于，它鼓励的是适配而非照搬。每一种实现方式都会有所不同，因为每个知识领域都独具特色。半导体工程师的维基不会与小说读者的维基雷同，而小说读者的维基也不会和初创创始人的维基相似。而这正是其意义所在。

This is my perspective. You should do what you are comfortable with.这是我的看法。你应该做自己觉得舒服的事。

But if you've been frustrated with RAG, if you've felt that your AI tools forget everything the moment the conversation ends, if you've abandoned Notion databases and Obsidian vaults because the maintenance was crushing; Karpathy just gave you a blueprint for making the LLM do the maintenance.但如果你一直对检索增强生成（RAG）感到沮丧，觉得你的人工智能工具一结束对话就会忘掉一切；如果你因为维护工作太过繁重，已经放弃了 Notion 数据库和 Obsidian 知识库；那么卡帕西（Karpathy）刚刚给了你一套方案，能让大语言模型（LLM）来承担维护工作。

The human curates sources, directs analysis, asks good questions, and thinks about meaning.人类负责筛选资料、指导分析、提出优质问题，并思考其意义。

The LLM handles everything else. 大模型负责处理其他所有事情。

> Vannevar Bush would be proud. 万尼瓦尔·布什会感到欣慰的。

If you have read it until this point, Thank you! You are a hero (and a Nerd ❤)! I try to keep my readers up to date with "interesting happenings in the AI world," so please 🔔 clap | follow | Subscribe 🔔 如果你一直读到这里，谢谢你！你真是个英雄（也是个技术宅❤️）！我会持续为大家分享“人工智能领域的趣闻动态”，请🔔点赞｜关注｜订阅🔔

This story is published on [Generative AI](https://generativeai.pub/). Connect with us on [LinkedIn](https://www.linkedin.com/company/generative-ai-publication) and follow [Zeniteq](https://www.zeniteq.com/) to stay in the loop with the latest AI stories.本篇故事发布于 [生成式人工智能](https://generativeai.pub/) 。请在 [领英](https://www.linkedin.com/company/generative-ai-publication) 上与我们建立联系，并关注 [Zeniteq](https://www.zeniteq.com/) ，及时获取最新的人工智能相关资讯。

Subscribe to our [newsletter](https://www.generativeaipub.com/) and [YouTube](https://www.youtube.com/@generativeaipub) channel to stay updated with the latest news and updates on generative AI. Let's shape the future of AI together!订阅我们的 [新闻通讯](https://www.generativeaipub.com/) 和 [YouTube](https://www.youtube.com/@generativeaipub) 频道，及时了解生成式人工智能的最新资讯和动态。让我们共同塑造人工智能的未来！

[#agentic-ai](https://medium.com/tag/agentic-ai "Agentic Ai") [#ai-agent](https://medium.com/tag/ai-agent "AI Agent") [#generative-ai-tools #生成式人工智能工具](https://medium.com/tag/generative-ai-tools "Generative Ai Tools") [#artificial-intelligence #人工智能](https://medium.com/tag/artificial-intelligence "Artificial Intelligence") [#llm](https://medium.com/tag/llm "LLM")