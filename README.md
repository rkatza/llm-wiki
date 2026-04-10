# LLM Wiki

A personal knowledge base built and maintained by LLMs. Based on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## The Idea

Instead of using RAG to re-derive answers from raw documents on every query, an LLM **incrementally builds and maintains a structured wiki** — interlinked markdown files that compile, cross-reference, and synthesize your sources. Knowledge compounds over time.

You never write the wiki yourself. The LLM writes and maintains all of it. You source material, explore, and ask the right questions.

## Project Structure

```
llm-wiki/
├── AGENTS.md            # Schema: tells the LLM how to operate on the wiki
├── raw/                 # Your source documents (immutable)
│   └── assets/          # Images and attachments from sources
├── wiki/                # LLM-generated markdown pages
│   ├── index.md         # Catalog of all wiki pages
│   ├── log.md           # Chronological record of all operations
│   ├── overview.md      # High-level overview of the knowledge base
│   ├── sources/         # One summary page per ingested source
│   ├── entities/        # Pages for people, orgs, places, etc.
│   └── concepts/        # Pages for ideas, themes, frameworks, etc.
└── README.md
```

### Three Layers

1. **Raw Sources** (`raw/`) — Your curated collection of source documents: articles, papers, images, data files. Immutable — the LLM reads from them but never modifies them.

2. **The Wiki** (`wiki/`) — LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, an overview, a synthesis. The LLM creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent.

3. **The Schema** (`AGENTS.md`) — Tells the LLM how the wiki is structured, what the conventions are, and what workflows to follow. You and the LLM co-evolve this over time.

## Getting Started

### 1. Choose Your LLM Agent

This wiki is designed to work with any LLM coding agent:
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [OpenAI Codex](https://openai.com/index/codex/)
- [Devin](https://devin.ai)
- Or any agent that can read/write files

### 2. Choose Your Viewer (Optional)

[Obsidian](https://obsidian.md/) is recommended for browsing the wiki:
- Graph view shows the shape of your knowledge base
- Backlinks let you navigate connections
- Real-time preview as the LLM edits files

**Obsidian tip:** Open this repo as an Obsidian vault. Set attachment folder to `raw/assets/` in Settings > Files and links.

### 3. Add Your First Source

1. Drop a document (article, paper, notes) into the `raw/` directory
2. Tell your LLM agent: *"Ingest `raw/my-article.md` into the wiki"*
3. The LLM will:
   - Read and summarize the source
   - Create a summary page in `wiki/sources/`
   - Update or create relevant entity/concept pages
   - Update `wiki/index.md`
   - Append an entry to `wiki/log.md`

## Core Operations

### Ingest
Add a source and tell the LLM to process it. A single source might touch 10-15 wiki pages. You can ingest one-at-a-time (recommended for staying involved) or batch many sources at once.

### Query
Ask questions against the wiki. The LLM reads the index, finds relevant pages, and synthesizes answers with citations. Good answers can be filed back into the wiki as new pages — your explorations compound.

### Lint
Periodically ask the LLM to health-check the wiki:
- Contradictions between pages
- Stale claims superseded by newer sources
- Orphan pages with no inbound links
- Missing cross-references
- Concepts mentioned but lacking their own page
- Data gaps that could be filled with a web search

## Tips

- **Web Clipper**: Use [Obsidian Web Clipper](https://obsidian.md/clipper) to convert web articles to markdown and drop them into `raw/`.
- **Download images locally**: Bind a hotkey in Obsidian to download attachments so images are available to the LLM offline.
- **Graph view**: Use Obsidian's graph view to see the shape of your wiki and spot clusters or orphans.
- **Iterate on the schema**: The `AGENTS.md` file is your key configuration. Evolve it as you discover what works for your domain.

## Credits

Based on [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by [Andrej Karpathy](https://karpathy.ai/).
