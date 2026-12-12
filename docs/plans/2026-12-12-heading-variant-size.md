---
ticket: decisions:follow-ups/f66-cluster-vision-deprecated-heading-variants
phases: [1]
status: active
branch: prog/follow-ups/f66-cluster-vision-deprecated-heading-variants
repos: [cluster-vision]
---
# Move Heading off the deprecated variants

greenrack's `Heading` deprecates `variant="headingSm|Md|Lg"`; the replacement is
`variant="heading" size="sm|md|lg"`. In greenrack's `presetOf`, both forms
resolve to the same `typePresets` key (`heading` + `sm` is `headingSm`), so the
rendered output is identical by construction. Six sites move (the ticket named
four; `circle-map.tsx:95,108` use `headingMd` too).

## Phase 1
- `layout.tsx`, `home.tsx` (x2), `diagram-page.tsx`, `circle-map.tsx` (x2).

## Code review
- cluster-vision: lang:typescript (no backend, no command line change)

## Verification
- `rg 'variant="heading[SML]'` over `web/app` finds none; typecheck, lint, tests pass.
- Browser check at 1280 and 390: computed font size and weight of each heading, base vs branch.
