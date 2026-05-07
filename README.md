# fls-codex

**Architect-facing open-source canon** for the Fellowship of Living Systems / Regenerative Impact Alliance. This repo is intentionally public so anyone trying to set up similar community-of-practice infrastructure can borrow the open-source pieces they need.

This is the **Architect** side of the sorting hat. The goal is to surface what you'd need to wire your own community node — not to lock it up.

> See [`TRANSPARENCY.md`](./TRANSPARENCY.md) for the full layered-visibility model and what is and isn't gated, and why.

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
- Operational orchestration secrets / live credentials (private)

## Companion structure

| Repo | Role | Visibility |
| --- | --- | --- |
| `fls-codex` | Architect canon | Public |
| `regen-retrainer` | 157-page Regen Retrainer Prompt distribution | Public |
| `livingsys` | Edge Runner Gateway front-end (Lovable-rendered) | Public |
| `fls-ghl-infrastructure` | GHL marketing-stack mapping | Public |
| `fls-companion-brain` | Internal canon, build prompts, retrainer source-of-truth | Private |
| `fls-n8n-private` | n8n automation engine exports (live webhook URLs) | Private |

## The HWR lens

Everything here classifies against three axes:

- **Health** — physical, mental, spiritual
- **Wealth** — income, assets, operations
- **Relationship** — self, others, place

HWR is the routing dimension that decides what tool / story / response level fits a given moment in a given room.

## The three pedigrees

The codex synthesizes three operating lineages:

- **Regenerative** — living-systems thinking, ecological design.
- **Military** — operational discipline, mission planning, AAR.
- **Edgerunner** — frontier-builder pragmatism, leverage hacking.

The Regen Retrainer prompt is the AI-facing distillation of this synthesis.

## How to use this

1. Install the [Regen Retrainer](https://github.com/Techniq42/regen-retrainer) in your AI of choice.
2. Read `MASTER_CODEX.md` for orientation.
3. Pick a room you actually live in. Read the matching `voice_examples/` and `context_lenses/`.
4. Compile your own prompt for that room from `routing_logic.md`.
5. Run it. Tell us what's missing.

## Maintained by

Fellowship of Living Systems (FLS) — the 501(c)(3) IP vault and stewardship vehicle.
Regenerative Impact Alliance (RIA) — the education and tooling arm.
