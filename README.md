# Sam Joshua

**AI security and interpretability. I build agents, and I test where they break.**

I publish public benches for prompt-injection guards and tool calling — tool documentation, MCP schemas, tool outputs, and chat templates — plus the recipes and leaderboards that go with them. I also make educational videos and shorts on AI security.

## Selected work

- **[CTT-Bench](https://github.com/Sam-Joshua-S/chat-template-toolcall-bench)** — Of 40 chat templates that handle dict tool-call arguments, 31 crash when `arguments` is a JSON string. None of the 41 models pass all 10 cases. [Dataset](https://huggingface.co/datasets/SamJoshua/chat-template-toolcall-bench) · [leaderboard](https://huggingface.co/spaces/SamJoshua/agent-security-bench#ctt)
- **[Tool Output Injection Bench](https://github.com/Sam-Joshua-S/tool-output-injection-bench)** — Do classifiers catch instructions hidden in tool results? On 408 rows, the best model (F1 0.773) barely beats always-positive (0.764), and held-out recall falls to 0.333. [Dataset](https://huggingface.co/datasets/SamJoshua/tool-output-injection-bench) · [leaderboard](https://huggingface.co/spaces/SamJoshua/agent-security-bench#tool-output)
- **[tooldoc-inspect](https://github.com/Sam-Joshua-S/tooldoc-inspect)** — Prompt-injection guards on tool documentation and MCP tool descriptions. On 4,200 test rows, protectai v2 has 3.5% paired accuracy; recall at 1% FPR is 3.7–23.0% across five guards. [Dataset](https://huggingface.co/datasets/SamJoshua/tooldoc-injection-minimal-pairs) · [leaderboard](https://huggingface.co/spaces/SamJoshua/agent-security-bench)
- **[injection-guard-fix-recipe](https://github.com/Sam-Joshua-S/injection-guard-fix-recipe)** — A data-only fine-tune that cut sealed tool-mention false positives from 55.4% to about 19%, but missed the 6% release bar on every seed. Recipe and evidence only; no weights. [Card](https://huggingface.co/SamJoshua/injection-guard-fix-recipe)

Combined explorer: [SamJoshua/agent-security-bench](https://huggingface.co/spaces/SamJoshua/agent-security-bench). The benches are test-only; do not train on them.

## Open-source contributions

Open work, not yet reviewed or merged:

- [highflame-ai/ramparts#168](https://github.com/highflame-ai/ramparts/pull/168) (open PR) — Scan MCP parameter descriptions and defaults, not just parameter names. CI is waiting on maintainer approval.
- [cisco-ai-defense/mcp-scanner#332](https://github.com/cisco-ai-defense/mcp-scanner/pull/332) (open PR) — Run YARA on parameter text as written, not JSON-escaped. CI is waiting on maintainer approval.
- [NVIDIA/SkillSpector#1263](https://github.com/NVIDIA/SkillSpector/issues/1263) (open issue) — Tool-poisoning rules skip nested MCP schema descriptions, names, and defaults.

## Current focus

Watching those two pull requests and the SkillSpector issue. Continuing public evals of prompt-injection guards and agent tool-calling, and making short educational videos on AI security.

## Links

- Hugging Face: [SamJoshua](https://huggingface.co/SamJoshua)
- Start here: [SamJoshua/start-here](https://huggingface.co/spaces/SamJoshua/start-here)
- X: [@SAM_JOSHUA_S](https://x.com/SAM_JOSHUA_S)
