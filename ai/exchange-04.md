# AI Exchange 04 — Mobile Layout Debugging

- id: 4
- date: 2026-12-06
- tool: ChatGPT
- model: GPT-6
- stage: debugging

## Prompt summary
Diagnosing and fixing a responsive layout problem affecting the Education cards on mobile screens.

## Representative prompt
Help diagnose a responsive CSS issue in a portfolio website. On a narrow screen, the Education cards do not use the available width and the layout looks uneven. The desktop layout should remain unchanged. Explain a focused way to inspect the mobile breakpoint and adjust the card layout without rewriting the whole stylesheet.

## Representative AI response
Start by checking the Education section's parent container and the card rules inside the active mobile media query. Look for desktop grid columns, fixed widths, minimum widths, flex-basis values or margins that remain active at the narrow breakpoint.

A focused mobile rule can change the Education list to a single-column layout and make each card use the full available width. Keep the change scoped to the Education section so unrelated sections are not affected. Then inspect the result at the target mobile width and at a wider desktop width.

After changing the stylesheet, make sure the browser is loading the latest file. If the page is deployed with cached assets, update the stylesheet reference or use the project's normal cache-busting approach. Do not assume the fix worked until the page has been reloaded and checked.

## Student review and decision
The Education cards needed more than one adjustment before the mobile layout looked correct. The final CSS change stacked the cards and used the available width. I checked the updated mobile page and confirmed that the layout was finally acceptable.

## Result in the project
Mobile Education card layout and stylesheet refresh.

## Evidence
- `src/styles.css`
- Mobile browser screenshot, if included in `docs/evidence/`