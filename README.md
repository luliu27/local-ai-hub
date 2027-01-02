# Local AI Hub

Local model management via llama-swap with a Docker sandbox and custom skills.

## Project Structure

```
├── configs/            # llama-swap & pi-docker configuration
│   ├── llama-swap-config.yaml
│   ├── pi-docker-models.json
│   └── pi-blackhole-config.json
├── skills/             # Custom pi-coding-agent skills
│   └── web-to-epub/
├── build-docker.sh       # Build script for all pi-sandbox images (base|coding|learn)
├── Dockerfile.pi.base    # lean base image (pi-coding-agent + core tools)
├── Dockerfile.pi.coding  # base + @tintinweb/pi-subagents + RTK
├── Dockerfile.pi.learn   # base + opencode-engram-learning
├── llamaswap.sh          # llama-swap proxy lifecycle script
├── run-pi.sh             # Docker sandbox launcher with --image, --auth, --sessions, --skills, and --model-conf options
├── .gitignore            # Ignores .pi/ directory (subagent files)
└── README.md
```

## Llama-Swap & Configs

`llamaswap.sh` manages the [llama-swap](https://github.com/jeffrey-lam/llama-swap) proxy server, which runs local llama-server models on demand and swaps between them automatically.

### Usage

```bash
./llamaswap.sh {start|stop|restart|status}
```

- **start** — Launch llama-swap proxy on `127.0.0.1:1235` (loopback-only; clients authenticate with the key `llamaswap`)
- **stop** — Kill the running proxy
- **restart** — Stop then start
- **status** — Check if proxy is running

### Configuration

| File | Purpose |
|------|---------|
| `configs/llama-swap-config.yaml` | Model definitions, groups, macros, and llama-server launch commands |
| `configs/pi-docker-models.json` | Docker sandbox model provider config pointing to the proxy at `127.0.0.1:1235/v1` (default model selection) |
| `configs/pi-blackhole-config.json` | Blackhole compaction engine settings — token budgets, observation/reflection pools, dropper thresholds, and compaction strategy |

**Global macros:**

| Macro | Value | Purpose |
|-------|-------|---------|
| `default_ctx` | 120000 | Context window size |
| `threads` | 8 | CPU threads for llama-server |
| `cache_prompt` | `--cache-prompt` | Prompt caching flag |
| `ub` | 512 | User buffer size |
| `repeat_penalty` | 1.0 | Repetition penalty |
| `presence_penalty` | 0.0 | Presence penalty |
| `jinja` | `--jinja` | Jinja template support (Qwen, DeepSeek) |

**Models configured:**

Models are served by `llama-server` or, where noted, by `splash-m1` (an M1-optimized fork; `--reasoning-effort` replaces the reasoning flags).

| Model | Hugging Face | Launcher | Group | Reasoning |
|-------|-------------|----------|-------|-----------|
| qwen3.5-2b | unsloth/Qwen3.5-2B-GGUF:BF16 | llama-server | always-on | off |
| gemma4-e4b | unsloth/gemma-4-E4B-it-GGUF:UD-Q4_K_XL | llama-server | large-models | off |
| gpt-oss-20b | unsloth/gpt-oss-20b-GGUF:F16 | llama-server | large-models | — |
| qwen4-35b-a3b-instruct | unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M | splash-m1 | large-models | off |
| qwen4-35b-a3b-reasoning | unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M | splash-m1 | large-models | medium |
| qwen3.8-flash-next-instruct | ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF:Q2_0 | splash-m1 | large-models | off |
| muse-glimmer-1.5-30b | meta-models/Muse-Glimmer-1.5-30B-GGUF:INT4-Q4_K | splash-m1 | large-models | off |

Note: `qwen3.8-flash-next-instruct` is 66 GB of weights and needs a 64 GB Mac; its first load may take several minutes (hence `maxUpstreamStartTime: 300`).

**Groups:**
- **always-on** — qwen3.5-2b (`persistent: true`, never swapped out, not exclusive)
- **large-models** — All other models (`swap: true`, `exclusive: true`, only one runs at a time; the always-on model stays resident). Includes 6 models across Qwen 3.5/4, Gemma 4, GPT OSS, and Muse Glimmer 1.5.

## Pi Sandbox Container

A self-contained [pi-coding-agent](https://github.com/earendil-works/pi-coding-agent) environment for running `pi` commands without installing it on the host.

### Building

```bash
# Build all images
./build-docker.sh

# Build individually
./build-docker.sh base      # pi-sandbox:base (lean)
./build-docker.sh coding    # pi-sandbox:coding (base + pi-subagents + RTK)

./build-docker.sh learn     # pi-sandbox:learn (base + opencode-engram-learning)

# Bypass Docker layer cache
./build-docker.sh --no-cache
```

**Image hierarchy:**

| Image | Layers |
|-------|--------|
| `pi-sandbox:base` | `node:24-trixie-slim` + CLI tools (`git`, `ripgrep`, `fd-find`, `curl`) + `build-essential` (native compilation) + `@earendil-works/pi-coding-agent` + `pi-venice` + `pi-web-access` |
| `pi-sandbox:coding` | Extends base + adds `@tintinweb/pi-subagents` (multi-agent delegation) + [RTK](https://github.com/rtk-ai/rtk) (token-optimized command outputs) |
| `pi-sandbox:learn`  | Extends base + adds `opencode-engram-learning` (FSRS spaced-repetition learning engine) |

**Base image `settings.json`:**

```jsonc
{
  "defaultProvider": "llamaswap",
  "defaultModel": "qwen4-35b-a3b-instruct",
  "defaultThinkingLevel": "medium",
  "packages": ["npm:pi-venice", "npm:pi-web-access", "npm:pi-blackhole"],
  "theme": "dark"
}
```

Each derived image appends its additional packages to the base settings at build time via `pi install`. The base image uses `pi install` for all package management (instead of manual npm installs), making it easier to add or remove packages.

**Blackhole Compaction Engine:**

The `pi-blackhole` package provides an advanced context compaction engine with configurable token budgets, observation/reflection pools, and a dropper mechanism for memory pressure. Configuration lives in `configs/pi-blackhole-config.json`:

| Setting | Value | Purpose |
|---------|-------|---------|
| `compactionEngine` | `blackhole` | Selects the blackhole compaction strategy |
| `compactionSummaryMode` | `default` | Summary generation mode |
| `tailBehavior` | `minimal` | How much context to retain after compaction |
| `compactAfterTokens` | 81,000 | Trigger compaction when tokens exceed this threshold |
| `observeAfterTokens` | 15,000 | Begin observing context usage past this point |
| `reflectAfterTokens` | 25,000 | Begin reflecting on context pressure past this point |
| `observationsPoolMaxTokens` | 20,000 | Maximum tokens for the observations pool |
| `observationsPoolTargetTokens` | 10,000 | Target size for the observations pool |
| `observerChunkMaxTokens` | 40,000 | Max tokens per observer chunk |
| `reflectorInputMaxTokens` | 80,000 | Max tokens fed to the reflector |
| `dropperInputMaxTokens` | 80,000 | Max tokens for dropper processing |
| `dropperPressureThreshold` | 0.7 | Dropper activates when pressure exceeds this |
| `dropperPoolFullnessThreshold` | 0.1 | Dropper triggers on pool fullness ratio |
| `agentMaxTurns` | 16 | Maximum turns per agent invocation |
| `memory` | `true` | Enable persistent memory across sessions |
| `fullFoldAlways` | `true` | Always fold observations to their minimum representation |

### Running

```bash
# Standard — mounts ~/.pi config + workspace as /workspace
./run-pi.sh

# Specify a custom image
./run-pi.sh --image coding
```

The container's `ENTRYPOINT` is `pi`, so everything runs as a pi session. Connects to the local llama-swap proxy at `127.0.0.1:1235/v1` by default.

#### Learning Mode

For dedicated learning sessions with persistent learning data, run the `learn` image, which always mounts the current directory at `/root/.claude/learning` (engram's state directory):

```bash
# Add to ~/.zshrc (or ~/.bashrc):
pi-learner() {
    "$HOME/workspace/projects/local-ai-hub/run-pi.sh" \
        --image learn \
        --model-conf "$HOME/workspace/projects/local-ai-hub/configs/pi-docker-models.json"
}

# Then:
source ~/.zshrc
cd /path/to/learning/project
pi-learner
```

The current directory is mounted as the learning data volume at `/root/.claude/learning` inside the container.

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `--image base\|coding\|learn` | `base` | Which pi-sandbox image to run; `learn` mounts `$PWD` at `/root/.claude/learning` for persistent learning data |
| `--auth /path/to/auth.json` | `$HOME/.pi/agent/auth.json` | Path to API auth credentials |
| `--sessions /path/to/sessions` | `$HOME/.pi/agent/sessions` | Path to persistent session history |
| `--skills /path/to/skills` | _(none)_ | Mount external skills into the container |
| `--model-conf /path/to/model-config.json` | `$HOME/.pi/agent/docker-models.json` | Path to custom model configuration file |

### Overriding Skills at Runtime

```bash
# Mount external skills into the container
./run-pi.sh --skills /path/to/skills
```

This symlinks each subdirectory under `/path/to/skills/` into `/root/.pi/agent/skills/`, allowing you to test or use custom skills without rebuilding the image.

### Overriding Auth or Sessions at Runtime

```bash
# Use a different auth file and sessions directory
./run-pi.sh --auth /custom/path/auth.json --sessions /custom/path/sessions
```

### Bind Mount Reference

| Host Path | Container Path | Purpose |
|-----------|---------------|---------|
| `--model-conf` (default: `$HOME/.pi/agent/docker-models.json`) | `/root/.pi/agent/models.json` | Model provider configuration (llamaswap) — override with custom config path |
| `$PWD/configs/pi-docker-models.json` | `/root/.pi/agent/models.json` | Model provider configuration (llamaswap, default) |
| `--auth` (default: `$HOME/.pi/agent/auth.json`) | `/root/.pi/agent/auth.json` | API auth credentials for provider access |
| `--sessions` (default: `$HOME/.pi/agent/sessions`) | `/root/.pi/agent/sessions` | Persistent pi session history across runs |
| `$PWD` | `/workspace` | Working directory — where `pi` operates |
| `learn` image (`$PWD`) | `/root/.claude/learning` | Learning data directory for persistent study materials (engram state) |

> **Note:** `settings.json` is baked into the image at build time. To change packages or provider defaults, rebuild the Dockerfile. Auth, model cache, and sessions are overridable via bind mounts.

## Skills

| Skill | Description |
|-------|-------------|
| `web-to-epub` | Convert blog posts, articles, and newsletter content from web URLs into clean EPUB files with embedded images for offline reading |
