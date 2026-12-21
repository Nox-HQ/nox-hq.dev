---
title: "Scan of the week: create-llama — 91 findings, 38 from a template inheritance gap"
description: "Nox scanned run-llama/create-llama at 97a7d9b: 91 findings, 10 AI/MCP. 38 SLOP-001 FPs from template imports, 17 mutable GA tags, 1 real critical HITL shell tool. Nothing to disclose."
publishedAt: 2026-12-15
author: nox-hq
tags: [scan-of-the-week, ai-security, false-positives, precision]
---

Every two weeks we point Nox at one open-source AI project and report what we
find — honestly, including our own false positives. This week:
[`run-llama/create-llama`](https://github.com/run-llama/create-llama) — the
official `create-next-app`-style scaffolding CLI for LlamaIndex AI applications
— at commit `97a7d9b`.

Headline number first:

> **`nox scan . --offline` → 91 findings.**

Smallest total we've seen in this series. That's partly because create-llama is
a scaffolding tool (not a framework), so there's less production code to scan.
But the breakdown is more interesting than the total.

## 42% from one structural gap: SLOP-001 and template imports

**38 of the 91 findings are SLOP-001** — "imported package not declared in any
dependency manifest." The rule exists to catch shadow packages and dependency
confusion. Here, every hit is a template file like
`templates/components/providers/typescript/anthropic/settings.ts` that imports
`@llamaindex/anthropic` without that package appearing in a local
`package.json`.

This is the nature of scaffolding repos: template files ship as source but
are assembled into a user's project at generation time. The packages *will*
land in the generated project's `package.json`; they just aren't declared where
the template file lives. SLOP-001 fires structurally, not because anything is
suspicious.

The right workaround until nox learns to look up the manifest chain:

```yaml
# .nox.yaml at repo root
scan:
  exclude:
    - "**/templates/**"
```

That drops 38 findings to zero without hiding anything real. We're tracking
this as a precision gap in SLOP-001 for scaffolding-style repos.

## 17 mutable GitHub Action tags — the standard finding

Seventeen IAC-013 hits across five workflow files:

```
.github/workflows/e2e.yml
.github/workflows/lint_on_push_or_pull.yml
.github/workflows/publish_github.yml
.github/workflows/release.yml
.github/workflows/test_llama_index_server.yml
```

All reference third-party actions (checkout, setup-node, setup-python, etc.) by
mutable `v3`/`v4` tags instead of commit SHAs. This is the CI-supply-chain
hygiene finding we see in the majority of repos. Real, fixable, low exploitability
in practice for well-known publishers — but correct to flag.

## AI-AGENT-001 (critical): the HITL shell-exec template

The one finding that warranted the most attention:

> `packages/create-llama/templates/components/use-cases/typescript/hitl/src/app/tools.ts:1`
> **AI-AGENT-001 (critical)** — Agent exposes `cli_executor`: arbitrary command execution via LLM tool.

Here's the full tool, in its entirety:

```ts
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

No allowlist. No confirmation step. Any string the LLM passes as `command`
runs on the host. This is the HITL (Human-in-the-Loop) use-case template,
so the name implies there's a human in the loop somewhere — but the tool
itself ships with no approval gate.

**Verdict: TRUE POSITIVE.** Nox correctly identifies this as an escalation
primitive. It's intentional design for a "code execution agent" use case, and
the create-llama team is aware that HITL templates are power-user territory.
But if you scaffold from this template and deploy it without adding an
approval step, you've handed the LLM unrestricted shell access on your server.
Nox calling this critical is correct.

No coordinated disclosure needed — this is explicitly named and documented
behavior, not a secret exploit.

## CODEINJ-001 (high): exec() in the Reflex extractor template

```python
# packages/create-llama/templates/components/reflex/extractor/app/services/extractor.py:20
exec(python_code, namespace)
```

The Reflex extractor template accepts a user-supplied Pydantic model definition
and runs it via `exec()`. Same story as HITL: intentional design for a
"dynamic extraction schema" use case, correctly flagged by CODEINJ-001.
Users deploying this template need to add their own auth and sandbox it.
**TRUE POSITIVE by design.**

## AI-002 false positive: event messages aren't prompt templates

Two AI-002 ("Direct string concatenation into prompt template") hits:

- **`single.py:116`** — `AgentRunEvent(name=self.name, msg=f"Start to work on: {user_input}")` — this is a *UI event message* telling the frontend what the agent is doing, not an LLM prompt. Nox's AI-002 rule is matching any f-string that contains user input, not distinguishing UI strings from LLM prompts. **FALSE POSITIVE; this is a nox precision issue.**

- **`suggest_next_question.py:47`** — `f"{last_user_message}\n{last_assistant_message}"` formatted into an LLM prompt for question suggestion. This *is* user content in an LLM prompt; prompt injection is theoretically possible. **TRUE POSITIVE** — but impact is bounded: a malicious user at most gets different question suggestions generated. Not a disclosure item.

The first hit points to a real gap in AI-002: the rule needs to distinguish LLM
prompt template strings from general UI strings. We're tracking this as a
precision improvement.

## PATH-001 false positive: filename sanitization isn't traced

Four PATH-001 ("file read from unconfined path") hits. The most interesting:

> `python/llama-index-server/llama_index/server/services/file.py:49`

The finding looks alarming: `os.path.join(save_dir, file_id)` where `file_id`
comes from an upload. But five lines earlier, `_process_file_name` sanitizes
it:

```python
name = re.sub(r"[^a-zA-Z0-9.]", "_", name)
file_id = f"{name}_{uuid.uuid4()}.{extension}"
```

Dots and alphanumerics only, plus a random UUID. Path traversal via `../` is
impossible. **FALSE POSITIVE** — the sanitization happens before the join but
in a separate method, and nox's taint analysis doesn't trace through the UUID
generation to prove confinement.

## TAINT-002: test helpers get the same treatment as production code

Three of five TAINT-002 findings land in e2e test files
(`e2e/python/resolve_dependencies.spec.ts`, `e2e/shared/llamaindexserver_template.spec.ts`).
These are test harness helpers that run project generation and check outputs —
the `process.env` → `child_process.exec` path is the test scaffolding, not the
production CLI. Excluding test directories is the fix:

```yaml
scan:
  exclude:
    - "**/e2e/**"
    - "**/*.spec.ts"
```

## AI-036: four references to deprecated GPT-3.5

Four medium-confidence hits for `AI-036` (using deprecated GPT-3.5 model) in
TypeScript provider helpers and a T-Systems provider template. These are real
in the sense that `gpt-3.5-turbo` is deprecated and users templating from these
files get the stale reference — worth fixing but not a security concern.

## Nothing to disclose

Nothing in this scan is a secret exploitable vulnerability requiring
coordinated disclosure. The critical HITL shell executor and the Reflex `exec()`
are both explicitly named, intentionally designed, and documented patterns. The
IAC-013 mutable-tag findings are CI hygiene. Everything else is false positives
or low-severity code quality.

## By the numbers

| Category | Count | Signal |
|---|---|---|
| SLOP-001 (template import gap) | 38 | FP — scaffolding structural issue |
| IAC-013 (mutable GA tags) | 17 | Real, CI hygiene |
| TAINT-002 (env→exec) | 5 | 3 test-only FPs, 2 real |
| AI-*/MCP-* | 10 | 3 real, 7 FP or by-design |
| PATH-001 (path traversal) | 4 | 1 FP (sanitized), 3 worth reviewing |
| CMDI-001 (shell from non-const) | 4 | 3 FPs (hardcoded callers), 1 real (HITL) |
| Other | 13 | Mixed |
| **Total** | **91** | |

Roughly **55% false positives** at current tuning. Excluding templates/ and
e2e/ drops it to 40 findings, with the signal-to-noise ratio roughly inverted.

## Run it yourself

```sh
nox scan . --offline
```

Nox is open source (Apache-2.0): <https://github.com/nox-hq/nox>.
