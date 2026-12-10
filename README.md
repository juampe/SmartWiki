# SmartWiki

A personal wiki that is built and maintained from Markdown notes (Obsidian),
combining a **deterministic** pipeline with a **local model**.

The idea comes from [LLM Wiki](Tools/LLMWiki.md) (an archived copy of Andrej
Karpathy's gist lives in `Tools/LLMWiki.md`):
instead of retrieving document chunks on every question (RAG), the model
**compiles knowledge once** into a persistent, interconnected, cumulative wiki.
Every new source updates the summaries and the concept/entity pages; every
useful question can be archived as a page. Knowledge is not rediscovered, it is
maintained.

SmartWiki turns that idea into a reproducible, cheap process:

- Mechanical work (scanning, linking, indexing, searching, measuring) is
  deterministic.
- The local model only synthesizes: summaries, key points, entities, topics,
  relations, and answers.
- Everything stays on disk: manifest, cache, and plain Markdown pages.

## Layers

```
Source/                    original notes (immutable)
Wiki/
  <slug>.md                summary per source
  Topics/                  concepts and entities (multiple sources)
  Analyses/                answered and archived questions
  index.md                 knowledge catalog
  log.md                   chronological log
  _sources.md              catalog of source summaries
  _tags.md                 tag index
  _graph.md                graph (hubs, orphans, Mermaid)
  _lint.md / _quality.md   reports
.smartwiki/                manifest, cache, and lock (not versioned)
```

`Source/` is the truth; `Wiki/` is the layer written by the tool. Do not mix the
generated wiki with a manual one: use a dedicated folder (`Wiki/SmartWiki/` in a
real vault).

## Requirements

- Python 3.10+ (tested with 3.14).
- `PyYAML`.
- An OpenAI-compatible endpoint (default `http://localhost:8080/v1`; override
  it in `Tools/smartwiki.yaml`). It is optional: `--no-llm` works without a
  model.

## Quick start

```bash
./Tools/smartwiki doctor          # environment, paths, and endpoint
./Tools/smartwiki metrics         # vault statistics
./Tools/smartwiki ingest --limit 10
./Tools/smartwiki compile --limit 5
./Tools/smartwiki build
./Tools/smartwiki lint --write
./Tools/smartwiki quality --write
./Tools/smartwiki query "what do I know about OpenWrt?"
```

To copy an existing Obsidian vault into `Source/`, keep its folder structure and
exclude `AGENTS.md`, `.obsidian/`, attachments, and the generated wiki itself.

## Commands

| Command | What it does |
|---|---|
| `ingest` | Summarizes each source and creates/updates its page. Resumable. |
| `compile` | Synthesizes topics and entities from the summaries. |
| `build` | Regenerates indexes, tags, graph, and catalog without calling the model. |
| `query` | BM25 search over topics and sources + cited answer. |
| `redact` | Detects (or applies) secret redaction in generated pages. |
| `lint` | Broken links, stale/missing pages, orphans, secrets. |
| `quality` | Heuristic score (0–100) and optional model judge. |
| `metrics` | Notes, words, links, tags, graph, coverage. |
| `graph` | Exports the graph as `json`, `dot`, or `mermaid`. |
| `status` | Summary state and last run. |
| `config` | Resolved configuration (without secrets). |
| `doctor` | Checks paths, permissions, and endpoint. |

Useful options for `ingest` and `compile`:

```bash
--limit N        # process only the first N items
--only 'pattern' # filter by path, title, or topic (repeatable)
--dry-run        # show what would be done
--no-llm         # deterministic result, no model
--force          # ignore cache and manifest
--fail-fast      # abort on the first model failure
```

`ingest` saves the manifest after **every note**, so it can be interrupted with
Ctrl-C and resumed: already processed notes are skipped (`skip_unchanged: true`).
`compile` does the same for topics: it only regenerates those whose sources
changed and passes the current page to the model so it updates it instead of
duplicating it.

## Workflow

1. **Source ingestion.** `ingest` writes one summary per note, updates the
   catalog, and appends a log entry. A model failure does not lose the note: a
   deterministic summary is saved and marked `fallback`.
2. **Knowledge compilation.** `compile` detects recurring topics and entities
   (tags + entities from the summaries), selects the most relevant sources, and
   asks the model for a synthesis page. Pages include key ideas, relations,
   contradictions, open questions, and sources.
3. **Querying.** `query` searches both layers, prioritizes topic pages, and cites
   the sources. With `--save` it archives the answer in `Analyses/` and adds it
   to the index and log.
4. **Maintenance.** `build`, `lint`, `quality`, and `redact` do not use the GPU.

Avoid running the full ingestion from an agent session with many subagents: it
multiplies tokens and GPU hours. Prefer a single sequential process against the
endpoint (or the direct API, as SmartWiki does).

## Configuration

Everything lives in `Tools/smartwiki.yaml`. Paths are relative to `Tools/`.

Environment variables:

```bash
SMARTWIKI_CONFIG=/path/to/another.yaml
SMARTWIKI_BASE_URL=http://host:8080/v1
SMARTWIKI_MODEL=my-model
SMARTWIKI_API_KEY=...
```

The endpoint is normalized automatically: it accepts `host:port`, `.../v1`, or
`.../v1/chat/completions`.

`compile` block:

```yaml
compile:
  min_df: 3                 # a topic must appear in >= N sources
  max_topics: 60
  sources_per_topic: 8
  max_chars: 12000          # total context per topic
  exclude_sources:          # path prefixes that do not feed the wiki
    - "Vacations"
    - "Job Profile"
```

If `Wiki` is called `Sources`, topics are created at the same level
(`Wiki/Topics`). In any other case, they live inside the wiki folder itself.

### Local model

With llama.cpp and a model that supports *thinking* (Qwen3, Qwen4, etc.), it is
best to disable it so JSON stays stable and fast:

```yaml
model:
  extra_body:
    chat_template_kwargs:
      enable_thinking: false
```

For the local Qwen4 `run`, decode was measured at ~36–50 tok/s and ~9–12 s per
medium-sized note (≈450 output tokens). A vault with ~330 notes takes around an
hour in a single pass; retries are cheap because of the cache.

### Output language

`language` controls the language of generated summaries, topics, and answers
(`es`, `en`, …). Page section headings are localized for Spanish and English;
the command-line output is always English.

## Output and conventions

Each source page includes frontmatter (`source`, `source_hash`, `tags`, `model`,
`generated`), a summary, key points, entities, tags, connections, related notes,
and a link to the source.

Each topic or entity page includes `kind` (`concept` or `entity`), `sources`,
`source_count`, `summary`, key ideas, relations, contradictions, open questions,
and the source list. Analysis pages add `question`.

`index.md` is the knowledge catalog: links, a one-line summary, and grouping by
concepts, entities, and analyses. `log.md` is chronological and uses stable
prefixes (`## [date] action | title`), so it can be filtered with `grep`. Both
follow the LLM Wiki convention.

The **schema** for agents lives in `Wiki/SmartWiki/AGENTS.md`: layers,
frontmatter conventions, commands, and editorial rules. It is the equivalent of
the `CLAUDE.md`/`AGENTS.md` proposed by the pattern.

Links to sources point to the original notes in `Source/`, not to the generated
pages: the graph and navigation always lead to the full text. The source catalog
groups by the first meaningful folder (skipping the common wrapper folder, if
any).

## Privacy

Before writing, SmartWiki redacts obvious patterns: private keys,
`password=`/`token=`, emails, IPs, MACs, URLs with credentials, and long hashes.
`redact` checks already generated pages and `--apply` fixes them. `lint` reports
any remaining match as an error. It is still a heuristic: review the output
before publishing it.

## Design

- **Manifest** (`.smartwiki/manifest.json`): hash, slug, metadata, topics,
  analyses, and tokens. The basis for resuming and detecting stale pages.
- **Cache** (`.smartwiki/cache/`): model response indexed by content hash + path
  + title + prompt + model. Including path and title prevents two notes with the
  same text (for example, empty ones) from sharing a result. `compile` caches by
  source signature.
- **Lock** (`.smartwiki/.lock`): prevents two simultaneous processes on the same
  vault.
- **Atomic writes**: pages are never left half-written.
- **Related notes**: deterministic similarity by tags, headings, and IDF, with
  no tokens; it feeds the graph.
- **Deterministic topics**: document frequency (df) of tags and entities, with
  variant merging (`elite dangerous` / `elitedangerous`), generic-term filtering,
  and canonical names taken from the text.

## License

This is a personal project published as a reference. No open-source license is
granted yet; if you want to reuse or redistribute it, open an issue first.
