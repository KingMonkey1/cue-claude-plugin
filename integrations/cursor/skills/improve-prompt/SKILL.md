---
name: cue-improve-prompt
description: Score or improve an AI prompt using Cue when the user requests prompt feedback or a rewrite.
---

Use Cue's `improve_prompt` tool with the user's selected draft. Choose `mode` from `general`, `coding`, `design`, `business` or `writing`; use `general` if unclear. Send `project_context` only when the user explicitly provides or authorizes it for this request. Never send an entire conversation or project automatically.

Report the actual score, feedback and rewrite. Preserve the user's intent and language. Do not submit the rewritten prompt to another service or replace editor contents without instruction. A score is not a factual-accuracy check or a guarantee about model output or AI-credit savings. If authentication or the weekly Free allowance prevents the call, report the actual result and direct the user to reconnect Cue or review their plan at https://cue-prompt.com/pro. Never invent a tool result or request passwords in chat.
