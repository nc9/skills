# Agent Skills

Portable [agent skills](https://agentskills.io/specification) for specialized tasks — image generation, SEO, research, content, engineering workflow. Works with any skills-compatible coding agent: Claude Code, OpenAI Codex, Cursor, Windsurf, opencode, and others.

Skills extend your agent automatically based on context. Describe what you need; the agent picks the right skill.

## Prerequisites

### uv (Python package manager)

Python-based skills use [uv](https://docs.astral.sh/uv/) for inline-dependency scripts.

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Or via Homebrew
brew install uv
```

### Node (for the `skills` installer)

`npx` ships with Node — install Node 18+ from [nodejs.org](https://nodejs.org/) or via `brew install node` if you don't already have it.

## Installation

Use [`npx skills`](https://github.com/vercel-labs/skills) (by Vercel Labs) to install from this repo.

### Preview available skills

```bash
npx skills add nc9/skills --list
```

### Install to the current project

```bash
# one skill
npx skills add nc9/skills --skill generate-image

# multiple skills
npx skills add nc9/skills --skill generate-image --skill remove-background --skill google-search
```

### Install globally (all projects)

```bash
npx skills add nc9/skills --skill generate-image -g
```

### Target specific agents

`npx skills` auto-detects installed agents, or use `-a` to pick explicitly:

```bash
# Claude Code + Codex + Cursor in one shot
npx skills add nc9/skills --skill generate-image -a claude-code -a codex -a cursor
```

### Install everything, non-interactively (CI/CD)

```bash
npx skills add nc9/skills --all -g -y
```

### Other useful commands

```bash
npx skills list                       # show installed
npx skills update                     # pull latest
npx skills remove generate-image      # uninstall
npx skills find <keyword>             # search
```

Install a single skill from a subpath URL:

```bash
npx skills add https://github.com/nc9/skills/tree/main/generate-image
```

## Skills

### Image & design

| Skill | Description | API |
|---|---|---|
| [generate-image](./generate-image/) | Image generation & editing (OpenAI gpt-image-2.5 default, Gemini 3.1 Flash Image alt) | [OpenAI](https://platform.openai.com/) + [OpenRouter](https://openrouter.ai/) |
| [remove-background](./remove-background/) | AI background removal using BiRefNet | None (local) |
| [generate-favicon](./generate-favicon/) | Favicon / icon set + webmanifest generation | None (local) |
| [animate-svg](./animate-svg/) | Looping animated SVGs via Gemini Pro | [OpenRouter](https://openrouter.ai/) |

### Search & research

| Skill | Description | API |
|---|---|---|
| [google-search](./google-search/) | Google search — web, news, images, videos, places, shopping, scholar, patents | [Serper](https://serper.dev/) |
| [parallel](./parallel/) | Cited web search with domain filters + externally-run deep research reports | [Parallel AI](https://parallel.ai/) |
| [browserbase](./browserbase/) | Fetch pages through proxy + captcha solving | [Browserbase](https://browserbase.com/) |

### SEO & indexing

| Skill | Description | API |
|---|---|---|
| [keyword-research](./keyword-research/) | Keyword ideas, volume, CPC, competition | [DataForSEO](https://dataforseo.com/) |
| [google-indexing](./google-indexing/) | Submit / remove / check URL indexing (Google + Bing) | [Google Cloud](https://console.cloud.google.com/) (free) |
| [google-search-console](./google-search-console/) | Search analytics, URL inspection, sitemaps | [Google Cloud](https://console.cloud.google.com/) (free) |

### Writing & content

| Skill | Description | API |
|---|---|---|
| [humanizer](./humanizer/) | Remove signs of AI writing — 65 patterns, measured detector results, publish gate | None (local) |
| [ai-writing-detector](./ai-writing-detector/) | Detect AI-generated text / plagiarism | [Pangram](https://pangram.cello.so/) |

### Engineering workflow

| Skill | Description | API |
|---|---|---|
| [clickhouse](./clickhouse/) | Operate & evolve ClickHouse — forensics, log retention, compression, MergeTree design, zero-downtime rebuilds | None (local) |
| [commit](./commit/) | Pre-commit workflow — test, lint, format, type-check, atomic commits | None (local) |
| [review](./review/) | Structured code review via OpenAI Codex MCP — 0-5 score, prioritized issues with file:line citations, verification pass; context from GitHub/Linear/Sentry + plans + conversation | [OpenAI](https://platform.openai.com/) (Codex MCP or CLI) |
| [geist-design](./geist-design/) | Modern dev-tool design aesthetic — the Vercel / Linear / Stripe / Resend visual language for premium UI | None (local) |
| [web-ui](./web-ui/) | Principles for building great web app interfaces | None (local) |
| [app-ui](./app-ui/) | Keyboard-first Linear/Attio-style app shells, records, threads, dashboards and cards | None (local) |
| [ci-economy](./ci-economy/) | Fast, diff-scoped CI and merge-queue pipelines with step budgets, test pruning and nightly lanes | None (local) |
| [agent-browser](./agent-browser/) | Browser control via the agent-browser CLI — attach to an existing Chrome over CDP | None (local) |
| [chrome-agents](./chrome-agents/) | One Chrome per project shared with your agents: own profile, fixed CDP port for agent-browser, badged launcher | None (local) |

## Configuration

Skills requiring API keys read from `.env` or environment variables. Set them per project or globally:

```bash
# generate-image, animate-svg (OpenAI SDK direct for gpt-image)
OPENAI_API_KEY=sk-...
OPENROUTER_API_KEY=sk-or-...          # Gemini image + animate-svg

# google-search
SERPER_API_KEY=...

# parallel
PARALLEL_API_KEY=...

# keyword-research
DATAFORSEO_USERNAME=your_email
DATAFORSEO_PASSWORD=your_api_password

# google-indexing, google-search-console
GOOGLE_INDEXING_KEY_FILE=/path/to/service-account-key.json
BING_WEBMASTER_API_KEY=...            # google-indexing Bing submission only

# ai-writing-detector
PANGRAM_API_KEY=...

# browserbase
BROWSERBASE_API_KEY=...
BROWSERBASE_PROJECT_ID=...

# review
OPENAI_API_KEY=sk-...                 # shared with generate-image
```

See each skill's `SKILL.md` for detailed setup.

## Usage

After install, describe what you need:

- "Generate an app icon for my SaaS, purple corner badge"
- "Remove the background from this photo"
- "Find keyword ideas for 'python tutorial'"
- "Search Google for recent AI regulation news"
- "Research the competitive landscape of cloud providers"
- "Fetch the archived version of example.com from 2023"
- "Submit these URLs to Google for indexing"
- "Show top search queries for my site"
- "Write a blog post about WebGPU, humanize the output"
- "Review my changes before I commit"

The agent picks the right skill automatically.

## Development

Cloning this repo to hack on skills? Use the Makefile instead of `npx skills` — it symlinks every skill with a `SKILL.md` into `~/.agents/skills/` (generic) and `~/.claude/skills/` (Claude Code), so edits are picked up live with no reinstall:

```bash
git clone https://github.com/nc9/skills.git && cd skills
make link
```

The target auto-discovers skills via `find`, so new skills are linked automatically on the next `make link`. To add a new skill, create a directory with a `SKILL.md` manifest (see the [spec](https://agentskills.io/specification)) and run `make link` again.

## Links

- [Skills Specification](https://agentskills.io/specification)
- [`npx skills` installer](https://github.com/vercel-labs/skills)
- Agents: [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Codex](https://platform.openai.com/docs/codex), [Cursor](https://docs.cursor.com/), [opencode](https://opencode.ai/), [Windsurf](https://windsurf.com/)
