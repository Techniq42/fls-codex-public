# Transparency & Layered Visibility

This project is open-source by destination. Some surfaces are gated for pacing and perceived value, not protection. This doc describes what is visible where, and why.

## Why layers exist

Movement infrastructure that goes viral too early dies in the noise. We use layered visibility to:

- Pace the introduction so early signal stays high.
- Make the work feel valuable enough to actually install and use.
- Let the most curious self-select forward through each curtain.

None of these layers are about hoarding the work. The destination is fully open-source. The curtains are choreography.

## The layers

### Layer 0 — Fully public, actively distributed

Findable, copyable, shareable. We *want* you to take this and run with it.

- [`Techniq42/regen-retrainer`](https://github.com/Techniq42/regen-retrainer) — the Regen Retrainer Prompt. Install it in your AI of choice.
- [`Techniq42/fls-codex`](https://github.com/Techniq42/fls-codex) — architect-facing canon. Master codex, room intelligence, toolkit registry, routing logic, field guides.
- Field Guides on `livingsys.org` and `fieldguide.livingsys.org`.

### Layer 1 — Public but not promoted

Visible to anyone who follows the trail. Not surfaced in marketing. The build itself is the Easter egg.

- [`Techniq42/livingsys`](https://github.com/Techniq42/livingsys) — the Edge Runner Gateway app. Sorting hat, opt-in flows, Supabase Edge Functions, migrations, commit history showing how this was built.
- [`Techniq42/fls-ghl-infrastructure`](https://github.com/Techniq42/fls-ghl-infrastructure) — GHL marketing-stack mapping doc.

If you found these and you're reading this, you're probably the audience we're hoping to find. Reach out.

### Layer 2 — Soft-gated (today)

Gated for now. Will open as the surrounding context catches up.

- The editing suite (the operator-facing dashboard for response drafting and routing).
- The Reddit Radar (community-conversation surfacing tool).

These are gated because using them out of context produces the wrong outcomes. They will be opened once the codex around them is dense enough to support solo use.

### Layer 3 — Internal only

Not public. Not because it's secret, but because it would be confusing or actively unsafe to surface.

- `fls-companion-brain` — internal build prompts, strategic synthesis notes, working drafts.
- `fls-n8n-private` — live n8n workflow exports (contain webhook URLs and credentials).
- Live API keys, OAuth tokens, and any `.env` values.

## What is *not* a security boundary

A few things that look like "protected" content but aren't:

- **Git history.** Earlier commits in this and adjacent repos contain identifiers (e.g. a GHL Location ID) that were later redacted. We left history intact on purpose. A Location ID alone is not a credential; it identifies a sub-account, not authorizes access. Anyone willing to dig the history out is exactly the kind of investigator we want to surface, and we trust them with what they find.
- **Repo names with the word "public".** Legacy from the early build. The naming will normalize over time.
- **References to internal docs.** If a public file mentions `fls-companion-brain`, that's a pointer, not a leak. The brain stays private.

## How to engage

- **Use the work.** Install the Retrainer. Read the Codex. Try the Field Guides.
- **Borrow the architecture.** The point of surfacing the architect-side components is that you can wire your own community node with them. Fork freely.
- **Tell us what's missing.** Open an issue, or reach out via [livingsys.org](https://livingsys.org). The codex grows by use, not by edict.

## Maintained by

Fellowship of Living Systems (FLS) — the 501(c)(3) IP vault and stewardship vehicle.
Regenerative Impact Alliance (RIA) — the education and tooling arm.

Questions about the layered model itself: open an issue on this repo.
