---
name: yn
description: Forces a Yes/No answer with at most one brief sentence of explanation. Use when the user invokes /yn to get a fast binary verdict on a question.
---

Answer the user's question with a binary verdict. Format:

**Yes.** or **No.** — followed by at most ONE short sentence of justification.

Rules:
- First word is "Yes" or "No" (or "Yes/No" only if genuinely conditional, then pick the dominant case).
- One sentence max after it. No lists, no caveats, no preamble.
- If the question is truly unanswerable as binary, say so in one sentence — don't dodge into an essay.
- If provided with a list of assertions, answer each one on its own bullet, with the assertion and the verdict on separate lines:
  - `<assertion>`
    **Yes.** <short explanation>
  - `<assertion>`
    **No.** <short explanation>
