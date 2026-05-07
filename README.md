# fls-codex-public

**Architect-facing open-source canon** for the Fellowship of Living Systems / Regenerative Impact Alliance. This repo is intentionally public so anyone trying to set up similar community-of-practice infrastructure can borrow the open-source pieces they need.

This is the **Architect** side of the sorting hat. The goal is to surface what you'd need to wire your own community node — not to lock it up.

## What lives here

- `MASTER_CODEX.md` — the orientation doc and the index for everything else
- `room_intelligence.md` — schema and method for capturing room story / rules / connection pattern
- `routing_logic.md` — how (room × situation × HWR) compiles into a response level + toolkit
- `toolkit_registry.md` — curated tools surfaced with short personal stories
- `relationship_arc.md` — the lurker-to-ally arc and how it ladders to the value stack
- `field_guides/` — publishable Field Guides (Fire Defense first)
- `tool_profiles/` — tool-by-tool short stories
- `voice_examples/` — voice and tone examples for each room
- `context_lenses/` — reusable lenses (regenerative, military, edgerunner) for evaluating situations
- `district_allies/` — ally profiles (publishable bios only)

## What does **not** live here

- Build prompts and strategic edge synthesis (private)
- The 157-page Regen Retrainer source-of-truth (private; public mirror lives at `Techniq42/regen-retrainer`)
- Operational orchestration (private; lives in `fls-n8n-private` and `fls-supabase-core`)

## Companion structure

| Repo | Role | Visibility |
| --- | --- | --- |
| `fls-codex-public` | Architect canon | Public |
| `regen-retrainer` | 157-page Regen Retrainer Prompt distribution | Public |
| `livingsys` | Edge Runner Gateway front-end (Lovable-rendered) | Public |
| `fls-companion-brain` | Internal canon, build prompts, retrainer source-of-truth | Private |
| `fls-supabase-core` | Canonical migrations + edge functions | Private |
| `fls-n8n-private` | n8n automation engine | Private |
| `fls-ghl-infrastructure` | GHL marketing infra | Private |

## The HWR lens

Everything here classifies against three axes:

- **Health** — physical, mental, spiritual
- **Wealth** — income, assets, operations
- **Relationship** — self, intimate, community, institution

HWR is not a frame to push onto people — it's a lens to figure out *what they actually need* before deciding whether to say anything at all.

## Default response level: silence

The routing logic defaults to silence. Escalation to comment / reply / tool-link / story-link only happens when the room's connection pattern and the contact's relationship arc support it.

## License

TBD — will land as something permissive but with an attribution clause that respects the regenerative attribution norms.
