# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Prohibited without the user's explicit approval

Before any of these, say in Czech exactly what will be deleted, overwritten or published, and wait for a yes. Approval covers only that one action.

**Files and content**

- NEVER delete, move or rename files or folders.
- NEVER remove existing weeks, days, exercises, texts, links or page features, even if they look unused or outdated. If a requested change requires removing something, say so first.
- NEVER replace a whole file when a targeted edit is enough.
- NEVER overwrite a file before reading its current content.
- NEVER change anything outside this folder.

**Git and GitHub**

- NEVER commit or push. A push to `main` immediately changes the live page for players.
- NEVER discard uncommitted work: no `git reset --hard`, `git checkout -- <file>`, `git restore`, `git clean` or `git stash drop`.
- NEVER rewrite history or delete branches: no `git push --force`, `git commit --amend`, `git rebase` or `git branch -D`.
- NEVER change the repository settings, its visibility or GitHub Pages.

**Player data and privacy**

- NEVER make a change that loses players' saved ticks (see Constraints).
- NEVER put passwords, API keys, e-mail addresses or players' personal data in the repository. It is public.

After every change, list what was added, changed and removed.

## Language

- Communicate with the user in Czech.
- All text shown on the page and in `README.md` is Czech, addressed informally to the player ("ty"). This file stays in English.

## What this is

A mobile checklist web page for the winter football preparation of U17 and U19 players. A player opens a day, ticks off exercises and marks the day as done. The training content comes from F8 Academy (https://f8academy.cz/sekce/90); do not invent or alter exercises, sets or rest times without the user's plan.

Repository: https://github.com/faltas76-prog/zimni-priprava (branch `main`)
Live page (GitHub Pages): https://faltas76-prog.github.io/zimni-priprava/

## Running

Everything is in `index.html`: CSS, markup and vanilla JS, with no dependencies, build step, linter or tests. Open the file in a browser to run it, and check changes at phone width.

## Architecture of `index.html`

**Data.** A day is the array `[key, name, loadLabel, colorVar, subtitle, exercises]`:

- `key` is one of `po ut st ct pa so ne`, always in Monday-to-Sunday order (today's card is opened by index).
- `colorVar` is `hi`, `lo` or `off`, matching a CSS variable.
- Each exercise is the string `'name|details'`.

`DAYS` is week 1. `DAYS2` is a deep copy of it, patched with `change(day, exerciseName, newString)`. `DAYS3` (week 3) is written out in full.

**Weeks.** `WEEKS` drives the page. Each entry has `n`, `from`, `title`, `days`, `after` (HTML appended to a day, by day key), optional `extra` (a week-specific diagram that replaces `EXTRA` for that day) and `guide` (HTML for the help section). `from` is the unlock Monday as `[year, month, day]` with a 1-based month. Weeks unlock by the device clock, and the newest unlocked week is shown by default.

**Rendering.** `show()` loads the state of the selected week and redraws the week buttons, guide and days; `render(open)` builds the day cards. `EXTRA` (SVG diagrams) and `AFTER` (fallback notes) are keyed by day and apply to every week unless the week's `extra` or `after` overrides them.

**State.** Only in `localStorage`: `zima2026-t<n>` holds one week's ticks (`po_0` for an exercise, `po` for a completed day), and `zima2026-vzhled` holds the theme.

## Adding a week

Write the new week's days out in full, like `DAYS3`, and append an entry to `WEEKS`, unlocking on the following Monday. A new, unpublished week may have different exercises and order than the previous one. Things to watch:

- Do not use `change()` for new weeks: it only patches `DAYS2`, and if the exercise name before `|` does not match, the change is lost silently.
- If a week changes a drill shown in an `EXTRA` diagram (distances, step counts), give that week its own diagram in `extra`.
- Links the user's plan mentions but does not give (for example the home training for players without a gym): write the text without a link and ask for the URL.
- To preview a locked week, use a temporary copy outside the repository with its `from` set to a past date. Compare the data of the already published weeks before and after the edit; they must stay identical.

## Constraints

- Players already have saved progress. Do not rename the storage keys, and do not reorder, insert or remove exercises in a published week: ticks are stored by position and would move to a different exercise.
- The five mandatory days (`po`–`pa`) are hardcoded in `count()` and in the `max="5"` of the progress bar. Saturday is optional and Sunday has no "done" button.
- There are three themes: light, dark and `sulko` (the club SK Sulko Zábřeh). Dark colors are defined twice, in the `prefers-color-scheme` media query and in `[data-theme="dark"]`; change both. Use the CSS variables for new elements and check them in all three themes.
- `README.md` has a section for each week, including a table of changes against the previous week. Update it together with `WEEKS`.
