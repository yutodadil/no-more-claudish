---
name: fix-claudish
description: Only on explicit invocation, review or revise specified text in any language for awkward AI wording and misplaced detail without changing meaning or behavior.
---

# Revise only the requested text

1. Identify the target, audience, purpose, and language. Ask if the target is unclear; do not default to the whole repository. If asked only to flag problems, don't edit. If given pasted text, return the revision without creating a file.
2. Read the surrounding text and use its language, register, and established terms unless the user names a different audience or locale. Preserve language switches and official names. If an unfamiliar expression might be intentional or local usage, flag it rather than guessing. Do not translate by default or apply a replacement list.
3. Separate awkward wording from misplaced detail. Start with the reader's decision or action. Remove redundant lines and caveats about claims the text does not make. When uncertainty changes a decision or next step, keep it close to that decision and state it once. Preserve facts, numbers, units, warnings, and the actual limits of what was verified. Move reference details only if the destination is verified, accessible, and within the edit scope; otherwise keep unique details or propose a move without making it.
4. Compare the result with the source. Do not turn an unspecified concern into a specific prediction or explanation. Keep the author's level of detail; if a missing detail matters, flag it separately instead of adding it in the author's voice. Preserve direct quotes, code, link targets, identifiers, placeholders, and behavior. Change actual UI labels only if requested. Report what changed and why, without implying that unperformed tests or checks were done.

If no edit helps, leave the text unchanged. Prefer the smallest change that makes the point easier to find.
