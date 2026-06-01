# Visual Prototype Layer — Bot Intake Pipeline

> Standalone HTML diagrams generated from bot specs. Each file is a self-contained visual that Jess and Farid use to validate bot logic before it enters the build queue.

---

## How it fits in the pipeline

```
Layer 1 — Bot Intake Form (Airtable)
    Jess/Farid describe a bot in plain language
            ↓
Layer 2 — Bot Intake Translator (Claude via n8n)
    Converts the brain dump into a structured technical spec
            ↓
Layer 3 — Visual Prototype ← this repo
    HTML diagram generated from the spec
    Linked in Airtable → Spec File Link field
    Jess/Farid validate logic visually before build begins
```

---

## Prototypes

| Bot | Diagram | Spec | Status |
|-----|---------|------|--------|
| Gabrielle Sales | [prototypes/gabrielle-sales-flow.html](prototypes/gabrielle-sales-flow.html) | [specs/Gabrielle_Sales_Build_Spec.md](specs/Gabrielle_Sales_Build_Spec.md) | ✅ Live |

---

## Repo structure

```
prototypes/    Visual diagrams — one self-contained HTML file per bot
specs/         Build specs — source of truth for each bot's logic
docs/          Project documentation and briefs
```

---

## Adding a new diagram

1. Get the bot's translated spec from `bot_intake_queue.Structured Spec` (Airtable) or from `specs/`
2. Copy `prototypes/gabrielle-sales-flow.html` as a starting template
3. Replace the `botSpec` object at the top of the file with the new bot's data — **that's the only thing that changes**
4. Save as `prototypes/{bot-slug}-flow.html`
5. Paste the file URL into the `Spec File Link` field (`fldACZgMJYFOCI6iZ`) of the bot's record in `bot_intake_queue`

---

## Brand tokens

| Token | Value |
|-------|-------|
| Font | Poppins (Google Fonts) — 400/500/600/700 |
| Primary teal | `#32BDAE` |
| Teal light (bg) | `#e8f8f7` |
| Dark | `#1D1D1D` |
| Red (blocks) | `#ef4444` |
| Red light (bg) | `#fef2f2` |
| Green (pass) | `#22c55e` |
| Amber (warning) | `#f59e0b` |
| Border radius — nodes | `14px` |
| Border radius — pills | `6px` |

---

## Related issues

| Issue | Title | Status |
|-------|-------|--------|
| [#51](https://github.com/happen-ventures/hv-hub-v2/issues/51) | Visual prototype layer — Bot Intake Pipeline | 🔨 In progress |
| [#8](https://github.com/happen-ventures/hv-hub-v2/issues/8) | Maestro rename inventory (ClawBot references) | ⏳ Pending |

---

## Airtable references

| Resource | ID |
|----------|----|
| Bot Master DB | `appUDQ65M1lSnSM5p` |
| `bot_intake_queue` table | `tblnJo1mB2AAjg60K` |
| `Spec File Link` field | `fldACZgMJYFOCI6iZ` |
| Bot Intake Form (public) | [shr1UrtH4elM9FJ8r](https://airtable.com/appUDQ65M1lSnSM5p/shr1UrtH4elM9FJ8r) |
