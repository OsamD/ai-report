# DESIGN.md — AI Index 2026 × Inside CHANEL

## Style Prompt

Inspired by the *Inside CHANEL* series — austere, architectural luxury. Black canvas with warm-cream text and measured gold accents. Every frame breathes. Headlines arrive in thin ALL CAPS serif with wide tracking; data speaks in clean tabular figures. Nothing decorates without purpose. The aesthetic is editorial restraint: one element enters, holds, lets the viewer absorb it, then another arrives. Silence and space are as deliberate as the type.

## Colors

| Role       | Hex       | WCAG on bg | Notes                                         |
|------------|-----------|------------|-----------------------------------------------|
| Background | `#0c0c0b` | —          | Near-black, slightly warm — not void          |
| Foreground | `#f0ece2` | 16.8:1 AAA | Warm cream — Chanel blanc                     |
| Gold       | `#c9a84c` | 8.1:1 AAA  | Signature Chanel gold — accent only           |
| Muted      | `#a8a49e` | 7.26:1 AAA | Secondary labels, dividers (RGAA-safe)        |
| Dark gold  | `#b8965a` | 6.48:1 AA+ | Subtle decorative use, footer text            |
| Subtle     | `#7a7672` | 4.56:1 AA  | Large text only (≥18px or bold ≥14px)         |

> **CHANEL digital palette (extracted from chanel.com/fr)**: `#000000`, `#1d1d1d`, `#333333`, `#767676`, `#9b9b9b` on white. Our dark-mode equivalent maps `#f0ece2` ↔ `#1d1d1d` and `#a8a49e` ↔ `#767676`.
>
> Note: CHANEL uses **no gold** in digital — gold is packaging/print only. Gold is kept here per the editorial brief.

## Typography

- **Display / Headlines**: `Cormorant Garamond`, weight 300, ALL CAPS, `letter-spacing: 0.18em` — Didone substitute for proprietary `abchanel-corpo`
- **Data / Numbers**: `Inter`, weight 200, tabular nums — thin weight creates visual contrast against firm labels
- **Labels / Eyebrows**: `Inter`, weight **400**, ALL CAPS, `letter-spacing: 0.08–0.1em` — aligned to CHANEL's 1px letter-spacing on 12px text
- **Body / Descriptions**: `Inter`, weight 300, `font-size: 14px`, `line-height: 1.55`, `letter-spacing: 0.005em` — matches CHANEL Helvetica 14px/300/19.6px line-height
- Rule: Two sizes max per scene. Headlines 44–76px (clamp). Section numerals 13px. Data numbers 48–148px.

### CHANEL Authentic Spec (reference only — `abchanel-corpo` is proprietary)
| Usage        | Font           | Size | Weight | Case      | Letter-spacing |
|--------------|----------------|------|--------|-----------|----------------|
| Nav items    | abchanel-corpo | 12px | 600    | uppercase | 1px            |
| Hero heading | abchanel-corpo | 30px | 600    | uppercase | default        |
| Hero subtitle| abchanel-corpo | 12px | 600    | uppercase | 1px            |
| CTAs         | abchanel-corpo | 11px | 600    | lowercase | default        |
| Body copy    | Helvetica      | 14px | 300    | mixed     | 0.1px          |

## Motion Rules

- Entrances: `power1.out` or `sine.out` — nothing snaps, everything glides
- Timing: 0.8–1.2s entrance duration, 0.3–0.5s stagger between elements
- Long holds (3–5s) — luxury takes its time
- Transitions: **Calm blur crossfade** — 25px blur, 0.6s blur-in, 0.5s hold at abstract, 0.6s resolve
- Ambient: hairline gold rules pulse slowly (opacity 0.3→0.6, scale 1→1.002, sine.inOut, 4s repeat)
- Ghost text: large cream letters at 3% opacity, slow drift upward (y: -8px over 12s)

## What NOT to Do

1. No gradient text (`background-clip: text`) — flat cream on black only
2. No neon, cyan, or purple accents — gold is the only accent color
3. No fast cuts or snappy eases — this is not a tech startup video
4. No borders or box shadows on content cards — white space defines structure
5. No emoji, icons, or decorative imagery — pure typography and geometry
