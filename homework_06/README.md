# Homework — Restyle an Ugly Page

⏱️ ~45 minutes · 🧍 Alone.

You're given `recipe.html` — a plain, unstyled recipe page — and an empty `styles.css`
(already linked). Your job: make it **readable and pleasant** using only CSS. Do **not**
change the HTML structure (you may add `class`/`id` attributes if you want).

---

## Requirements (all in `styles.css`)

1. Set a base `font-family` and `color` on `body`, constrain the width with `max-width`,
   and center it (`margin: 0 auto`).
2. Improve readability with `line-height` on `body` (try `1.5`–`1.7`).
3. Style the headings (`h1`, `h2`) distinctly from body text.
4. Use at least one **class** selector and one **id** selector.
5. Use a **descendant** selector.
6. Give at least one section a `background-color`, `border`, `border-radius`, and
   `padding`.
7. Style the ingredient list or steps so they're easy to scan.

The bar is "a stranger would happily read this," not "award-winning design."

---

## Rules
- CSS only — don't restructure the HTML.
- No layout frameworks; no Flexbox/Grid needed yet (that's coming).

## Submitting
```
git add .
git commit -m "Session 6 homework: restyle recipe page"
git push
```

## Reflect (one line each)
- Which single change made the biggest difference to readability?
- Did any rule get overridden by another? Which won, and why (specificity or order)?

Check against `CHECKLIST.md`.
