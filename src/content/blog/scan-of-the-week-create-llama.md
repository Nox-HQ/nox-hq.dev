---
title: "Scan of the week: create-llama — 79 findings, half from a code-gen blind spot"
description: "Nox scanned run-llama/create-llama at 97a7d9b: 79 findings. 38 (48%) are systematic SLOP-001 FPs on template imports — an inherent FP source for code-gen repos."
publishedAt: 2026-12-01
author: nox-hq
tags: [scan-of-the-week, ai-security, false-positives, precision]
---

Every two weeks we point Nox at one open-source AI project and report what we
find — honestly, including our own false positives. This week:
[`run-llama/create-llama`](https://github.com/run-llama/create-llama), the
LlamaIndex project scaffolding CLI, at commit `97a7d9b`.

> **`nox scan .` → 79 findings.**

Before interpreting that number, you need to understand what `create-llama`
actually *is*: not a library or server, but a code generator. Its repository
contains a `templates/` tree of standalone code fragments — provider settings,
vector-DB connectors, loader stubs, use-case workflows — that the CLI assembles
into the scaffolded project. That structure creates a systematic false-positive
source the total does not survive.

## The full breakdown

| Rule | Count | Verdict |
|---|---|---|
| SLOP-001 (undeclared import) | 38 | FALSE POSITIVE — see below |
| IAC-013 (mutable GA action tag) | 17 | True positive |
| AI-036 (deprecated model) | 4 | Mixed |
| IAC-157 (deprecated GA action v1/v2) | 4 | True positive |
| TAINT-002 (command injection) | 5 | False positive (e2e test files) |
| ERRLEAK-001 (error info in response) | 3 | True positive (low severity) |
| AI-002 (prompt injection) | 2 | Mixed — 1 FP, 1 real |
| AI-AGENT-001 (agent shell exec) | 1 | True positive (intentional) |
| AI-008 (unpinned model) | 1 | False positive |
| AI-016 (prompt returned to user) | 1 | False positive |
| AI-026 (prompt logged) | 1 | False positive |
| TAINT-004 (path traversal) | 1 | False positive |
| TAINT-013 (log injection) | 1 | True positive (very low severity) |
| **Total** | **79** | |

After stripping the structural FPs: roughly **26 genuine signal items**. Here
is what that signal actually says.

## 48% of findings: the code-gen blind spot

The 38 SLOP-001 findings all share the same shape:

```
packages/create-llama/templates/components/providers/typescript/anthropic/settings.ts:4
  Imported package "@llamaindex/anthropic" is not declared in any dependency manifest,
  standard library, or local module — verify it exists
```

SLOP-001 checks whether an imported package appears in the nearest
`package.json` or `requirements.txt`. In a normal project, an undeclared import
is a dependency confusion risk. In a code generator, the template files import
packages that *will* be in the generated project's manifest — they're just not
in `create-llama`'s own manifest, which tracks the scaffolding tool's
dependencies, not the scaffolded project's.

This is a structural false positive for any code-gen template repository. The
right answer is to scope nox to the tool itself, not the template tree:

```yaml
# .nox.yaml at repo root
scan:
  exclude:
    - "packages/create-llama/templates/**"
    - "python/*/templates/**"
```

That drops 38 findings immediately. This is not a signal about `create-llama`'s
security; it is a signal about where SLOP-001 should not look in a code-gen
repo. We are tracking this as a known FP pattern for scaffolding tools.

## The critical finding: intentional shell execution

AI-AGENT-001 fired on:

```typescript
// packages/create-llama/templates/components/use-cases/typescript/hitl/src/app/tools.ts
import { execSync } from "child_process";
import { tool } from "llamaindex";
import { z } from "zod";

export const cliExecutor = tool({
  name: "cli_executor",
  description: "This tool executes a command and returns the output.",
  parameters: z.object({ command: z.string() }),
  execute: async ({ command }) => {
    const output = execSync(command, { encoding: "utf-8" });
    return output;
  },
});
```

This is a genuinely powerful primitive: an LLM agent tool that executes any
shell command the model asks for. The rule is right to flag it.

**The context matters.** This file lives in `templates/components/use-cases/typescript/hitl/`, the
Human-In-The-Loop demo use-case. The design is explicit in the README:
"This example shows how to use the LlamaIndexServer with a human in the loop.
It allows you to start CLI commands that are reviewed by a human before
execution." The workflow pauses on a `cliHumanInputEvent`, the UI presents
the proposed command, and the human approves or cancels before `cli_executor`
fires.

**Verdict: true positive, intended by design.** The scanner is doing exactly
what it should — surfacing every agent tool that can reach a shell. The HITL
scaffolding provides the control; the tool itself carries no guard rails. Any
developer who scaffolds this template, then rewires the approval flow or
removes the HITL step, will have an agent with unrestricted shell access and no
warning in the code. The finding is worth keeping.

## The mutable GitHub Actions tags (21 findings, all real)

Seventeen IAC-013 and four IAC-157 findings cover five workflow files:
`e2e.yml`, `lint_on_push_or_pull.yml`, `publish_github.yml`, `release.yml`,
`test_llama_index_server.yml`. Every `uses:` line is pinned to a floating tag —
`actions/checkout@v4`, `pnpm/action-setup@v3`, `actions/setup-python@v5` — not
a commit SHA. The IAC-157 hits are `v1`/`v2` pins on older actions.

These are real supply-chain risk. Standard fix: `gh attestation` or any
tool that rewrites tag refs to SHAs. Mutable tags are the most common finding
across this scan series; create-llama is in the majority of open-source projects.

## Error messages in HTTP 500 responses (3 findings, low severity)

Three ERRLEAK-001 hits in `llama-index-server`:

```python
# llama_index/server/api/routers/chat.py:104
except Exception as e:
    logger.error(e)
    raise HTTPException(status_code=500, detail=str(e))
```

Passing `str(e)` as the HTTP 500 `detail` leaks internal exception messages to
API clients. For a local-only development server template this is acceptable; for
any production deployment it exposes internals. Low severity, easy hygiene fix —
replace `str(e)` with a generic `"Internal server error"` and log the original
exception server-side.

## The AI rule findings: 5 FP, 2 real, 3 partial

Out of 10 AI-* findings:

**Real:**
- **AI-AGENT-001 (critical)** — shell exec tool, discussed above.
- **AI-002 (high, `suggest_next_question.py:47`)** — user conversation content
  fed directly into a prompt template to generate suggested follow-up questions
  (`prompt = prompt_template.format(conversation=conversation)`). Low
  exploitability in context (the LLM only generates question suggestions), but
  the structure is a prompt injection point.

**False positives:**
- **AI-002 (high, `single.py:116`)** — fires on
  `AgentRunEvent(msg=f"Start to work on: {user_input}")`. This f-string goes into
  an event stream status message shown in the UI, not into an LLM prompt. The rule
  matched the f-string interpolation near user input without tracking where the
  value flows. FP in context.
- **AI-016 (medium, `planner.py:100`)** — "System prompt returned to user" fired
  on `system_prompt="You are an expert..."` being passed as a constructor
  argument. That is setting a system prompt, not returning one. FP.
- **AI-026 (medium, `gen_ui/main.py:190`)** — "LLM response logged without
  redaction" fired on `self.console.print(Panel(response.text, ...))`. This is a
  Rich library console print in a development CLI tool. It is intentional UI
  output, not a production log file. FP.
- **AI-008 (medium, `azure.ts:12`)** — fires on a supported-models registry entry
  (`"gpt-35-turbo-16k"`). This is a model-name key in a static lookup table, not
  a live LLM call reference. FP.

**Partial:**
- **AI-036 (medium ×4)** — "Using deprecated GPT-3.5 model" fires on
  `gpt-3.5-turbo` and `gpt-35-turbo` references. The finding on
  `llmhub.ts` (`DEFAULT_MODEL = "gpt-3.5-turbo"`) is worth noting — it
  sets the default model for T-Systems LLMHub deployments. The azure.ts entries
  are items in a supported-models registry for users who already have gpt-35-turbo
  deployed; calling them deprecated in that context overstates the risk.

## Nothing to disclose

No leaked credentials, no live secrets, no exploitable vulnerability that
requires contacting the project team. The shell execution tool in the HITL
template is explicitly documented and intentional. Everything else is either
a hygiene issue or a nox false positive.

## The takeaway

79 → roughly 26 signal items. The dominant story is **48% structural false
positives** from SLOP-001 on template component files — an FP pattern specific
to code-generation repositories where imports are designed for the generated
project, not the tool itself. That is not a finding about `create-llama`; it is
a calibration note for anyone running nox on a scaffolding tool.

The genuine signal: 21 mutable GA action tags, 3 error leaks, 1 intentional
shell-exec tool that every future developer scaffolding that template should
know about, and one AI-002 prompt-template point worth a defensive comment.

```yaml
# .nox.yaml recommended for create-llama
scan:
  exclude:
    - "packages/create-llama/templates/**"
    - "python/*/templates/**"
```

Nox is open source (Apache-2.0): <https://github.com/nox-hq/nox>.
