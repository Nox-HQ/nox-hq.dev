---
title: "Scan of the week: create-llama — 93 findings, and half of them are scaffolding templates"
description: "Nox scanned run-llama/create-llama and returned 93 findings (11 AI-*, 0 MCP-*). 45 sit in template files the CLI copies out, and the AI hits mostly don't hold up on source review."
publishedAt: 2027-01-01
author: nox-hq
tags: [scan-of-the-week, ai-security, false-positives, precision]
---

Every two weeks we point Nox at one open-source AI project and report what we
find, including our own false positives. This week:
[`run-llama/create-llama`](https://github.com/run-llama/create-llama), the
scaffolding CLI for LlamaIndex apps, at commit `97a7d9b`.

> **`nox scan --offline` → 93 findings** (1 critical, 31 high, 57 medium, 4 low).

That is a small number next to recent weeks, but the shape matters more than
the total.

## Where the findings are

create-llama is a generator: most of its tree is template code that gets
copied into someone else's project. **45 of the 93 findings (48%) are under
`packages/create-llama/templates/`.** A further 21 are in `.github/workflows/`
and 8 are in `e2e/` test files.

The biggest single rule is **SLOP-001 (35 findings)**, which flags imports not
declared in any manifest in the scanned tree. In a template directory that is
expected: the generated project declares the dependency, the template does not.
Treat those as noise for this repo.

## The AI findings

There are **11 AI-\* findings across 7 rules and 0 MCP-\* findings.** We opened
the high and critical ones against source:

- **AI-002 (high, ×2) — false positive.** One hit is an f-string that builds a
  log-event message (`Start to work on: {user_input}`); the prompt is not built
  there. This one is a bug in our rule: AI-002 accepts a match if a prompt-ish
  token such as `role=` appears within a few lines, and a neighbouring
  `ChatMessage(role="user", ...)` line was enough. The other hit formats recent
  chat turns into a "suggest follow-up questions" prompt. That is the feature
  working as designed, with user text going into a prompt whose output is parsed
  as a list of questions. We have not changed the rule yet and are tracking the
  context-window tightening.
- **AI-AGENT-001 (critical) — by design, mitigated.** A template tool wraps
  `execSync`. It is the human-in-the-loop example: the workflow emits a
  confirmation event and only runs the command if the user approves. Worth
  knowing about if you copy the tool and remove the gate, but not a flaw in the
  template as written.
- **PATH-001 (high, ×2 in the server package) — false positive.** Uploaded file
  names are reduced to `[a-zA-Z0-9.]` and suffixed with a UUID before being
  joined to the save directory.

## Supply-chain hygiene

**IAC-013 fired 17 times**: GitHub Actions pinned to mutable tags instead of
commit SHAs. That is accurate and it is a hygiene item, not a vulnerability.
Pinning to SHAs is a one-time fix.

## Disclosure

We reviewed every high and critical finding. One finding needed a human
decision rather than an automated verdict, and we have passed it to the
maintainers of this blog for follow-up before anything is said publicly. Nothing
else in this scan is an exploitable issue in create-llama.

## A `.nox.yaml` for generator repos

```yaml
scan:
  exclude:
    - "packages/create-llama/templates/**"
    - "packages/create-llama/e2e/**"
```

Scan the generated project separately: that is where template code becomes real
application code.
