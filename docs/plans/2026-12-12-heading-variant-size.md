---
ticket: decisions:follow-ups/f66-cluster-vision-deprecated-heading-variants
phases: [1]
status: done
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
- `rg 'variant="heading[SML]'` over `web/app`: 0 matches. `npm run typecheck`, `run lint` and `npm test -- --run` in `web/`: exit 0 (greenrack-ui 7.11.0 installed, which has `size`).
- Browser check (chrome-devtools, mock API, base origin/main vs branch, 1280 and 390): computed font-size, weight, line-height, letter-spacing identical on every h1/h2 measured. Layout h2 20px/600/28px/-0.4px; home h1 30px/700/36px/-0.6px; circle-map and dependencies h1 24px/600/32px/-0.48px.
- Not covered by the browser: home `h2` (headingSm; needs data not found) and circle-map's "No flow data available" h1; both use the same `presetOf` mapping as the covered sites.

## Implementation review
- implementation-review (opus): approve-with-changes; both findings were the missing browser result and verification observations, recorded above. Plan conformance at all six sites holds.
