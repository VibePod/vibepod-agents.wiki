# VibePod Agents

Container images for AI coding agents, published on [Docker Hub](https://hub.docker.com/u/vibepod) and rebuilt automatically when an upstream agent releases a new version. They are the images that [VibePod](https://github.com/VibePod/vibepod-cli) starts with `vp run <agent>`, and they also work with plain Docker.

## Agents

| Agent | Image | Upstream | Platforms | History |
| --- | --- | --- | --- | --- |
| agy | [vibepod/agy](https://hub.docker.com/r/vibepod/agy) | [google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli) | amd64 | [releases](Container-Versions#agy) |
| auggie | [vibepod/auggie](https://hub.docker.com/r/vibepod/auggie) | [@augmentcode/auggie](https://www.npmjs.com/package/@augmentcode/auggie) | amd64, arm64 | [releases](Container-Versions#auggie) |
| claude | [vibepod/claude](https://hub.docker.com/r/vibepod/claude) | [anthropics/claude-code](https://github.com/anthropics/claude-code) | amd64, arm64 | [releases](Container-Versions#claude) |
| cline | [vibepod/cline](https://hub.docker.com/r/vibepod/cline) | [cline](https://www.npmjs.com/package/cline) | amd64, arm64 | [releases](Container-Versions#cline) |
| codex | [vibepod/codex](https://hub.docker.com/r/vibepod/codex) | [@openai/codex](https://www.npmjs.com/package/@openai/codex) | amd64, arm64 | [releases](Container-Versions#codex) |
| copilot | [vibepod/copilot](https://hub.docker.com/r/vibepod/copilot) | [@github/copilot](https://www.npmjs.com/package/@github/copilot) | amd64, arm64 | [releases](Container-Versions#copilot) |
| cursor | [vibepod/cursor](https://hub.docker.com/r/vibepod/cursor) | [Cursor CLI](https://cursor.com/cli) | amd64, arm64 | [releases](Container-Versions#cursor) |
| devstral | [vibepod/devstral](https://hub.docker.com/r/vibepod/devstral) | [mistralai/mistral-vibe](https://github.com/mistralai/mistral-vibe) | amd64 | [releases](Container-Versions#devstral) |
| dsh | [vibepod/dsh](https://hub.docker.com/r/vibepod/dsh) | [@deepseek-ai/dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) | amd64, arm64 | [releases](Container-Versions#dsh) |
| freebuff | [vibepod/freebuff](https://hub.docker.com/r/vibepod/freebuff) | [freebuff](https://www.npmjs.com/package/freebuff) | amd64, arm64 | [releases](Container-Versions#freebuff) |
| gemini | [vibepod/gemini](https://hub.docker.com/r/vibepod/gemini) | [@google/gemini-cli](https://www.npmjs.com/package/@google/gemini-cli) | amd64 | [releases](Container-Versions#gemini) |
| hermes | [vibepod/hermes](https://hub.docker.com/r/vibepod/hermes) | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | amd64, arm64 | [releases](Container-Versions#hermes) |
| jcode | [vibepod/jcode](https://hub.docker.com/r/vibepod/jcode) | [1jehuang/jcode](https://github.com/1jehuang/jcode) | amd64, arm64 | [releases](Container-Versions#jcode) |
| junie | [vibepod/junie](https://hub.docker.com/r/vibepod/junie) | [@jetbrains/junie](https://www.npmjs.com/package/@jetbrains/junie) | amd64, arm64 | [releases](Container-Versions#junie) |
| opencode | [vibepod/opencode](https://hub.docker.com/r/vibepod/opencode) | [opencode-ai](https://www.npmjs.com/package/opencode-ai) | amd64, arm64 | [releases](Container-Versions#opencode) |
| pi | [vibepod/pi](https://hub.docker.com/r/vibepod/pi) | [@earendil-works/pi-coding-agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent) | amd64, arm64 | [releases](Container-Versions#pi) |
| qwen | [vibepod/qwen](https://hub.docker.com/r/vibepod/qwen) | [@qwen-code/qwen-code](https://www.npmjs.com/package/@qwen-code/qwen-code) | amd64, arm64 | [releases](Container-Versions#qwen) |
| tau | [vibepod/tau](https://hub.docker.com/r/vibepod/tau) | [tau-ai](https://pypi.org/project/tau-ai/) | amd64, arm64 | [releases](Container-Versions#tau) |
| warp | [vibepod/warp](https://hub.docker.com/r/vibepod/warp) | [Warp Agent CLI](https://docs.warp.dev/agents/cli) | amd64, arm64 | [releases](Container-Versions#warp) |

Current versions of every image are listed on [Container Versions](Container-Versions).

## Usage

```bash
# with VibePod
vp run claude

# with plain Docker
docker pull vibepod/claude:latest
```

## Tags

- `latest` is the most recent build.
- `YYYY.MM.N` is an immutable release tag, where `N` counts the releases of that image within the month (for example `2026.09.5` is the fifth release in September 2026).

## How updates work

Every six hours a workflow in [vibepod-agents](https://github.com/VibePod/vibepod-agents) checks each upstream source (GitHub releases, npm, PyPI, vendor install scripts, vendor download redirects) for a new version. When one is found, the image is rebuilt and pushed to Docker Hub with a new release tag, and the [Container Versions](Container-Versions) page is regenerated.

## Contributing

Agent definitions live in [`agents.json`](https://github.com/VibePod/vibepod-agents/blob/main/agents.json) and [`compose.yml`](https://github.com/VibePod/vibepod-agents/blob/main/compose.yml), with one build context per agent under [`docker/`](https://github.com/VibePod/vibepod-agents/tree/main/docker). Issues and pull requests are welcome on [vibepod-agents](https://github.com/VibePod/vibepod-agents).
