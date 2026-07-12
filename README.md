# LinkedIn Inbound Engine — open blueprint

A safe, inbound-first system for turning LinkedIn into a steady source of the *right* conversations — without scraping, auto-connecting or mass DMs.

This repo is the **structure**, not a personalization. It documents *what the engine does* and the tasks it runs on autopilot, with placeholders where your details go. Clone it, fill in your ICP and templates, and you have a working inbound engine for your own niche.

> Built and open-sourced by [Climent Media](https://climentmedia.com). MIT licensed — use it, fork it, ship it.

---

## The idea in one line

**You give first.** Publish content the right people already want, offer a genuinely useful resource, and let anyone who raises their hand receive it automatically — a real deliverable, never a cold pitch. The people who want more self-select in.

## How it works

1. **Demand-led content** — posts written for a specific audience's real decisions, not generic tips.
2. **A lead magnet worth the comment** — each piece offers a useful system/checklist; the ask is one public keyword.
3. **Comment-to-DM capture** — everyone who comments the keyword gets an automatic, human-sounding DM with the resource itself.
4. **A conversation, not a funnel** — from there it's a normal conversation; the people who want help self-select.
5. **Paced and safe, every step** — publishing and messaging are paced, capped and approval-gated. No scraping, no auto-connect, no mass DMs.

## What you need to make it yours

The engine needs four things defined. Each has a template in this repo:

| You define | Where | Autopilot uses it for |
|---|---|---|
| **Your ICP** | [`blueprint/01-define-your-icp.md`](blueprint/01-define-your-icp.md) | Who the content and capture target |
| **Your content system** | [`blueprint/02-content-system.md`](blueprint/02-content-system.md) | What to post and how often |
| **Your lead magnets** | [`blueprint/03-lead-magnets.md`](blueprint/03-lead-magnets.md) | The resource people comment for |
| **Your automation + limits** | [`blueprint/04-comment-to-dm-automation.md`](blueprint/04-comment-to-dm-automation.md) · [`05-safety-and-limits.md`](blueprint/05-safety-and-limits.md) | The comment→DM flow and safe caps |

Fill in [`config.example.md`](config.example.md) (copy it to `config.md`) and you have the whole engine parameterized in one place.

## The autopilot task list

What the engine actually runs, week to week — see [`blueprint/06-weekly-loop.md`](blueprint/06-weekly-loop.md):

- Publish the week's posts on a paced schedule (never all at once).
- Watch each lead-magnet post for the keyword.
- On a match: reply to the comment, then send the resource by DM (resource first).
- Follow up once, only if there's no reply, after a delay.
- Respect daily action caps and quiet hours; skip anyone on the do-not-engage list.
- Nothing publishes or sends without your approval gate.

## Repo structure

```
README.md                     you are here
LICENSE                       MIT
config.example.md             one place for your ICP, keywords, caps
blueprint/
  01-define-your-icp.md
  02-content-system.md
  03-lead-magnets.md
  04-comment-to-dm-automation.md
  05-safety-and-limits.md
  06-weekly-loop.md
templates/
  content-angles.md           reusable post angles (fill with your topic)
  comment-reply.md            comment-reply templates
  dm-sequence.md              first DM + follow-up templates
```

## Principles (do not remove these)

- **Consent-first.** People opt in by commenting. You send them what they asked for.
- **A real resource before any pitch.** The first DM delivers value, full stop.
- **Paced, capped, approval-gated.** The behaviour that gets accounts flagged — scraping, auto-connect, blasting DMs — is exactly what this engine does *not* do.
- **Honest.** Say what's true. No fake proof, no guarantees.

## Running it

This blueprint is tool-agnostic — the flow works with any LinkedIn scheduler/automation that supports keyword-triggered comment replies and DMs. Climent Media runs it on a governed LinkedIn MCP; you can wire the same steps into your stack of choice.

## Credit

Made by [Climent Media](https://climentmedia.com) — an AI advertising & automation studio. If this helps you, a link back is appreciated but not required.
