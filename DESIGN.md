---
version: alpha
name: Misprint Goods — The Curator's Ledger
colors:
  paper: "#F6F4EF"
  paper-warm: "#FFFFFF"
  ink: "#22223B"
  ink-soft: "#1A1A2E"
  mute: "#5B5B70"
  rule: "#DAD7CE"
  accent: "#B45309"
  cream: "#EDE9E0"
  error: "#BA1A1A"
typography:
  display:
    fontFamily: Fraunces
    fontWeight: 900
    lineHeight: "1.1"
    letterSpacing: "-0.02em"
  body:
    fontFamily: Spline Sans
    fontWeight: 400
    lineHeight: "1.6"
rounded:
  sm: "0px"
  md: "0px"
googleFontsHref: "https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,900&family=Spline+Sans:wght@400;500;600&display=swap"
---

# Misprint Goods — The Curator's Ledger

Editorial gallery-shop. Factory seconds treated as catalogued museum specimens with wall cards.
Sharp 0px corners everywhere (the cut-paper / catalogue aesthetic); the only curved element is
the hand-drawn "curator's circle" annotation ringing each flaw. No box-shadows — depth comes from
the contrast between warm-paper background (`paper`) and stark-white surfaces (`paper-warm`) with a
1px `rule` outline. Fraunces Black for display + prices, Spline Sans for museum-label body/metadata.
Accent (`#B45309` misprint-orange) is reserved for annotations, the "flaw" underline, and the
"Loud and proud" severity badge — never decoration.

## How it maps to the Jay theme

The whole system lives in `src/styles/misprint-theme.css` as design tokens (`--bg-primary`, `--text-primary`,
`--accent`, `--font-display`, `--font-primary`, `--radius-*: 0`, `--shadow-*: none`). Every page's inline
`<style>` block references those tokens, so re-theming happens in one place. Signature motif classes:

- `.flaw-word` — off-register orange underline on a headline word
- `.reg-mark` — thin print-shop registration crosshairs in section corners
- `.editorial-rule` — 2px accent-tipped divider
- `.curator-svg` / `.curator-circle` — hand-drawn ellipse that draws in on the specimen image
- `.trust-chip`, `.badge.sev-loud|sev-cosmetic|sev-barely` — trust dots and flaw-grade badges
- `.museum-label` — the wall card that overlaps the hero specimen frame
