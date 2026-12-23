---
name: klype-check
description: Check a LinkedIn post before it goes out: a score out of 100, what reads as AI-written, and one fix per problem. The basic check needs no account.
---

Use when the user has a LinkedIn post, draft or message and asks to check, review, improve or humanise it, or asks whether it sounds like AI or like them.

The tools come from the klype-check server that this plugin already includes. Nothing else has to be added.

1. For any post, call check_post with the full text. It needs no account. Show the score, the verdict and the fixes as returned.
2. Offer to rewrite the post with those fixes only. Keep the user's facts and do not add new ones.
3. If the user wants it checked against their own voice and saved facts, call list_workspaces, then get_workspace_context for the business, then review_draft with the full text. These three ask the user to sign in to Klype. Name any gaps in context_status.

Never publish or send anything.
