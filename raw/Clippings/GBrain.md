---
title: "GBrain.md"
source: "https://gist.github.com/garrytan/49c88e83cf8d7ae95e087426368809cb"
author:
  - "[[garrytan]]"
  - "[[harshitgavita-07]]"
published:
created: 2026-04-12
description: "GBrain.md. GitHub Gist: instantly share code, notes, and snippets."
tags:
  - "clippings"
---
| title 标题     | GBrain 斯旺西                                                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| type 类型      | project 项目                                                                                                                                        |
| created 被创造  | 2026-04-05                                                                                                                                        |
| updated 更新   | 2026-04-05                                                                                                                                        |
| tags 标签      | \| open-source 开源 \| knowledge-base 知识库 \| sqlite \| rag 拉格 \| thin-harness 薄束 \| fat-skills 脂肪技能 \| \| --- \| --- \| --- \| --- \| --- \| --- \| |
| sources 资料来源 | GStack-YC-Spring-2026-Talk-pptx   GStack-YC-2026 年春季-talk-pptx                                                                                    |

## GBrain 斯旺西

> Open-source personal knowledge brain. SQLite + FTS5 + vector embeddings in one file. Thin CLI harness, fat skill files. The knowledge layer to GStack's coding layer. Together: intelligence on tap.  
> 开源个人知识大脑。SQLite + FTS5 + 向量嵌入一个文件。薄型 CLI 线束，厚重的技能文件。知识层连接到 GStack 的编码层。合力：情报随手。

## State 州际

- **Status:** Spec complete — ready to build  
	**状态：** 规格完成——准备建造
- **What:** Personal knowledge base as a single SQLite database with full-text search, vector embeddings, and structured queries. Thin CLI, fat markdown skills. MCP-ready from day one.  
	**内容：** 个人知识库作为单一的 SQLite 数据库，支持全文搜索、向量嵌入和结构化查询。薄 CLI，厚重的折扣技能。从第一天起就准备好 MCP。
- **Why:** Git doesn't scale past ~5K files. The current brain has 1,222 people dossiers, 7,471 markdown files, 2.3GB. Git is choking. The wiki brain pattern (Karpathy compiled truth + timeline) is right — it just needs a real database underneath.  
	**为什么：** Git 无法超过 ~ 5K 文件。目前的大脑有 1,222 份档案，7,471 个降价文件，2.3GB。Git 快窒息了。维基大脑模式（Karpathy 编制的 truth + timeline）是对的——它只是需要一个真正的数据库。
- **Architecture:** Thin CLI harness, fat skills (same as GStack)  
	**建筑：** 薄 CLI 背带，胖技能（和 GStack 一样）
- **Repo:** github.com/garrytan/gbrain  
	**回购：** github.com/garrytan/gbrain

## Open Threads 开放线索

- Garry to build with Claude Code from this spec  
	加里用这个规格中的克劳德代码来构建
- Migration from /data/brain/ (7,471 files) must be lossless and round-trippable  
	从 /data/brain/（7,471 个文件）迁移必须是无损且可双向的

## See Also 参见

- [GStack](https://gist.github.com/garrytan/gstack.md)
- [Garry's List 加里的名单](https://gist.github.com/civic/garrys-list.md)

---

## GBrain: Complete Build SpecGBrain：完整构建规格

## 1\. Premises 1. 场地

### Why SQLite over Postgres/other?为什么选择 SQLite 而不是 Postgres 或其他？

Single file. No server. No connection strings. No Docker. No managed database. `brain.db` is a 500MB file you can `scp`, `rsync`, back up to S3, or carry on a USB stick. SQLite handles concurrent reads and serialized writes at the scale of a personal knowledge base (tens of thousands of pages, not millions of rows/sec) without breaking a sweat.  
单列。没有服务器。没有牵线。没有 Docker。没有托管数据库。 `brain.db` 是一个 500MB 的文件，你可以用 `scp` 、 `rsync` 、备份到 S3，或者随身携带。SQLite 可以轻松处理并发读取和串行写，达到个人知识库规模（数万页，而非数百万行/秒）。

Postgres is better if you need multi-user writes, replication, or row-level security. None of those apply here. This is one person's brain. One writer, many readers. SQLite's sweet spot.  
如果你需要多用户写入、复制或行级安全，Postgres 会更好。这些都不适用于这里。这只是一个人的大脑。一个作家，很多读者。SQLite 的“最佳”点。

### Why FTS5 + vector in the same DB?为什么 FTS5+矢量放在同一个数据库里？

One query interface. No separate Pinecone, no Chroma sidecar, no Qdrant container. Full-text search and semantic search live in the same database, queryable from the same connection. A single `gbrain query` can fan out to FTS5 for keyword matches and vector similarity for semantic matches, merge results, and return a ranked answer — all without network hops or service coordination.  
一个查询界面。没有单独的松果，没有 Chroma Sidecar，没有 Qdrant 容器。全文搜索和语义搜索存在于同一数据库中，可通过同一连接查询。单个 `gbrain 查询` 可以扩展到 FTS5 以匹配关键词，向量相似度用于语义匹配，合并结果并返回排名答案——所有这些都无需网络跳转或服务协调。

### Why thin CLI + fat skills?为什么是薄的 CLI+胖技能？

Proven by GStack at 64K+ stars. The CLI is ~500 lines of TypeScript that dispatches commands to a core library. The intelligence lives in SKILL.md files — fat markdown documents that Claude Code reads and follows. This means:  
GStack 在 64K+ 星级下验证了这一点。CLI 是~500 行 TypeScript，用于向核心库发送命令。这些智能存在于 SKILL.md 档案中——厚厚的降价文件，克劳德·代码会阅读并跟踪它们。这意味着：

- The CLI never needs to be smart. It's plumbing.  
	CLI 从来不需要智能。是管道工程。
- The skills can be updated by editing markdown. No recompile, no redeploy.  
	技能可以通过编辑 markdown 来更新。没有重新编译，没有重新部署。
- Claude Code reads SKILL.md at session start and knows every workflow, heuristic, and edge case.  
	Claude Code 在会话开始时读取 SKILL.md，了解每个工作流程、启发式和边缘情况。
- Users who don't use Claude Code still get a fast, Unix-friendly CLI.  
	不使用 Claude Code 的用户仍然能获得快速且对 Unix 友好的 CLI。

### Why MCP from day one?为什么从第一天起就选择 MCP？

Every AI tool — Claude Code, Wintermute, Cursor, Windsurf, any future MCP client — needs to read and write the brain. MCP (Model Context Protocol) is the emerging standard for tool-use. If gbrain exposes an MCP server, any compliant client can search, read, write, ingest, and query the brain without custom integration.  
每一个人工智能工具——Claude Code、Wintermute、Cursor、Windsurf，以及任何未来的 MCP 客户端——都需要读写大脑。MCP（模型上下文协议）是工具使用的新兴标准。如果 gbrain 暴露了一个 MCP 服务器，任何合规的客户端都可以在无需自定义集成的情况下搜索、读取、写入、导入和查询大脑。

Stdio transport means zero config: `gbrain serve` and pipe it to the client.  
Stdio 传输意味着零配置： `gbrain 服务` 并通过管道传输到客户端。

### Lossless migration 无损迁移

The current brain at `/data/brain/` has 7,471 markdown files with YAML frontmatter, compiled truth sections, timelines, wiki links, tags, and `.raw/` JSON sidecars. The migration to SQLite must be:  
当前的 `Brain 在 /data/brain/` 拥有 7,471 个带有 YAML 前置、编译真相部分、时间线、维基链接、标签和 `.raw/` JSON 边车的 markdown 文件。迁移到 SQLite 必须满足：

1. **Lossless** — every byte of content preserved  
	**无损** ——每一字节内容都被保留
2. **Round-trippable** — `gbrain export` recreates the original markdown directory structure  
	**可双重访问** —— `gbrain 导出` 可重现原始的 Markdown 目录结构
3. **Verifiable** — page count, content hash, link count all validated post-migration  
	**可验证** ——页面数量、内容哈希、链接数量均在迁移后验证

---

## 2\. Schema Design 2. 模式设计

### Core principle: compiled truth + timeline核心原则：编译的真理+时间线

The brain's architecture is "above the line / below the line":  
大脑的结构是“线上/线下”：

- **Above the line (compiled truth):** Always current. Rewritten when new info arrives. The intelligence assessment.  
	**上方（汇编真相）：** 始终保持最新。有新信息后会重写。情报评估。
- **Below the line (timeline):** Append-only. Never rewritten. The evidence base.  
	**下文（时间线）：** 仅附录。从未重写。证据基础。

This architecture is preserved exactly in SQLite. The `compiled_truth` column is the above-the-line content. The `timeline` column is the below-the-line content. The horizontal rule (`---`) separator is implicit — reconstructed on export.  
该架构在 SQLite 中被完全保留。 `compiled_truth` 栏是上方内容。 ` 时间线` 栏是下行内容。水平规则（ `---` ）分隔符是隐式的——出口时会重建。

### SQL Schema SQL 模式

```
-- brain.db schema

PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

-- ============================================================
-- pages: the core content table
-- ============================================================
CREATE TABLE pages (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  slug          TEXT    NOT NULL UNIQUE,  -- e.g. "people/pedro-franceschi"
  type          TEXT    NOT NULL,         -- person, company, deal, yc, civic, project, concept, source, media
  title         TEXT    NOT NULL,
  compiled_truth TEXT   NOT NULL DEFAULT '',  -- markdown, above the line
  timeline      TEXT    NOT NULL DEFAULT '',  -- markdown, below the line
  frontmatter   TEXT    NOT NULL DEFAULT '{}', -- JSON blob (original YAML converted)
  created_at    TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
  updated_at    TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_pages_type ON pages(type);
CREATE INDEX idx_pages_slug ON pages(slug);

-- ============================================================
-- page_fts: full-text search over compiled_truth + timeline
-- ============================================================
CREATE VIRTUAL TABLE page_fts USING fts5(
  title,
  compiled_truth,
  timeline,
  content='pages',
  content_rowid='id',
  tokenize='porter unicode61'
);

-- Triggers to keep FTS in sync
CREATE TRIGGER pages_ai AFTER INSERT ON pages BEGIN
  INSERT INTO page_fts(rowid, title, compiled_truth, timeline)
  VALUES (new.id, new.title, new.compiled_truth, new.timeline);
END;

CREATE TRIGGER pages_ad AFTER DELETE ON pages BEGIN
  INSERT INTO page_fts(page_fts, rowid, title, compiled_truth, timeline)
  VALUES ('delete', old.id, old.title, old.compiled_truth, old.timeline);
END;

CREATE TRIGGER pages_au AFTER UPDATE ON pages BEGIN
  INSERT INTO page_fts(page_fts, rowid, title, compiled_truth, timeline)
  VALUES ('delete', old.id, old.title, old.compiled_truth, old.timeline);
  INSERT INTO page_fts(rowid, title, compiled_truth, timeline)
  VALUES (new.id, new.title, new.compiled_truth, new.timeline);
END;

-- ============================================================
-- page_embeddings: vector embeddings for semantic search
-- ============================================================
CREATE TABLE page_embeddings (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  page_id     INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  chunk_index INTEGER NOT NULL,    -- 0-based index within page
  chunk_text  TEXT    NOT NULL,    -- the text that was embedded
  embedding   BLOB   NOT NULL,    -- float32 array as raw bytes
  model       TEXT   NOT NULL DEFAULT 'text-embedding-3-small',  -- which model generated this
  created_at  TEXT   NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_embeddings_page ON page_embeddings(page_id);

-- ============================================================
-- links: cross-references between pages
-- ============================================================
CREATE TABLE links (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  from_page_id INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  to_page_id   INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  context      TEXT    NOT NULL DEFAULT '',  -- the sentence containing the link
  created_at   TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
  UNIQUE(from_page_id, to_page_id)
);

CREATE INDEX idx_links_from ON links(from_page_id);
CREATE INDEX idx_links_to   ON links(to_page_id);

-- ============================================================
-- tags
-- ============================================================
CREATE TABLE tags (
  id      INTEGER PRIMARY KEY AUTOINCREMENT,
  page_id INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  tag     TEXT    NOT NULL,
  UNIQUE(page_id, tag)
);

CREATE INDEX idx_tags_tag     ON tags(tag);
CREATE INDEX idx_tags_page_id ON tags(page_id);

-- ============================================================
-- raw_data: sidecar data (replaces .raw/ JSON files)
-- ============================================================
CREATE TABLE raw_data (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  page_id    INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  source     TEXT    NOT NULL,    -- "crustdata", "happenstance", "exa", "partiful"
  data       TEXT    NOT NULL,    -- full JSON response
  fetched_at TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
  UNIQUE(page_id, source)        -- one row per source per page, overwrite on re-enrich
);

CREATE INDEX idx_raw_data_page ON raw_data(page_id);

-- ============================================================
-- timeline_entries: structured timeline (supplements markdown)
-- ============================================================
CREATE TABLE timeline_entries (
  id       INTEGER PRIMARY KEY AUTOINCREMENT,
  page_id  INTEGER NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  date     TEXT    NOT NULL,      -- ISO 8601: YYYY-MM-DD
  source   TEXT    NOT NULL DEFAULT '',  -- "meeting", "email", "manual", etc.
  summary  TEXT    NOT NULL,      -- one-line summary
  detail   TEXT    NOT NULL DEFAULT '',  -- full markdown detail
  created_at TEXT  NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_timeline_page ON timeline_entries(page_id);
CREATE INDEX idx_timeline_date ON timeline_entries(date);

-- ============================================================
-- ingest_log: replaces log.md
-- ============================================================
CREATE TABLE ingest_log (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  source_type   TEXT    NOT NULL,    -- "meeting", "article", "doc", "conversation", "import"
  source_ref    TEXT    NOT NULL,    -- meeting ID, URL, file path, etc.
  pages_updated TEXT    NOT NULL DEFAULT '[]',  -- JSON array of page slugs
  summary       TEXT    NOT NULL DEFAULT '',
  timestamp     TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

-- ============================================================
-- config: brain-level settings
-- ============================================================
CREATE TABLE config (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

-- Default config
INSERT INTO config (key, value) VALUES
  ('version', '1'),
  ('embedding_model', 'text-embedding-3-small'),
  ('embedding_dimensions', '1536'),
  ('chunk_strategy', 'section');  -- "page", "section", or "paragraph"
```

### Field conventions 场地惯例

- All text fields: UTF-8  
	所有文本字段：UTF-8
- All dates: ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ` for timestamps, `YYYY-MM-DD` for dates)  
	所有日期：ISO 8601（时间戳为 `YYYY-MM-DDTHH：MM：SSZ` ，日期为 `YYYY-MM-DD` ）
- Embeddings: raw `Float32Array` bytes in BLOB columns. 1536 floats × 4 bytes = 6,144 bytes per chunk for `text-embedding-3-small`  
	嵌入：BLOB 列中的原始 `Float32Array` 字节。1536 浮点数 × 4 字节 = 每块 6,144 字节，文本 `嵌入-3-small` 。
- JSON fields (`frontmatter`, `data`, `pages_updated`): stored as TEXT, parsed in application layer  
	JSON 字段（ `  前置信息  ` 、 `  数据  ` 、 `pages_updated` ）：以文本形式存储，在应用层解析
- Slugs include directory prefix: `people/pedro-franceschi`, `companies/river-ai`, `deals/river-ai-series-a`  
	字条包括目录前缀： `people/pedro-franceschi` 、 `companies/river-ai` 、 `deals/river-ai-series-a`

---

## 3\. CLI Design 3. CLI 设计

### The resolver pattern 解析器模式

Stolen from `bin/gl` in Garry's List. The CLI is a thin dispatcher:  
从 Garry's List 的 `垃圾桶/灰` 中偷来的。CLI 是一个薄调度器：

```
bin/gbrain <command> [args...]     # dispatch to command handler
bin/gbrain call <tool> '<json>'    # raw tool call (GL pattern)
bin/gbrain --tools-json            # tool discovery for Claude Code
bin/gbrain pipe                    # JSONL pipe mode for streaming
```

### Command reference 命令引用

```
gbrain get <slug>                          # read a page by slug
gbrain put <slug> [< file.md]             # write/update a page (stdin or file)
gbrain search <query>                      # FTS5 full-text search
gbrain query <question>                    # semantic search → ranked results
gbrain ingest <file> [--type meeting|article|doc|conversation]
                                           # ingest a source document
gbrain link <from-slug> <to-slug> [--context "..."]
                                           # create cross-reference
gbrain unlink <from-slug> <to-slug>        # remove cross-reference
gbrain tags <slug>                         # list tags for a page
gbrain tag <slug> <tag>                    # add tag
gbrain untag <slug> <tag>                  # remove tag
gbrain timeline <slug>                     # show timeline entries
gbrain timeline-add <slug> --date YYYY-MM-DD --summary "..." [--source "..."] [--detail "..."]
                                           # add structured timeline entry
gbrain backlinks <slug>                    # show pages linking TO this slug
gbrain list [--type person] [--tag yc-alum] [--limit 50]
                                           # list pages with filters
gbrain stats                               # brain statistics
gbrain export [--dir ./export/]            # export to markdown files
gbrain import <dir>                        # import from markdown directory
gbrain embed [<slug>|--all]                # generate/regenerate embeddings
gbrain serve                               # start MCP server (stdio)
gbrain call <tool> '<json>'                # raw tool call
gbrain --tools-json                        # tool discovery JSON
gbrain pipe                                # JSONL pipe mode
gbrain version                             # version info
gbrain init [path]                         # create a new brain.db
```

### CLI architecture CLI 架构

```
bin/gbrain                    # compiled Bun binary (~10MB)
  ├── src/cli.ts              # argument parser + command dispatcher
  ├── src/commands/            # one file per command
  │   ├── get.ts
  │   ├── put.ts
  │   ├── search.ts
  │   ├── query.ts
  │   ├── ingest.ts
  │   ├── link.ts
  │   ├── tags.ts
  │   ├── timeline.ts
  │   ├── list.ts
  │   ├── stats.ts
  │   ├── export.ts
  │   ├── import.ts
  │   ├── embed.ts
  │   ├── serve.ts
  │   └── call.ts
  ├── src/core/               # shared library
  │   ├── db.ts               # database connection + helpers
  │   ├── fts.ts              # FTS5 search logic
  │   ├── embeddings.ts       # vector embedding + cosine similarity
  │   ├── markdown.ts         # frontmatter parsing, content splitting
  │   ├── links.ts            # link extraction + resolution
  │   └── migrate.ts          # markdown directory → SQLite migration
  └── src/mcp/                # MCP server
      └── server.ts           # stdio MCP server exposing tools
```

### Output format 输出格式

- Default: plain text / markdown (human-readable, Claude-friendly)  
	默认：纯文本 / 标记（可读，Claude 友好）
- `--json`: JSON output for programmatic use  
	`--json` ：用于编程的 JSON 输出
- `gbrain pipe`: JSONL streaming mode (one JSON object per line)  
	`gbrain pipe` ：JSONL 流媒体模式（每行一个 JSON 对象）
- `gbrain --tools-json`: tool discovery format (compatible with Claude Code tool use)  
	`gbrain --tools-json` ：工具发现格式（兼容 Claude Code 工具使用）

### Database location 数据库位置

Default: `./brain.db` in current directory. Override with:  
默认设置：当前目录中的 `./brain.db` 。覆盖如下：

- `GBRAIN_DB` environment variable  
	`GBRAIN_DB` 环境变量
- `--db /path/to/brain.db` flag  
	`--db /path/to/brain.db` 标志

### Example session 示例会话

```
# Import existing brain
$ gbrain import /data/brain/
Importing 7,471 files...
  people: 1,222 pages
  companies: 847 pages
  deals: 234 pages
  ...
  links: 14,329 cross-references extracted
  raw_data: 892 sidecar files loaded
  timeline_entries: 23,441 entries parsed
Done. brain.db: 487MB (with embeddings: 1.2GB)
Validation: 7,471 files → 7,471 pages ✓

# Search
$ gbrain search "River AI"
people/ali-partovi.md (score: 12.3)
  ...River AI board member since 2024...
companies/river-ai.md (score: 45.7)
  ...River AI is building...

# Semantic query
$ gbrain query "who knows Jensen Huang?"
Searching 7,471 pages (FTS5 + vector)...
  people/ali-partovi.md — mentioned NVIDIA partnership
  people/ilya-sutskever.md — co-presented at NeurIPS
  people/marc-andreessen.md — board connection via Meta
  ...

# Read a page
$ gbrain get pedro-franceschi
---
title: Pedro Franceschi
type: person
...
---
# Pedro Franceschi
> Co-founder and CEO of Brex. YC alum...

# Update a page
$ cat updated-pedro.md | gbrain put people/pedro-franceschi

# Check stats
$ gbrain stats
Pages:           7,471
  people:        1,222
  companies:       847
  deals:           234
  yc:              156
  ...
Links:          14,329
Tags:            8,892
Raw data:          892
Timeline entries: 23,441
Embeddings:     41,203 chunks
DB size:         1.2GB

# Start MCP server
$ gbrain serve
GBrain MCP server running (stdio)
Tools: search, get, put, ingest, link, query, timeline, tags, list, stats
```

---

## 4\. MCP Server 4. MCP 服务器

### Transport 交通

Stdio (standard MCP). The client spawns `gbrain serve` as a subprocess and communicates via stdin/stdout JSON-RPC.  
Stdio（标准 MCP）。客户端生成 `gbrain` 作为子进程，并通过 stdin/stdout JSON-RPC 通信。

### Configuration 配置

Claude Code `~/.claude/mcp.json`:  
Claude Code `~/.claude/mcp.json` ：

```
{
  "mcpServers": {
    "gbrain": {
      "command": "gbrain",
      "args": ["serve", "--db", "/path/to/brain.db"]
    }
  }
}
```

### Tools exposed 暴露的工具

| Tool 工具 | Description 描述 | Parameters 参数 |
| --- | --- | --- |
| `brain_search` | FTS5 full-text search FTS5 全文检索 | `{ query: string, type?: string, limit?: number }` |
| `brain_query` | Semantic search (FTS5 + vector)   语义搜索（FTS5 + 矢量） | `{ question: string, limit?: number }` |
| `brain_get` | Read a page by slug   按蛞蝓读一页 | `{ slug: string }` |
| `brain_put` | Write/update a page 写/更新页面 | `{ slug: string, content: string }` or `{ slug: string, compiled_truth?: string, timeline_append?: string, frontmatter?: object }` `{ slug: string, content: string }` 或 `{ slug: string, compiled_truth?: string, timeline_append?: string, frontmatter?: object }` |
| `brain_ingest` | Ingest a source document   导入源文档 | `{ content: string, source_type: string, source_ref: string }` |
| `brain_link` | Create cross-reference 创建交叉引用 | `{ from: string, to: string, context?: string }` |
| `brain_timeline` | Get timeline entries 获取时间线条目 | `{ slug: string, limit?: number }` |
| `brain_timeline_add` | Add timeline entry 添加时间线条目 | `{ slug: string, date: string, summary: string, source?: string, detail?: string }` |
| `brain_tags` | List tags for a page   页面列表标签 | `{ slug: string }` |
| `brain_tag` | Add/remove tag 添加/移除标签 | `{ slug: string, tag: string, remove?: boolean }` |
| `brain_list` | List pages with filters   带有筛选功能的列表页面 | `{ type?: string, tag?: string, limit?: number }` |
| `brain_backlinks` | Pages linking to a slug   链接到蛞蝓的页面 | `{ slug: string }` |
| `brain_stats` | Brain statistics 脑统计 | `{}` |
| `brain_raw` | Read/write raw enrichment data   读写原始富集数据 | `{ slug: string, source?: string, data?: object }` |

### Resources exposed 资源暴露

| Resource 资源 | URI pattern URI 模式 | Description 描述 |
| --- | --- | --- |
| Page 页面 | `brain://pages/{slug}` | Full page content as markdown   全页内容作为 markdown |
| Index 索引 | `brain://index` | All page slugs grouped by type   所有按类型分组的页面字块 |

### Prompts exposed 提示

| Prompt 提示 | Description 描述 |
| --- | --- |
| `brain_briefing` | Compile a briefing from current brain state   根据当前脑状态整理简报 |
| `brain_ingest_meeting` | Guide for ingesting a meeting transcript   会议文字记录获取指南 |

---

## 5\. Skills (Fat Markdown) 5. 技能（胖减价）

Skills live in `skills/` at the repo root. Each is a standalone markdown file that Claude Code reads and follows.  
技能存在于 `技能/` 仓库根源。每个都是独立的 markdown 文件，Claude Code 会读取并执行它。

### skills/ingest/SKILL.md 技能/摄取/SKILL.md

```
---
name: gbrain-ingest
description: |
  Ingest meetings, articles, docs, and conversations into the brain.
  Follows the compiled truth + timeline architecture: update existing
  pages with new info, create pages for new entities, maintain cross-references.
---

# Ingest Skill

## Workflow

1. **Read the source.** Meeting transcript, article, document, conversation log.
   Identify: participants, companies, topics, decisions, action items.

2. **For each entity mentioned:**
   - \`gbrain get <slug>\` — does a page exist?
   - **If yes:** Read current compiled_truth. Rewrite State section with new info.
     Append to timeline. \`gbrain put <slug>\` with updated content.
   - **If no:** Create page using the appropriate template from schema.
     \`gbrain put <slug>\` with new content.

3. **Extract and create links.**
   - For every entity-to-entity reference, \`gbrain link <from> <to> --context "..."\`.
   - Links are bidirectional in meaning but stored directionally. Create both if both pages exist.

4. **Parse timeline entries.**
   - For each datable event in the source:
     \`gbrain timeline-add <slug> --date YYYY-MM-DD --summary "..." --source "meeting/123"\`

5. **Log the ingest.**
   - The system auto-logs to ingest_log. Verify with \`gbrain stats\`.

6. **Handle raw data.**
   - If the source includes structured data (API responses, JSON), store via
     \`gbrain call brain_raw '{"slug":"...","source":"meeting","data":{...}}'\`

## Entry criteria

Not everything gets a page. The bar:
- Anyone Garry met 1:1 or in a small group: YES
- YC staff, partners, active batch founders: YES
- Companies discussed in deal context: YES
- Casual mentions with no substance: NO
- Create the page only if Garry benefits from its existence.

## Quality rules

- Executive summary (blockquote at top) must be updated to reflect latest state
- State section gets REWRITTEN, not appended to
- Timeline is append-only, reverse-chronological (newest first)
- Open Threads: add new items, remove resolved ones (move to timeline)
- Every wiki link uses relative path format: [Name](../people/name.md)
```

### skills/query/SKILL.md 技能/查询/SKILL.md

```
---
name: gbrain-query
description: |
  Answer questions from the brain using FTS5 + semantic search + structured queries.
  Synthesize across multiple pages. Cite sources.
---

# Query Skill

## Strategy: Three-layer search

1. **FTS5 keyword search** — \`gbrain search "<query>"\` — fast, exact matches.
   Best for: names, company names, specific terms.

2. **Semantic vector search** — \`gbrain query "<question>"\` — meaning-based.
   Best for: "who knows X?", "what's our thesis on Y?", conceptual questions.

3. **Structured queries** — \`gbrain list --type person --tag yc-alum\` +
   \`gbrain backlinks <slug>\` — relational navigation.
   Best for: "all YC founders in batch W25", "who links to Jensen Huang?"

## Workflow

1. Decompose the question into search strategies.
2. Run FTS5 search for key terms.
3. Run semantic query for the full question.
4. Merge and deduplicate results.
5. For top results, \`gbrain get <slug>\` to read full pages.
6. Synthesize answer with citations: "[Pedro Franceschi](people/pedro-franceschi)"
7. If the answer is valuable enough to keep, consider creating a new page.

## Ranking heuristic

- FTS5 score × 0.4 + vector similarity × 0.6 = combined score
- Boost pages with type matching the question intent (+0.2 for person queries hitting person pages)
- Boost pages updated in last 30 days (+0.1)
- Penalize pages with score/skill < 2 in frontmatter (-0.1)

## When you don't know

Say so. "The brain doesn't have info on X" is better than hallucinating.
Suggest enrichment: "Want me to research X via Happenstance/Crustdata and add them?"
```

### skills/maintain/SKILL.md 技能/维护/技能.md

```
---
name: gbrain-maintain
description: |
  Periodic brain maintenance. Find contradictions, stale info, orphan pages,
  missing cross-references. Keep the knowledge graph healthy.
---

# Maintain Skill

## Lint checks (run every few days)

### 1. Contradictions
- Compare State sections across linked pages
- Flag: Page A says "CEO of X" but Page B says "left X in 2025"
- Resolution: check timeline entries for latest evidence, update the stale page

### 2. Stale info
- \`gbrain list --type person\` → for each, check if compiled_truth references
  dates > 6 months old without newer timeline entries
- Flag pages where the State section hasn't been updated but timeline has new entries
- These need their compiled_truth rewritten from latest timeline evidence

### 3. Orphan pages
- \`gbrain list\` → for each, \`gbrain backlinks <slug>\`
- Pages with zero inbound links are orphans
- Either add links from related pages or flag for potential deletion

### 4. Missing cross-references
- Scan compiled_truth for mentions of known page titles that aren't linked
- "Pedro Franceschi mentioned Brex" but no link to companies/brex → add link

### 5. Dead links
- For each link in the links table, verify both pages still exist
- Remove links to deleted pages

### 6. Open thread audit
- Pages with Open Threads items older than 30 days → flag for review
- Resolved items still in Open Threads → move to timeline

### 7. Tag consistency
- List all unique tags. Flag near-duplicates: "yc-alum" vs "yc_alum" vs "yc alum"
- Normalize tag format: lowercase, hyphens

### 8. Embedding freshness
- Pages updated since last embedding generation need re-embedding
- \`gbrain embed --stale\` to find and re-embed outdated pages

## Output

Generate a maintenance report as a source page:
\`gbrain put sources/maintenance-YYYY-MM-DD\` with findings and actions taken.
```

### skills/enrich/SKILL.md

```
---
name: gbrain-enrich
description: |
  Enrich person and company pages from external sources.
  Crustdata, Happenstance, Exa, Captain (Pitchbook). Validation rules enforced.
---

# Enrich Skill

## Sources

| Source | Best for | Cost |
|--------|----------|------|
| Crustdata | LinkedIn profile data (90+ fields) | API key |
| Happenstance | Career history, network search | 1-2 credits/call |
| Exa | Web search, articles, mentions | API key |
| Captain/Pitchbook | Company financials, deals, investors | API key |

## Person enrichment workflow

1. **Find LinkedIn URL** — check existing page frontmatter, Google Contacts, or Happenstance search.

2. **Hit Crustdata** — \`GET /screener/person/enrich?linkedin_profile_url=...\`
   - Auth: \`Token\` (NOT Bearer!)
   - Returns: name, title, location, headline, summary, skills, work history, education, twitter, email

3. **Validate before writing:**
   - Connection count < 20 → likely wrong person. Save to raw_data with validation flag, don't update page.
   - Name mismatch (different last name) → skip.
   - Obviously joke profiles → skip.

4. **Store raw data** — \`gbrain call brain_raw '{"slug":"people/name","source":"crustdata","data":{...}}'\`

5. **Distill to page** — Update compiled_truth with:
   - Location, current title, company, headline
   - Education (one line)
   - Career arc (condensed: "Auctomatic → YC Partner → Triplebyte CEO")
   - Top 3-5 skills
   - Twitter handle, LinkedIn URL

6. **DO NOT dump full data into the page.** 50 skills, 10 job descriptions → stays in raw_data only.

## Company enrichment workflow

1. **Captain API** — Search by domain, get bio, financing, investors.
2. **Crustdata** — Company search for social analytics, employee data.
3. **Store raw** → distill highlights → update page State section.

## Batch rules

- Checkpoint every 20 items to state file
- Exponential backoff on 429s (10s → 20s → 40s → ... → 5min cap)
- Dry-run mode: \`--dry-run\` shows what would be enriched without API calls
- Never redo already-enriched pages (check raw_data table for existing source entries)
```

### skills/briefing/SKILL.md 技能/简报/SKILL.md

```
---
name: gbrain-briefing
description: |
  Compile a daily briefing from brain state plus real-time sources.
  What changed, what's coming, who's waiting, what needs attention.
---

# Briefing Skill

## Briefing structure

1. **Calendar** — Today's meetings from external calendar source.
   For each meeting: pull brain pages for participants, surface key context.

2. **Active deals** — \`gbrain list --type deal --tag active\`
   State + deadlines + what's changed since last briefing.

3. **Open threads** — Scan pages for Open Threads with time-sensitive items.
   Sort by urgency.

4. **Recent brain changes** — \`gbrain list\` sorted by updated_at, last 24h.
   What was updated, what was ingested, what's new.

5. **People in play** — People pages updated in last 7 days with score ≥ 3.
   Quick status for each.

6. **Stale alerts** — Pages flagged by maintain skill as needing attention.

## Output

Write briefing to \`sources/briefing-YYYY-MM-DD\` in the brain.
Return formatted markdown suitable for Telegram delivery.
```

---

## 6\. Migration Plan 6. 移民计划

### From /data/brain/ (7,471 files, 2.3GB) → brain.db来自 /data/brain/（7,471 个文件，2.3GB）→ brain.db

The migration is implemented as `gbrain import <dir>`. Here's the exact algorithm:  
迁移以 `gbrain import 的<dir>` 形式实施。具体算法如下：

### Step 1: Scan directory 步骤1：扫描目录

```
// Recursively find all .md files, excluding schema.md, index.md, log.md, README.md
// Map directory → type: people/ → "person", companies/ → "company", etc.
const typeMap: Record<string, string> = {
  'people': 'person',
  'companies': 'company',
  'deals': 'deal',
  'yc': 'yc',
  'civic': 'civic',
  'projects': 'project',
  'concepts': 'concept',
  'sources': 'source',
  'media': 'media',
  'meetings': 'source',
  'programs': 'source',
};
```

### Step 2: Parse each file步骤2：解析每个文件

```
function parseMarkdownFile(content: string, filePath: string) {
  // 1. Extract YAML frontmatter (between first --- and second ---)
  const frontmatterMatch = content.match(/^---\n([\s\S]*?)\n---\n([\s\S]*)$/);
  const frontmatter = yaml.parse(frontmatterMatch[1]);
  const body = frontmatterMatch[2];

  // 2. Split body at first horizontal rule (--- on its own line, after frontmatter)
  //    This separates compiled_truth from timeline
  const hrIndex = body.search(/\n---\n/);
  let compiledTruth: string;
  let timeline: string;

  if (hrIndex !== -1) {
    compiledTruth = body.substring(0, hrIndex).trim();
    timeline = body.substring(hrIndex + 5).trim();  // skip \n---\n
  } else {
    compiledTruth = body.trim();
    timeline = '';
  }

  // 3. Extract slug from file path
  //    /data/brain/people/pedro-franceschi.md → "people/pedro-franceschi"
  const slug = filePath.replace(/\.md$/, '');

  return { slug, frontmatter, compiledTruth, timeline };
}
```

### Step 3: Extract links 步骤3：提取链接

```
// Parse wiki-style links: [Display Text](../people/name.md)
// Convert to page slugs: "people/name"
const linkRegex = /\[([^\]]+)\]\((\.\.\/)?([\w\/-]+)\.md\)/g;
// For each match, record: from_slug, to_slug, surrounding sentence as context
```

### Step 4: Extract timeline entries步骤4：提取时间线条目

```
// Parse timeline lines: - **YYYY-MM-DD** | Source — Summary. Detail.
const timelineRegex = /^- \*\*(\d{4}-\d{2}-\d{2})\*\*\s*\|\s*([^—]+)—\s*(.+)$/gm;
// Each match → { date, source, summary }
// Multi-line detail (indented continuation) → detail field
```

### Step 5: Load raw data sidecars步骤5：加载原始数据边车

```
// For people/pedro-franceschi.md, check people/.raw/pedro-franceschi.json
// If exists, parse JSON and store each source key as a separate raw_data row
// { "sources": { "crustdata": {...}, "happenstance": {...} } }
// → raw_data rows: (page_id, "crustdata", JSON, fetched_at), (page_id, "happenstance", JSON, fetched_at)
```

### Step 6: Extract tags 步骤6：提取标签

```
// From frontmatter.tags array
// e.g. tags: [yc-alum, founder, ai] → 3 rows in tags table
```

### Step 7: Insert into SQLite步骤 7：插入 SQLite

```
// Use a transaction for the entire import
db.exec('BEGIN TRANSACTION');

// Insert pages, get IDs
// Insert tags
// Resolve link slugs → page IDs, insert links
// Insert timeline entries
// Insert raw data
// Log the import in ingest_log

db.exec('COMMIT');
```

### Step 8: Generate embeddings步骤8：生成嵌入

```
// For each page, chunk the compiled_truth + timeline
// Chunk strategy: split on ## headers (section-level)
// Each chunk → call embedding API → store in page_embeddings
// This is the slowest step. ~7,500 pages × ~3 chunks avg = ~22,500 API calls
// At $0.02/1M tokens with text-embedding-3-small, total cost ~$0.50
// Parallelize with 10 concurrent requests, rate limit to 3,000 RPM
```

### Step 9: Validate 第九步：验证

```
// Count pages in DB vs files on disk — must match
// Count links vs parsed wiki links — must match
// Spot-check 10 random pages: export → diff against original file
// Report any discrepancies
```

### Step 10: Ingest special files步骤10：导入特殊文件

```
// index.md → config table as 'original_index'
// log.md → parse entries into ingest_log
// schema.md → config table as 'original_schema'
```

### Round-trip: gbrain export往返：gbrain export

The export command reconstructs the original directory structure:  
导出命令重建了原始目录结构：

```
function exportPage(page: Page): string {
  // 1. Reconstruct YAML frontmatter from frontmatter JSON
  const yaml = stringifyYaml(JSON.parse(page.frontmatter));

  // 2. Reconstruct body
  let body = page.compiled_truth;
  if (page.timeline) {
    body += '\n\n---\n\n' + page.timeline;
  }

  // 3. Combine
  return \`---\n${yaml}---\n\n${body}\n\`;
}

// Write to: <export-dir>/<slug>.md
// Reconstruct .raw/ sidecars from raw_data table
// Generate index.md from page list
// Validate: diff against original import source
```

---

## 7\. Architecture Diagram 7. 架构图

```
╔══════════════════════════════════════════════════════════════╗
║                      CONSUMERS                               ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  Claude Code          Wintermute        Any MCP Client       ║
║  (via MCP)            (via MCP/CLI)     (via MCP)            ║
║       │                    │                 │               ║
║       └────────┬───────────┘                 │               ║
║                │                             │               ║
║     ┌──────────▼───────────┐    ┌────────────▼──────────┐   ║
║     │   MCP Server         │    │   CLI                  │   ║
║     │   (stdio transport)  │    │   bin/gbrain           │   ║
║     │   gbrain serve       │    │   compiled Bun binary  │   ║
║     └──────────┬───────────┘    └────────────┬──────────┘   ║
║                │                             │               ║
║                └────────────┬────────────────┘               ║
║                             │                                ║
║                  ┌──────────▼──────────┐                     ║
║                  │    gbrain-core      │                     ║
║                  │    (TypeScript)     │                     ║
║                  │                     │                     ║
║                  │  ┌───────────────┐  │                     ║
║                  │  │ db.ts         │  │                     ║
║                  │  │ fts.ts        │  │                     ║
║                  │  │ embeddings.ts │  │                     ║
║                  │  │ markdown.ts   │  │                     ║
║                  │  │ links.ts      │  │                     ║
║                  │  │ migrate.ts    │  │                     ║
║                  │  └───────────────┘  │                     ║
║                  └──────────┬──────────┘                     ║
║                             │                                ║
║                  ┌──────────▼──────────┐                     ║
║                  │     SQLite DB       │                     ║
║                  │     brain.db        │                     ║
║                  │                     │                     ║
║                  │  ┌──────────────┐   │                     ║
║                  │  │ pages        │   │                     ║
║                  │  │ page_fts     │   │                     ║
║                  │  │ page_embed.  │   │                     ║
║                  │  │ links        │   │                     ║
║                  │  │ tags         │   │                     ║
║                  │  │ raw_data     │   │                     ║
║                  │  │ timeline_ent.│   │                     ║
║                  │  │ ingest_log   │   │                     ║
║                  │  │ config       │   │                     ║
║                  │  └──────────────┘   │                     ║
║                  └─────────────────────┘                     ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║                      SKILLS (Fat Markdown)                   ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  skills/ingest/SKILL.md    — meeting/doc/article ingestion   ║
║  skills/query/SKILL.md     — search + synthesis              ║
║  skills/maintain/SKILL.md  — lint, contradictions, orphans   ║
║  skills/enrich/SKILL.md    — Crustdata/Happenstance/Exa      ║
║  skills/briefing/SKILL.md  — daily briefing compilation      ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### Data flow: Ingest 数据流：导入

```
Source document (meeting notes, article, transcript)
    │
    ▼
gbrain ingest (or brain_ingest MCP tool)
    │
    ├─→ Parse entities, decisions, relationships
    │
    ├─→ For each entity:
    │     ├─ gbrain get <slug>  →  exists? update compiled_truth
    │     └─ doesn't exist?     →  gbrain put <slug> (create)
    │
    ├─→ gbrain link (cross-references)
    │
    ├─→ gbrain timeline-add (structured entries)
    │
    ├─→ gbrain embed <slug> (update vectors)
    │
    └─→ ingest_log entry (automatic)
```

### Data flow: Query 数据流：查询

```
"Who knows Jensen Huang?"
    │
    ▼
gbrain query
    │
    ├─→ FTS5: search for "Jensen Huang" → ranked page list
    │
    ├─→ Vector: embed question → cosine similarity → ranked chunks
    │
    ├─→ Merge + deduplicate + re-rank
    │
    ├─→ For top results: gbrain get <slug> → full page content
    │
    └─→ Return: ranked pages with relevant excerpts
```

---

## 8\. Tech Stack 8. 技术栈

| Component 组成部分 | Choice 选择 | Why 为什么 |
| --- | --- | --- |
| Runtime 播放时间 | **Bun 很好** | Same as GStack. Compiled binary via `bun build --compile`. Native SQLite, native TypeScript. No `node_modules` at runtime.   和 GStack 一样。通过 bun 构建编译二进制—— `  编译  ` 。原生 SQLite，原生 TypeScript。运行时没有 `任何 node_modules` 。 |
| Database 数据库 | **SQLite via bun:sqlite SQLite via bun：sqlite** | Built into Bun. No native addons. No `better-sqlite3`. `new Database("brain.db")`.   内置于 Bun 中。没有原生插件。没有 `比 Better-sqlite3` 更好。 ` 新数据库（“brain.db”）` 。 |
| Full-text search 全文检索 | **FTS5** | Built into SQLite. Porter stemmer + unicode61 tokenizer. Handles 100K+ documents easily.   集成在 SQLite 里。Porter stemmer + unicode61 tokenizer.轻松处理 10 万+文档。 |
| Vector search 向量搜索 | **Float32 blobs + JS cosine similarity   Float32 blobs + JS 余弦相似度** | Zero native extensions. Store embeddings as raw Float32Array bytes. Cosine similarity in ~10 lines of TypeScript. Fast enough for <100K vectors. (See Open Questions for sqlite-vec discussion.)   没有原生扩展。嵌入以原始 Float32Array 字节形式存储。TypeScript ~10 行余弦相似度。速度足够<10万向量。（关于 sqlite-vec 的讨论，请参见开放问题。） |
| Embeddings 嵌入 | **OpenAI text-embedding-3-small** (configurable)   **OpenAI text-embedding-3-small** （可配置） | 1536 dimensions, $0.02/1M tokens. Configurable via config table — can swap to Voyage, nomic-embed, or any provider.   1536 个尺寸，0.02 美元/100 万代币。可以通过配置表配置——可以切换到 Voyage、nomic-embed 或任何供应商。 |
| MCP | **@modelcontextprotocol/sdk** | Official MCP SDK. Stdio transport.   官方 MCP SDK。市政交通。 |
| Markdown 折扣 | **unified/remark + gray-matter   统一/备注+灰质** | Frontmatter parsing (gray-matter), markdown AST for link extraction (remark-parse). Battle-tested, well-maintained.   前置物解析（灰质解析），标记下 AST（标记解析）用于链接提取。经过实战考验，维护良好。 |
| YAML | **yaml** (npm) **亚马尔大都会联盟** （NPM） | YAML 1.2 compliant. For frontmatter round-tripping.   符合 YAML 1.2 标准。用于前述题的来回操作。 |

### Build 建造

```
# Development
bun run src/cli.ts -- get people/pedro-franceschi

# Compile
bun build --compile --outfile bin/gbrain src/cli.ts

# Test
bun test

# Install globally
cp bin/gbrain /usr/local/bin/gbrain
```

### Dependencies (minimal) 依赖关系（最小）

```
{
  "name": "gbrain",
  "version": "0.1.0",
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "gray-matter": "^4.0.3",
    "yaml": "^2.4.0"
  },
  "devDependencies": {
    "bun-types": "latest"
  }
}
```

No remark needed at build time — link extraction uses regex (faster, simpler for wiki-link patterns). gray-matter handles frontmatter. Everything else is Bun built-ins.  
构建时无需注释——链接提取使用正则表达式（对维基链接模式更快、更简单）。灰质负责前置。其他都是 Bun 内置的。

---

## 9\. What Makes This Different9. 这有什么不同

|  | Obsidian 黑曜石 | Notion 概念 | RAG frameworks RAG 框架 | GBrain 斯旺西 |
| --- | --- | --- | --- | --- |
| GUI | Electron app Electron 应用 | Web app 网页应用 | N/A 无 | None. CLI + MCP.   没有。CLI+MCP。 |
| Storage 存储 | Markdown files Markdown 文件 | Cloud DB 云数据库 | External vector store 外部向量存储 | Single SQLite file 单一 SQLite 文件 |
| Search 搜索 | Plugin-based 基于插件 | Cloud search 云搜索 | Vector only 仅载量 | FTS5 + vector + structured   FTS5 + 向量 + 结构化 |
| AI integration 人工智能集成 | Plugin marketplace 插件市场 | Built-in AI 内置人工智能 | Framework-dependent 依赖框架 | MCP native. Any client.   MCP 本地人。任何客户。 |
| Data ownership 数据所有权 | Local files 本地文件 | SaaS lock-in SaaS 锁定 | Depends 看情况 | Single file. You own it.   单列。你拥有它。 |
| Intelligence 情报 | In plugins (JS) 在插件（JS）中 | In platform 站台内 | In application code 在应用代码中 | In skills (markdown). Fat skills, thin code.   技能（折扣）。技术粗，代码薄弱。 |
| Knowledge model 知识模型 | Flat notes + links   降音符 + 链接 | Pages + databases 页面+数据库 | Documents + chunks 文档 + 区块 | Compiled truth + timeline. Above/below the line.   汇编的真相+时间线。上线/下线。 |
| Scale 楼梯 | Fine to ~10K files   可以到 ~10K 文件 | Fine 好吧 | Depends on vector DB   这取决于矢量数据库 | SQLite handles millions of rows   SQLite 处理数百万行 |
| Git-friendly 对 git 友好 | Yes (it's files) 是的（是文件） | No 不 | No 不 | Via export (escape hatch). DB itself needs no git.   通过出口（逃生舱口）。数据库本身不需要 git。 |

**The core insight:** GBrain is not a note-taking app. It's a **compiled knowledge graph** with structured workflows, maintained by AI agents, queryable by any MCP client. The intelligence lives in fat markdown skills, not in application code. Claude Code reads `ingest/SKILL.md` and knows exactly how to process a meeting transcript into cross-referenced, timeline-annotated brain pages — without any of that logic being coded into the binary.  
**核心见解：** GBrain 不是一个笔记应用。它是一个 **汇编好的知识图谱** ，带有结构化的工作流，由 AI 代理维护，任何 MCP 客户端都可以查询。智能存在于丰厚的折扣技能中，而非应用代码。Claude Code 读取 `ingest/SKILL.md` ，知道如何将会议记录处理成交叉引用、时间线注释的脑中页面——而这些逻辑不会被编码进二进制。

---

## 10\. Open Questions 10. 开放式问题

### sqlite-vec vs pure JS cosine similaritysqlite-vec 与纯 JS 余弦相似度

**Option A: sqlite-vec extension  
选项 A：sqlite-vec 扩展**

- Pros: 10-100x faster vector search, native SQL integration (`SELECT * FROM page_embeddings WHERE embedding MATCH ?`), index support (IVF/HNSW possible)  
	优点：矢量搜索快 10-100 倍，原生 SQL 集成（ `SELECT * FROM page_embeddings WHERE embedding MATCH ?` ），支持索引（可试管婴儿/HNSW）
- Cons: Native extension. Must compile or download for each platform. Bun's native module support is improving but not guaranteed. Additional install step.  
	缺点：原生扩展。必须针对每个平台编译或下载。Bun 的原生模块支持正在提升，但并不保证一定。额外的安装步骤。

**Option B: Pure JS cosine similarity (recommended for v1)  
选项 B：纯 JS 余弦相似度（推荐用于 v1）**

- Pros: Zero native deps. Works everywhere Bun works. ~10 lines of code. No install friction.  
	优点：没有任何母语能力。Bun 能在哪里都管用。~10 行代码。没有安装摩擦。
- Cons: O(n) full scan. For 50K chunks at 1536 dimensions, a query takes ~200-500ms. Acceptable for personal use.  
	缺点：O（n）全扫描。对于 5 万块、1536 维，查询时间约为 200-500 毫秒。个人使用时可接受。
- Code: load all embeddings into memory on startup (~300MB for 50K chunks × 6KB each), compute cosine similarity in a loop, return top-k.  
	代码：启动时将所有嵌入加载到内存（5 万块×6KB 约 300MB），在循环中计算余弦相似度，返回 top-k。

**Recommendation:** Start with pure JS. It works. Add sqlite-vec as an optional acceleration layer when the brain exceeds 100K chunks or query latency exceeds 1s.  
**推荐：** 从纯 JS 开始。它有效。当大脑超过 10 万块或查询延迟超过 1 时，添加 sqlite-vec 作为可选加速层。

### Embedding model 嵌入模型

**Recommended default:** OpenAI `text-embedding-3-small` (1536 dims, $0.02/1M tokens)  
**推荐默认选项：** OpenAI `text-embedding-3-small` （1536 个 dims，$0.02/1M 代币）

- Configurable via `config` table. The `page_embeddings.model` column tracks which model generated each embedding, allowing mixed models during migration.  
	可通过 `配置` 表进行配置。 `page_embeddings.model` 列跟踪每个嵌入生成的模型，允许迁移过程中混合模型。
- Alternative providers: Voyage AI (`voyage-3`, better for code), local nomic-embed (free, slower, requires local inference).  
	替代提供商：Voyage AI（ `voyage-3` ，代码更优）、本地 nomic-embed（免费，速度较慢，需要本地推理）。
- Config: `gbrain config set embedding_model voyage-3` 配置： `gbrain config set embedding_model voyage-3`

### Chunk strategy 块状策略

**Recommended:** Section-level (`## Header` boundaries)  
**推荐阅读：** 分段级（ `## 头` 部边界）

- Per-page: too coarse. A 5,000-word person page has many distinct topics.  
	每页：太粗糙。一个5000字的个人页面包含许多不同的主题。
- Per-paragraph: too fine. Loses context. Embedding quality drops.  
	每段：太细了。失去了上下文。嵌入高质量滴落。
- Per-section: right balance. Each `## State`, `## Assessment`, `## Timeline` section becomes a chunk. ~200-800 tokens per chunk. Good embedding quality, good retrieval precision.  
	每个部分：平衡。每个 `##状态 ` 、 `##评估 ` 、 `##时间线` 部分都变成一个整体。每个区块有~200-800 个代币。嵌入质量好，检索精度高。
- Fallback for pages without headers: chunk at ~500 token boundaries.  
	无头部页面的备选：区块设在~500标记边界处。

### Timeline entries table: duplicate or replace?时间线条目表：重复还是替换？

**Recommended: Supplement, don't replace.  
推荐：补充剂，不要替代。**

- The `timeline` column in `pages` keeps the full markdown timeline (the source of truth for round-trip export).  
	`页面` 中的 `时间线` 栏保留完整的 Markdown 时间线（往返导出的真实数据来源）。
- The `timeline_entries` table provides structured access (query by date, source, filter).  
	`timeline_entries` 表提供结构化访问（按日期、源、筛选查询）。
- On import: parse the markdown timeline into `timeline_entries` rows.  
	导入时：将 Markdown 时间线解析成 `timeline_entries` 行。
- On export: regenerate timeline markdown from `timeline_entries` if the structured data is richer, otherwise use the `timeline` column as-is.  
	导出时：如果结构化数据更丰富，从 `timeline_entries` 重新生成时间线标记，否则按原样使用 `时间线` 列。
- On add: write to both (append markdown line to `timeline` column + insert `timeline_entries` row).  
	加时：同时写入（将 markdown 行附加到 `时间线` 列 + 插入 `timeline_entries` 行）。

### Multi-brain support 多脑支持

**Recommended: Yes, from day one.  
推荐：是的，从第一天起。**

- Each brain is one `.db` file. `GBRAIN_DB=/path/to/work.db gbrain stats`  
	每个大脑都是一个 `.db` 文件。 `GBRAIN_DB=/path/to/work.db gbrain stats`
- The CLI, MCP server, and all commands work against whichever DB is specified.  
	CLI、MCP 服务器和所有命令都针对指定的数据库工作。
- No application-level complexity needed — just a different file path.  
	不需要应用层级的复杂性——只需不同的文件路径即可。
- Use cases: personal brain, work brain, project-specific brain, shared team brain.  
	使用场景：个人大脑、工作大脑、项目特定大脑、共享团队大脑。

### Real-time sync / file watching实时同步/文件监控

**Recommended: Explicit commands only (v1).  
推荐：仅使用显式命令（v1）。**

- `gbrain import` and `gbrain put` are explicit writes.  
	`Gbrain 导入` 和 `Gbrain Put` 是明确的写入。
- No file watcher. No fsnotify. No daemon sitting in the background.  
	没有文件监控。没有 fsnotify。没有守护灵坐在背景里。
- Rationale: The brain is written by AI agents, not by humans editing markdown in Vim. The agents use the CLI or MCP. There's no "file on disk changed" event to watch for.  
	理由是：大脑是由人工智能代理编写的，而不是由人类在 Vim 中编辑 Markdown。代理使用 CLI 或 MCP。没有需要注意“磁盘文件更改”的事件。
- Future: if someone wants an Obsidian-like editing experience, a `gbrain watch <dir>` command could sync a markdown directory to the DB. But that's v2.  
	未来：如果有人想要类似 Obsidian 的编辑体验，可以用 `gbrain watch <dir>` 命令将 markdown 目录同步到数据库。但那是 v2。

---

## 11\. Repository Structure 11. 仓库结构

```
gbrain/
├── README.md                  # Project overview + quick start
├── CLAUDE.md                  # Claude Code instructions
├── LICENSE                    # MIT
├── package.json
├── tsconfig.json
├── bun.lock
│
├── bin/
│   └── gbrain                 # compiled binary (gitignored, built via bun build)
│
├── src/
│   ├── cli.ts                 # entry point: arg parsing + command dispatch
│   ├── commands/
│   │   ├── get.ts
│   │   ├── put.ts
│   │   ├── search.ts
│   │   ├── query.ts
│   │   ├── ingest.ts
│   │   ├── link.ts
│   │   ├── tags.ts
│   │   ├── timeline.ts
│   │   ├── list.ts
│   │   ├── stats.ts
│   │   ├── export.ts
│   │   ├── import.ts
│   │   ├── embed.ts
│   │   ├── serve.ts
│   │   ├── call.ts
│   │   ├── init.ts
│   │   ├── config.ts
│   │   └── version.ts
│   ├── core/
│   │   ├── db.ts              # Database class, connection, schema init
│   │   ├── fts.ts             # FTS5 search helpers
│   │   ├── embeddings.ts      # embed(), cosineSimilarity(), search()
│   │   ├── markdown.ts        # parseFrontmatter(), splitContent(), renderPage()
│   │   ├── links.ts           # extractLinks(), resolveSlug()
│   │   └── types.ts           # TypeScript interfaces
│   ├── mcp/
│   │   └── server.ts          # MCP server: tool definitions + handlers
│   └── schema.sql             # DDL (embedded in db.ts, also standalone for reference)
│
├── skills/
│   ├── ingest/SKILL.md
│   ├── query/SKILL.md
│   ├── maintain/SKILL.md
│   ├── enrich/SKILL.md
│   └── briefing/SKILL.md
│
├── test/
│   ├── import.test.ts         # round-trip: import → export → diff
│   ├── fts.test.ts            # FTS5 search tests
│   ├── embeddings.test.ts     # vector search tests
│   ├── links.test.ts          # link extraction + resolution
│   └── fixtures/              # sample markdown files for testing
│       ├── person.md
│       ├── company.md
│       └── .raw/person.json
│
└── .github/
    └── workflows/
        └── ci.yml             # bun test + bun build --compile
```

---

## 12\. CLAUDE.md (Ships with Repo)12. CLAUDE.md（带有回收船只）

```
# CLAUDE.md

GBrain is a personal knowledge brain. SQLite + FTS5 + vector embeddings in one file.

## Architecture

Thin CLI + fat skills. The CLI (\`src/cli.ts\`) dispatches commands to handler files in
\`src/commands/\`. The core library (\`src/core/\`) handles database, search, embeddings,
and markdown parsing. Skills (\`skills/\`) are fat markdown files that tell you HOW to
use the tools — ingest meetings, answer queries, maintain the brain, enrich from APIs.

## Key files

- \`src/core/db.ts\` — Database connection, schema initialization, WAL mode
- \`src/core/fts.ts\` — FTS5 search: \`searchFTS(query)\` → ranked results
- \`src/core/embeddings.ts\` — Vector ops: \`embed(text)\`, \`cosineSimilarity(a, b)\`, \`searchSemantic(query)\`
- \`src/core/markdown.ts\` — Parse frontmatter, split compiled_truth/timeline, render pages
- \`src/mcp/server.ts\` — MCP stdio server exposing all tools
- \`src/schema.sql\` — Full SQLite DDL

## Commands

Run \`gbrain --help\` or \`gbrain --tools-json\` for full command reference.

## Testing

\`bun test\` runs all tests. Key test: \`test/import.test.ts\` validates round-trip
(import markdown → export → diff against original). This must always pass.

## Skills

Read the skill files in \`skills/\` before doing brain operations. They contain the
workflows, heuristics, and quality rules for ingestion, querying, maintenance, and
enrichment.

## Build

\`bun build --compile --outfile bin/gbrain src/cli.ts\`
```

---

## 13\. Implementation Order 13. 实施令

For Claude Code to build this in a single session:  
如果用 Claude Code 在一次会话中构建这个功能：

### Phase 1: Foundation (~30 min)第一阶段：基础（~30分钟）

1. `bun init` + package.json + tsconfig.json  
	`bun 初始化 ` + package.json + tsconfig.json
2. `src/core/types.ts` — TypeScript interfaces for Page, Link, Tag, TimelineEntry, etc.  
	`src/core/types.ts` — 用于页面、链接、标签、TimelineEntry 等的 TypeScript 接口。
3. `src/core/db.ts` — Database class. `open()`, `close()`, schema initialization (run DDL), WAL mode.  
	`src/core/db.ts` — 数据库类。 `open（）` 、 `close（）` 、模式初始化（运行 DDL）、WAL 模式。
4. `src/core/markdown.ts` — `parseFrontmatter()`, `splitCompiledTruthAndTimeline()`, `renderPage()`  
	`src/core/markdown.ts` — `parseFrontmatter（）` ， `splitCompiledTruthAndTimeline()` ， `renderPage（）`
5. Basic tests for markdown parsing  
	标记解析的基本测试

### Phase 2: Core commands (~30 min)第二阶段：核心指令（~30分钟）

1. `src/cli.ts` — Argument parser + command dispatch  
	`src/cli.ts` — 参数解析器 + 命令调度
2. `src/commands/init.ts` — Create new brain.db  
	`src/commands/init.ts` — 创建新 brain.db
3. `src/commands/get.ts` — Read page by slug  
	`src/commands/get.ts` — 逐页读取
4. `src/commands/put.ts` — Write/update page (parse markdown → insert/update)  
	`src/commands/put.ts` — 写入/更新页面（解析 markdown→插入/更新）
5. `src/commands/list.ts` — List pages with filters  
	`src/commands/list.ts` — 带过滤器的列表页面
6. `src/commands/stats.ts` — Brain statistics  
	`src/commands/stats.ts` — 大脑统计
7. `src/commands/tags.ts` + `tag.ts` — Tag operations  
	`src/commands/tags.ts` + `tag.ts` — 标签操作
8. `src/commands/link.ts` — Create/read links  
	`src/commands/link.ts` — 创建/读取链接

### Phase 3: Search (~20 min)第三阶段：搜索（~20分钟）

1. `src/core/fts.ts` — FTS5 search logic  
	`src/core/fts.ts` — FTS5 搜索逻辑
2. `src/commands/search.ts` — Full-text search command  
	`src/commands/search.ts` — 全文搜索命令
3. `src/core/embeddings.ts` — embed(), cosineSimilarity(), vector search  
	`src/core/embeddings.ts` — embed（）， cosineSimilarity（）， 向量搜索
4. `src/commands/query.ts` — Semantic search (FTS5 + vector merge)  
	`src/commands/query.ts` — 语义搜索（FTS5 + 向量合并）
5. `src/commands/embed.ts` — Generate/refresh embeddings  
	`src/commands/embed.ts` — 生成/刷新嵌入

### Phase 4: Import/Export (~30 min)第四阶段：进出口（~30分钟）

1. `src/core/links.ts` — Link extraction from markdown  
	`src/core/links.ts` — 从 markdown 提取链接
2. `src/commands/import.ts` — Full migration: scan → parse → insert → validate  
	`src/commands/import.ts` — 完整迁移：扫描→解析→插入→验证
3. `src/commands/export.ts` — Reconstruct markdown directory from DB  
	`src/commands/export.ts` — 从数据库重建 markdown 目录
4. `test/import.test.ts` — Round-trip validation  
	`测试/import.test.ts` — 往返验证

### Phase 5: Timeline + Ingest (~15 min)第五阶段：时间线 + 摄取（~15分钟）

1. `src/commands/timeline.ts` — Read/add timeline entries  
	`src/commands/timeline.ts` — 读取/添加时间线条目
2. `src/commands/ingest.ts` — Source document ingestion  
	`src/commands/ingest.ts` — 源文档导入

### Phase 6: MCP Server (~20 min)第六阶段：MCP 服务器（~20 分钟）

1. `src/mcp/server.ts` — MCP stdio server with all tools  
	`src/mcp/server.ts` — MCP 标准服务器，包含所有工具
2. `src/commands/serve.ts` — Start MCP server  
	`src/commands/serve.ts` — 启动 MCP 服务器
3. `src/commands/call.ts` — Raw tool call (GL pattern)  
	`src/commands/call.ts` — 原始工具调用（GL 模式）

### Phase 7: Polish (~15 min)第七阶段：波兰语（~15分钟）

1. `src/commands/version.ts`, `src/commands/config.ts`  
	`src/commands/` `version.ts，src/commands/config.ts`
2. `--tools-json` output, `pipe` mode  
	`--tools-json` 输出， ` 管道` 模式
3. Copy skill files to `skills/`  
	把技能文件复制到 `技能上/`
4. Write CLAUDE.md, README.md  
	写信 CLAUDE.md，README.md
5. `bun build --compile`
6. Run full test suite  
	运行完整的测试套件

**Total estimated build time: ~2.5 hours for Claude Code.  
预计总构建时间：Claude Code 约 2.5 小时。**

---

## Timeline 时间线

- **2026-04-05** | Garry asked Wintermute to spec GBrain as open-source project. Inspired by hitting git scaling limits at 7,471 files / 2.3GB in the wiki brain.  
	**2026-04-05** |Garry 要求 Wintermute 将 GBrain 指定为开源项目。灵感来自于在维基大脑中达到 7471 个文件/2.3GB 的 git 缩放限制。
- **2026-04-05** | Spec v1 complete. Schema designed, CLI defined, migration plan detailed, skills drafted, architecture documented. Ready to build.  
	**2026-04-05** |Spec v1 完成。模式设计、命令行定义、详细迁移计划、技能起草、架构文档。准备建造。