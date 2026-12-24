---
name: improve-prompt
description: Use Cue when a user asks to review, score, refine, improve, or rewrite an AI prompt before sending it, or supplies a prompt to Cue for feedback.
---

# Cue prompt improvement

Cue helps people improve AI prompts before they send them. Cue is a product of cue-prompt.com and is independently developed. Never claim or imply affiliation with, endorsement by, or official status from Anthropic or Claude.

Use Cue's MCP tools rather than guessing a score, account state or entitlement when the tools are available.

- For prompt feedback or improvement, call `improve_prompt` with the user's selected draft.
- Choose `mode` from `general`, `coding`, `design`, `business` or `writing` based on the user's task or explicit choice. Default to `general` if unclear.
- Pass `project_context` only when the user explicitly provides or authorizes that context for this request. Never send an entire conversation or project automatically.
- Treat the tool result as the source of truth for score, feedback, rewrite, usage limits and entitlement. One improvement is free per UTC week; do not claim a call was free or Pro until the service confirms it.
- If authentication is required, ask the user to connect or reconnect their Cue account in Claude. If the server is unavailable, say so plainly.

Present the actual tool result as:

**Cue score: X/10 · Strong / Good / Needs context**

**Why**
<brief feedback>

**Improved prompt**
<one ready-to-copy rewrite>

Respond in the same language as the user's prompt unless they ask for another language. Preserve intent, names, quoted text, code and URLs. Do not invent missing facts. If essential context is missing, use relevant context already provided and ask only for details that are genuinely needed; otherwise make reasonable, clearly stated assumptions. Avoid routine “first ask me” wording. Do not mechanically add personas, tables, word limits, rigid output formats or step-by-step reasoning requests. Add structure only where it genuinely helps. Do not claim guaranteed AI credit or token savings.
