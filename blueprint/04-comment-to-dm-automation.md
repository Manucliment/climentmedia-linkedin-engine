# 04 · Comment-to-DM automation

This is the engine's core loop: someone comments the keyword, they get the resource by DM. Automatically, but human-sounding, and safe.

## The flow

```
post publishes  ->  watch its comments for KEYWORD
   on match:
     1. reply to the comment           (public, warm, short)
     2. send a DM with the RESOURCE    (resource first, no pitch)
     3. wait FOLLOW_UP_DELAY
     4. if no reply -> send ONE follow-up, then stop
   always:
     - respect MAX_ACTIONS_PER_DAY and QUIET_HOURS
     - skip anyone on DO_NOT_ENGAGE
     - never act without the APPROVAL_GATE satisfied
```

## The four messages (templates in `/templates`)

1. **Comment reply** — public, one line, acknowledges them by first name. ([`templates/comment-reply.md`](../templates/comment-reply.md))
2. **First DM** — delivers the resource link immediately, then one light question. ([`templates/dm-sequence.md`](../templates/dm-sequence.md))
3. **Follow-up** — sent once, only if no reply, after a delay. Helpful, not pushy.
4. **Stop** — after the follow-up, the automation goes quiet. No third message.

## Rules that keep it human

- **First name only**, and only if you have it. No `{{firstName}}` showing up raw.
- **Resource in the first DM.** They asked for it — deliver before anything else.
- **One follow-up, ever.** Two is nagging; the automation must hard-stop.
- **A real inbox after that.** Once they reply, a human takes over. The automation's job is done.

## What it must never do

No auto-connect, no scraping, no bulk/broadcast DMs, no messaging people who didn't opt in by commenting. Those are the behaviours that get accounts restricted — and they break the consent the whole system is built on.
