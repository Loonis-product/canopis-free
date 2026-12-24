# Canopis Free: design

White pages, linen panels, one field green and a deep forest band. Calm and grounded, like a farm journal. Large photos of land and people carry the feeling.

## Color roles

Sections read roles, never colors.

| Role | Value | Use |
|---|---|---|
| `--role-page` | #ffffff | Page background, and text on photos or on the forest band |
| `--role-surface` | #f7f6f2 | Linen sections and small cards |
| `--role-surface-2` | #f0eee8 | The frame of the header menus |
| `--role-ink` | #1f2420 | Headlines and text |
| `--role-ink-soft` | #565f50 | Longer text |
| `--role-ink-muted` | #5f6357 | Labels and small notes |
| `--role-line` | #e2e0d6 | Borders |
| `--role-accent` | #3f6b3e | Main buttons, dots, small labels |
| `--role-accent-deep` | #2d4f2d | The band with the numbers, the footer |
| `--role-accent-soft` | #e5ecdc | Light buttons on photos, small tags |

One color family only. `npm run recolor -- "#0b6e4f"` changes the three accents, the logo and the icons together.

## Type

- Lora, normal weight, for headlines, big numbers and quotes. Manrope for everything else.
- Headline classes: `h1-hero_heading` for the first screen, `section-heading` for a section, `is-light` on dark.
- Text class under a headline: `section-head_text`.
- A small label with a dot stands above most headlines: `eyebrow` with `eyebrow_dot` and `eyebrow_text`, `is-light` on dark.
- One `h1` on the page.

## Shape and space

- Photos and cards have 20 px corners. Buttons and tags are full pills.
- Cards have a thin border and no shadow.
- Section content sits in `padding-global`, then `container-default`.
- Most section heads have the headline on the left and one button on the right: `section-head`.
- Buttons: `button` on white, `button is-secondary` for the second one, `button is-alternative` and `button is-ghost` on photos and on the band.

## Pictures

- Real places and people in natural light: fields from above, hands at work, late sun. Earthy colors.
- Text on a photo needs the dark layer `cover-scrim` between them.
- Line drawings are thin, in the two greens.

## Writing

- Plain and exact. Say what is measured, how, and who checks it.
- Headlines up to 9 words, lead texts up to 25.
- Use real numbers from the owner, with their unit. No number is better than an invented one.
- No claims such as "carbon neutral" or "sustainable" without the proof next to them.
