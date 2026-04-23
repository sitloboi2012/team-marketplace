---
description: Compose an email draft with the team's voice. Does not send. Use when the user wants to reply to or start an email thread and wants a draft to review.
disable-model-invocation: true
argument-hint: "[recipient or thread id or 'reply to <search query>']"
---

# Draft email

**Invocation: user only.** This skill never sends. It drafts, and the user sends.

## Workflow

### 1. Understand the thread

- If $ARGUMENTS is a Gmail thread ID or links to one, pull that thread via the Google Workspace MCP.
- If $ARGUMENTS is "reply to <query>" or similar, search the inbox and pick the most recent matching thread; confirm with the user before proceeding.
- If $ARGUMENTS is a new recipient + topic, just draft new.
- If the Google Workspace MCP isn't connected, stop and tell the user.

### 2. Gather context

Before drafting, quickly check whether the team has context that should inform the reply:

- If the thread references a Notion page, link, or project, check Notion for it.
- If the sender is someone the user has exchanged Slack DMs with recently, briefly scan the last ~48h.
- Do this in parallel and don't block on it if nothing's there.

### 3. Draft

Show the draft in this format:

```
To: <recipient>
Cc: <anyone, or blank>
Subject: <subject>

<body>
```

Voice rules (from team `CLAUDE.md`):
- Short, direct, action-first. Lead with the ask or the answer.
- No "I hope this finds you well" / "Just checking in" / "Wanted to circle back".
- Explicit timezones when proposing times.
- Sign off with just the user's first name unless the context is formal/external.

Length rules:
- Most replies should be 3–7 sentences. Less if a one-liner will do.
- If you find yourself writing 3+ paragraphs, consider whether this should be a Notion doc + a short email linking to it — and suggest that to the user.

### 4. Wait, then…

Show the draft. The user edits or approves. Do not use the Google Workspace MCP's `send` tool until the user explicitly says "send it" (or equivalent). On approval, send and report back the message ID.

Common mistakes to avoid:
- Don't pre-fill a `send_at` or schedule. Just send when the user says send.
- Don't CC people the user didn't mention.
- Don't attach anything unless the user asked.
