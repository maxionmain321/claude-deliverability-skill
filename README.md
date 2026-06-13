# Cold Email Deliverability Skill - for Claude Code

A real, runnable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that **diagnoses and fixes cold-email deliverability incidents**. Not a PDF, not a checklist you have to remember to follow - a skill your agent runs *with* you.

Tell Claude Code *"check deliverability"* (or *"reply rate dropped"*, *"my domain got blacklisted"*, *"emails landing in spam"*) and it:

1. **Phase 1 - diagnoses.** Pulls your inbox/campaign health, groups inboxes by domain, runs ~12 gate audits (the 1% rule, tiered bounce thresholds, warmup-blocked detection, Microsoft shadow-ban detection, placement, DNS auth…) and tells you exactly what's red.
2. **Phase 2 - fixes.** If anything trips, it drops straight into the matching runbook - 7 of them (A–G) plus 3 SOPs and a 72-hour total-failure protocol - and walks you through the time-ordered fix.

It's the difference between *"deliverability looks bad"* and *"domain X is structurally burned, here's the swap; campaign Y is a copy-fingerprint burn, here's the rebuild."*

Open [`visual.html`](visual.html) in a browser for the one-page map of the whole thing.

---

## Why a skill instead of a doc

A doc tells you what to do. A skill *does it with you*: it pulls your live numbers, applies the thresholds, and routes to the fix - in your agent, in context, while you're staring at the fire. The runbooks below are the same ones used to run outbound for real B2B clients; the difference here is you can **run them**, not just read them.

---

## Install

**Option A - clone and copy the folder (simplest):**

```bash
git clone https://github.com/maxionmain321/claude-deliverability-skill.git
cp -r claude-deliverability-skill/check-deliverability  /path/to/your/project/.claude/skills/
```

**Option B - global (available in every project):**

```bash
cp -r check-deliverability  ~/.claude/skills/
```

That's it. The skill is the `check-deliverability/` folder (a `SKILL.md` + two reference files). Claude Code auto-discovers it by its description - no config, no registration.

Verify it loaded: in Claude Code, type `/` and look for `check-deliverability` in the skill list, or just say *"check deliverability."*

---

## Setup - connect your sending platform

The skill is **platform-agnostic**. To let it pull live numbers in Phase 1, give Claude Code read access to wherever you send, one of:

- **An MCP server for your platform** (recommended). There are MCP servers for Instantly, Smartlead, PlusVibe, and others - install one per [the MCP docs](https://docs.anthropic.com/en/docs/claude-code/mcp). The skill calls generic actions: *list accounts*, *get warmup analytics*, *get campaign analytics*.
- **Or a REST API key.** Store it in an env var / `.env` (never hard-coded). The skill's `references/diagnostics.md` has example `curl` calls for the common platforms.

**No platform connection?** The skill still works as a guided runbook - you paste in your numbers, it routes you to the fix. You just lose the automatic Phase-1 pull.

The DNS/blacklist diagnostics (`dig`, MXToolbox, mail-tester) need nothing but a terminal and a browser.

---

## Use it

Just talk to it:

- *"check deliverability"* → full Phase-1 audit + a flagged summary table.
- *"reply rate dropped on my main campaign"* → Runbook A (with the overnight-vs-gradual classifier).
- *"I'm getting 550 5.7.708 bounces"* → Runbook G (shared-IP-pool event, not your domain's fault).
- *"half my inboxes on one domain went warmup-blocked"* → zombie-protocol flag-and-confirm.

It will **ask before anything destructive** - it never auto-kills a domain or inbox.

---

## Gotchas (read these - they'll save you a week)

- **It asks before it kills.** Domain-wide and inbox kills are always flag-and-confirm, never automatic. The blast radius of a wrong kill is too high. If you want it more autonomous, that's your call to loosen.
- **Cancellation order matters.** When you retire mailboxes: cancel the subscription at the *provider* FIRST, then delete from the *sequencer*. Reverse that and you get zombie billing - paying for mailboxes that no longer send.
- **Thresholds are starting points, not law.** Some verticals run structurally looser. A reply rate that's "below average" in one market can be the right call in another given the ACV. Calibrate to your own book.
- **Burned copy re-burns new infra.** When you swap to fresh domains/inboxes, never reuse the copy that burned the last batch - it just fingerprints the new ones. New infra ships with new copy, day one.
- **Empty DNS output ≠ broken DNS.** Right after provisioning, an empty `dig` result is usually propagation lag (wait 15–30 min), not a real miss.
- **Microsoft is far stricter than Google.** New Microsoft inboxes need a 30-day pure-warmup ramp before any cold send (SOP-3). The Microsoft shadow-ban (Runbook F) and `550 5.7.708` (Runbook G) failure modes are Microsoft-specific and silent - 0 bounces, 0 replies, no flag.
- **`dig` is Unix-y.** On plain Windows, use `nslookup -type=TXT` or run inside WSL/Git Bash.
- **Calibrate the platform examples.** The reference files lean on Instantly/PlusVibe for concrete examples. Swap the tool/endpoint names for your platform - the *logic* is identical.

---

## What's inside

```
check-deliverability/
  SKILL.md                      the runnable skill (Phase 1 audits + Phase 2 runbooks A–G + SOPs)
  references/
    symptom-matrix.md           symptom → cause → fix lookup table
    diagnostics.md              dig / curl / blacklist commands + the 1% rule query
visual.html                     one-page visual map of the whole flow
```

---

## License

MIT - use it, fork it, ship it in your own stack. See [LICENSE](LICENSE).

---

*Built in the open by [Maxionlabs](https://maxionlabs.com). We run a B2B outbound agency as a Claude Code operator system and publish the frameworks as we build them. If this saved you a burned domain, that's the point. Follow along on X / YouTube.*
