---
name: clone-basic
description: Use when the user wants to clone, copy or recreate an existing program, app, website or tool with only its most basic (core) features. Builds a minimal working version, not a full replica.
---

# Clone Basic

Rebuild a program the user already has, keeping only the core features that make it useful.

## Inputs to get first

If any of these is missing, ask for it in one short message before building:

1. **The program**: a URL, a file or folder path, a repo, a screenshot, or a short description.
2. **Output type**: default to one self-contained `index.html` (HTML, CSS and JS in one file, no external libraries, runs offline in modern Chrome, Firefox, Safari and Edge). Use another stack only if the user asks.

## Steps

1. **Study the original.** Open or read it. Use the program itself, its source, or its screenshots. Do not guess features you have not seen.
2. **List its features and cut hard.** Write a numbered list of what it does, then mark the 3 to 5 that the program cannot work without. Everything else is out: accounts, settings, themes, animations, integrations, edge-case handling, extra pages.
3. **Confirm the cut.** Show the user the kept and dropped lists in a few lines. Continue straight away unless they object.
4. **Build the minimum.**
   - One screen or one flow per kept feature.
   - Plain, readable layout. Copy the original's structure and wording, not its pixel-perfect look.
   - Semantic HTML (`button`, `form`, `label`), keyboard-usable, with a viewport meta tag and flexible units.
   - Every handler points to a function that exists. No stubs, no TODOs, no truncated code, no debug logging, no unused code.
   - Never use `eval` or `innerHTML` with user input. Validate form input and prevent default submission.
5. **Check it works.** Trace each kept feature end to end. For a web page, open it in the pre-installed browser and click through every control. Fix anything that fails.
6. **Report.** Give the file path, the kept features, and the dropped features in a few lines.

## Rules

- Only clone programs the user owns or has the right to copy. Do not copy another company's branding, logos or proprietary code.
- If the original is large, still deliver the smallest working slice first. Offer extra features afterwards; do not add them unasked.
- Do not commit or push unless the user asks.
