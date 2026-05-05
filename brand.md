# Dialed Fitness — Brand Reference

The single source of truth for fonts, colors, and voice across every Instagram post, Story, ad, screenshot, and graphic.

If you make a thing, it should pass two tests:
1. **Could a stranger identify it as Dialed Fitness from a thumbnail** because of the lime + Syne combo?
2. **Could a serious lifter or working coach take it seriously** — does it sound like a coach wrote it, not a SaaS team?

If yes to both, ship it.

---

## Colors

Pulled directly from the app (`src/app/globals.css`). Use these hex values exactly. Don't approximate in Canva or Photoshop — pick the swatch.

| Role | Hex | When to use |
|---|---|---|
| Background | `#0d0d0f` | Default Reel/carousel background. Near-black, never pure `#000000`. |
| Surface | `#161618` | Card layers in mockups (e.g. when showing a workout card on top of the bg). |
| Surface 2 | `#1e1e21` | Nested layer (set rows, input fields). |
| **Accent (lime)** | `#c8f135` | The brand color. Every post uses this somewhere — text highlight, button, underline, accent bar, single shape. Non-negotiable. |
| Accent 2 (mint) | `#3dffa0` | "Win" callouts: PRs, streaks, completed states. Pair with lime as a gradient. |
| Orange | `#ff751f` | Streak / urgency. Use sparingly. |
| Red | `#ff5c5c` | Pain points, "before" state, missed workouts. Never on its own without accent on the same canvas. |
| Text | `#f0f0f0` | Body copy on dark backgrounds. |
| Muted | `#9a9aa8` | Subtitles, ALL-CAPS labels, captions inside graphics. |

**Signature gradient:** `linear-gradient(90deg, #c8f135, #3dffa0)`
Use as a 3px top stripe on cards, an underline beneath hooks, or a transition wipe between Reel cuts.

---

## Type

| Use | Font | Weight | Tracking | Notes |
|---|---|---|---|---|
| Hooks, big numbers, post titles | **Syne** | 800 | `-0.5px` to `-1px` | Tight. Heavy. Use for anything you want to punch. |
| Body copy, captions, paragraphs | **DM Sans** | 400–500 | normal | Calm, readable, modern. |
| Section labels ("DAY 1 / 4", "PRESCRIBED", "STREAK") | **DM Sans** | 600 | `+1.2px to +1.4px` | ALL CAPS. 10–11px. Muted color (`#9a9aa8`). |

Both fonts are free on Google Fonts. Install them in Canva once and reuse.

**Type rules:**
- Headlines max 6 words. If it's longer, cut it.
- Numbers in Syne. Always. `36px` for hero stats, `20px` for secondary.
- Never use Syne for body copy — it'll look like a logo, not a sentence.
- Never set body copy below 14px on a 1080×1080 graphic.

---

## Layout

- Card radius: **20px** everywhere. Buttons: **50px** (pill).
- Padding inside cards: **16–24px**.
- 1080×1920 for Reels and Stories. 1080×1350 for carousels (4:5 portrait gets max feed real-estate). 1080×1080 for static proof posts.
- Safe zones: keep critical text out of the bottom 320px of Reels (Instagram UI eats it). Out of top 200px on Stories (avatar + handle).

---

## Voice

Sound like a working coach, not a SaaS company.

**Do**
- Plain words. "Stop guessing your 1RM" beats "leverage data-driven insights".
- Numbers > adjectives. "12 seconds" beats "fast". "6 modalities" beats "comprehensive".
- Punch the first sentence. Cut anything before the verb.
- Use "I" (Merel speaking) or name a specific coach/athlete. Never use "we" alone — it sounds like a faceless company.
- Concrete > abstract. "Your spreadsheet is lying to you" beats "improve your tracking".

**Don't**
- "Powerful platform", "seamless workflow", "unlock your potential", "elevate your training", "game-changer", "next-level".
- Emoji clusters. One emoji max per caption — often zero.
- Hashtag spam. 5–10 targeted, not 30 generic.
- All caps in body copy (only labels).
- Question-as-hook unless the answer is genuinely surprising.

---

## Mockups (when showing the app inside a graphic)

The app already has the visual signature you want — use real screenshots when possible. When you do build a mockup in Canva:

- Wrap any "card" mockup in a `#161618` rounded rectangle (20px radius), 1px border `rgba(255,255,255,0.07)`.
- A 3px top stripe in the lime→mint gradient signals "this is a Dialed card."
- Stats look like: muted ALL-CAPS label on top, Syne 36px number below, optional muted sub-line.
- Avatars are circles with the lime→mint gradient as background, initials in Syne 700, color `#000000`.

---

## Quick reference

```
Lime    #c8f135   Mint   #3dffa0   Orange  #ff751f
Red     #ff5c5c   BG     #0d0d0f   Surface #161618
Text    #f0f0f0   Muted  #9a9aa8

Heading: Syne 800
Body:    DM Sans 400–500
Labels:  DM Sans 600 ALL CAPS +1.2px tracking, muted, 10–11px
Radius:  20px (cards), 50px (buttons)
Gradient: 90deg, #c8f135 → #3dffa0
```
