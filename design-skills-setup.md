# Design Skills Setup — Rent Manager

Install all from your project root. Grok Build reads skills from the shared folder automatically.

## 1. Impeccable (Paul Bakaus)
Audit, critique, and polish commands. 60 slop checks.
```
npx skills@latest add paulbakaus/impeccable
```
Usage: `/impeccable audit` then `/impeccable polish`

## 2. Design Review (Superfuture)
Ranked findings: blocking → important → polish. WCAG ratios, tap targets, spacing.
```
npx skills@latest add Superfuture/design-review
```
Usage: `design review https://rentmanagerug.com`

## 3. UI UX Audit (EnchStyle)
Renders pages at phone, tablet, desktop. Scores 16 categories 0-100.
```
npx skills@latest add enchstyle/ui-ux-audit
```

## 4. ui-verification (mblode)
Browser probes: focus, hit targets, overflow, themes, failed requests.
```
npx skills@latest add mblode/agent-skills --skill ui-verification
```

## 5. web-design-guidelines (Vercel)
Fetches Vercel's guidelines, returns findings with file:line numbers.
```
npx skills@latest add vercel/web-design-guidelines
```

## 6. pretty-ui (ummydev)
Audits app, generates 3 design directions, saves your pick as DESIGN.md.
```
npx skills@latest add ummydev/pretty-ui
```
Usage: "Make this look less AI-generated."

## Verify
```
grok inspect
```
Lists every skill loaded and its path. If one is missing, check ~/.claude/skills/ or .claude/skills/ in the repo.

## Suggested order
1. ui-verification — find where users get stuck
2. Design Review — get ranked fixes
3. Impeccable polish — apply them
4. pretty-ui — lock the direction in DESIGN.md
