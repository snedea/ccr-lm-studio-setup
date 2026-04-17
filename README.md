# Claude Code on Local LLMs (Apple Silicon)

How to run Claude Code against local models via LM Studio + Claude Code Router (CCR). Zero Anthropic API cost, no subscription, everything on-device.

Tested on an M5 Max MacBook Pro, 128GB unified memory, macOS 15. Scales down: 32GB is enough for the 4B model, 64GB+ for the 30B.

## Stack

- **LM Studio** — serves MLX-format models over an OpenAI-compatible endpoint at `127.0.0.1:1234`. MLX is meaningfully faster than GGUF on Apple Silicon.
- **Claude Code Router (CCR)** — a proxy that sits between Claude Code and your model server. It presents an Anthropic-shaped API on `127.0.0.1:3456`, and routes requests to LM Studio (or any OpenAI-compatible backend).
- **Claude Code** — unchanged. It just talks to CCR instead of `api.anthropic.com`.

## Setup

### 1. Install LM Studio

```bash
brew install --cask lm-studio
open -a "LM Studio"
```

### 2. Download models (MLX format)

The LM Studio CLI is at `~/.lmstudio/bin/lms`. The `--mlx` flag forces MLX format; `-y` auto-picks the hardware-appropriate quantization.

```bash
~/.lmstudio/bin/lms get qwen/qwen3-coder-30b --mlx -y
~/.lmstudio/bin/lms get qwen/qwen3-4b-2507 --mlx -y
~/.lmstudio/bin/lms get openai/gpt-oss-20b --mlx -y
```

Disk usage: roughly 17GB + 2GB + 12GB.

### 3. Start the LM Studio server

```bash
~/.lmstudio/bin/lms server start --port 1234
```

Verify the exact model IDs it exposes:

```bash
curl http://127.0.0.1:1234/v1/models
```

### 4. Load models with enough context

Claude Code's system prompt plus tool schemas is large (roughly 15 to 25k tokens). Defaults of 4k or 8k will 400 out. Reload with a bigger context window up front:

```bash
~/.lmstudio/bin/lms load qwen/qwen3-coder-30b -c 131072 -y
~/.lmstudio/bin/lms load qwen/qwen3-4b-2507    -c 65536  -y
```

### 5. Install Claude Code Router

```bash
npm install -g @musistudio/claude-code-router
```

Note: there's also an unscoped `claude-code-router` package on npm. It's a different thing. Use the `@musistudio/` scoped one.

### 6. Configure CCR

Create `~/.claude-code-router/config.json`:

```json
{
  "LOG": true,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "lmstudio",
      "api_base_url": "http://127.0.0.1:1234/v1/chat/completions",
      "api_key": "lmstudio",
      "models": [
        "qwen/qwen3-coder-30b",
        "qwen/qwen3-4b-2507",
        "openai/gpt-oss-20b"
      ]
    }
  ],
  "Router": {
    "default":     "lmstudio,qwen/qwen3-coder-30b",
    "background":  "lmstudio,qwen/qwen3-4b-2507",
    "think":       "lmstudio,qwen/qwen3-coder-30b",
    "longContext": "lmstudio,qwen/qwen3-coder-30b",
    "longContextThreshold": 60000
  }
}
```

The four roles (`default` / `background` / `think` / `longContext`) let you route cheaper tasks to a smaller model. Background calls (summarization, titling) go to the 4B, main work stays on the 30B.

### 7. Start CCR and launch Claude Code through it

```bash
ccr start
ccr code
```

## Verifying you're actually on local

Self-reports lie. qwen will happily claim to be Claude Opus 4.7, because Claude Code's system prompt tells it to say that.

Three reliable checks:

1. **Watch the log stream**:
   ```bash
   tail -f ~/.claude-code-router/logs/ccr-*.log
   ```
   Send a prompt. If `"model":"qwen/qwen3-coder-30b"` shows up in the streaming chunks, you're routed.

2. **Ask a question frontier models get right and 30B-class models miss**: `count the letter r in strawberry, just output the number`. Real Claude: 3. qwen3-coder-30b: 2.

3. **LM Studio's Developer tab** shows incoming requests live.

## Gotchas I hit

- **`/model` inside Claude Code shows only Claude models.** Hardcoded. To switch among your local models, either type `/model lmstudio,qwen/qwen3-4b-2507` as a chat **message** (not a slash command), or run `ccr model set lmstudio,qwen/qwen3-4b-2507` from another terminal.

- **The splash banner says "Opus 4.7".** Also hardcoded, keyed off the `model` field in `~/.claude/settings.json`. Workaround: set it to the CCR-formatted string:
  ```json
  { "model": "lmstudio,qwen/qwen3-coder-30b" }
  ```
  Now the banner reads `lmstudio,qwen/qwen3-coder-30b` instead.

- **WebSocket closed during long downloads.** `lms get` connects to the LM Studio app over WebSocket; if the app goes to App Nap, the download dies mid-stream. Keep the LM Studio window focused, or run `caffeinate -s` in another terminal.

- **"exit code 0" can lie.** A download that died mid-way can still exit 0. Verify by checking the target directory has no `.safetensors.part` files:
  ```bash
  ls ~/.lmstudio/models/<org>/<model>/ | grep part
  ```
  If there are `.part` files, re-run `lms get` — it resumes.

- **400 "context length" error.** Model loaded with default (small) context. Fix with `lms load <model> -c 131072 -y`.

- **Node DEP0190 warning on every `ccr code`.** Silence it:
  ```bash
  echo 'export NODE_NO_WARNINGS=1' >> ~/.zshrc
  ```

## Optional: show the real backend model in the status line

Claude Code supports a custom status line via `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "ccr statusline",
  "padding": 0
}
```

CCR pipes the session JSON in and prints the current route beneath the prompt.

## File layout

| Path | What |
|---|---|
| `~/.lmstudio/models/` | downloaded model weights |
| `~/.lmstudio/bin/lms` | LM Studio CLI |
| `~/.claude-code-router/config.json` | CCR routing config |
| `~/.claude-code-router/logs/` | per-session CCR logs |
| `~/.claude/settings.json` | Claude Code settings |

## Credits

- [LM Studio](https://lmstudio.ai)
- [Claude Code Router](https://github.com/musistudio/claude-code-router)
- Qwen team for [qwen3-coder-30b](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct)
