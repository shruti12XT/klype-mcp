# Plugin listing copy

Ready to paste into each directory form. Endpoints are on the same Klype server and the same Klype account. Klype never publishes, schedules or sends.

## Klype (main connector)

- **Name:** Klype: LinkedIn posts and go-to-market plan
- **One line:** Write LinkedIn posts in your own voice, build a go-to-market plan, turn videos into posts and see what to do today.
- **Description:** Klype is a marketing assistant for B2B founders and small teams, inside Claude.

  Ask it to:
  - write a LinkedIn, X or Reddit post in your own voice, from a rough note
  - turn a YouTube video, podcast or transcript into posts
  - build a go-to-market plan: who to sell to, what to say, where to say it, and a 14-day timeline
  - tell you what to post, draft or approve today
  - check a draft against your voice and your facts before you publish
  - plan the next two weeks of posts and put drafts on your calendar
  - show which of your posts have worked best

  Klype keeps your company's product, buyer and voice in one place, so you do not explain your business again in every chat. Your first go-to-market plan is free.

  Klype never publishes, schedules for publishing or sends anything from Claude. Every result is a draft or a plan for you to use.
- **Example prompts:**
  1. Write a LinkedIn post about what we learned from our last customer call, in my voice.
  2. Build a go-to-market plan for my startup. We sell scheduling software to dental clinics.
  3. Turn this YouTube video into a LinkedIn post.
  4. What should I post today?
- **Endpoint:** https://api.klype.ai/api/v1/mcp

## Klype Check

- **Name:** Klype Check
- **One line:** Check a LinkedIn post before it goes out: a score out of 100, what reads as AI-written, and one fix per problem. The basic check needs no account.
- **Example prompts:**
  1. Does this LinkedIn post sound like AI? What would you change?
  2. Score this draft before I post it.
  3. Check this post against my own voice in Klype.
- **Endpoint:** https://api.klype.ai/api/v1/mcp/check

## Klype Voice

- **Name:** Klype Voice
- **One line:** Write LinkedIn posts in your own voice, check them against your facts and keep a record of what you approved.
- **Example prompts:**
  1. Write a LinkedIn post about our last customer call, in my voice.
  2. Rewrite this post so it sounds like me.
  3. Record my approval of this draft.
- **Endpoint:** https://api.klype.ai/api/v1/mcp/voice

## Klype GTM Planner

- **Name:** Klype GTM Planner
- **One line:** See what go-to-market work is due today and what has worked.
- **Description (under 300 characters):** A morning brief from your saved GTM plan, content calendar, drafts and pending approvals: what to post, draft or approve today and over the next week, plus what has performed from your imported post results. Read-only. Needs a Klype account with a plan or trial.
- **Example prompts:**
  1. Give me my Klype morning brief for today.
  2. What GTM work is due this week, and what is still not drafted?
  3. What kinds of posts have worked best for me so far?
- **Pricing text:** Requires a Klype plan
- **Endpoint:** https://api.klype.ai/api/v1/mcp/planner
