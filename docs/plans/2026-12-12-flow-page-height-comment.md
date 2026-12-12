---
ticket: decisions:follow-ups/f64-cluster-vision-flow-page-height-comment
status: active
---
# Flow page height comment matches the CSS module

`web/eslint.config.js` says the flow page is `height: calc(100vh - 4rem)`;
`diagram-page.module.css` draws `calc(100vh - 2 * var(--gr-spacing-xl))`.
Change the comment to the current rule, one comment line, no code change.

## Verification

`pnpm lint` in `web/` unchanged; grep shows the comment names the CSS rule.
