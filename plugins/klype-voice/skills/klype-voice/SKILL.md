---
name: klype-voice
description: Write LinkedIn posts in your own voice, check them against your facts and keep a record of what you approved.
---

Use when the user asks to write, draft or rewrite a LinkedIn post or message in their own voice, for a business saved in Klype.

The tools come from the klype-voice server that this plugin already includes. Nothing else has to be added. The user signs in to Klype the first time, and needs a Klype plan or trial.

1. Call list_workspaces, then get_workspace_context, and follow that voice and those facts only.
2. Call draft_post, then review_draft with its text. Show the draft and the fixes.
3. Call approve_draft only when the owner says they approve. list_approvals shows the record.

Never publish or send anything.
