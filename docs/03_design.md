# 03 — Design and architecture

## Architecture
Static single-page site: `index.html` provides semantic sections; `styles.css` contains design tokens, layout and responsive breakpoints; `app.js` provides translation dictionaries, language persistence, mobile navigation and project filtering. No framework or server-side component is required.

## Visual direction
A calm, editorial student-portfolio style inspired by the supplied reference: pale blue backgrounds, navy typography, rounded white cards, soft borders, blue accents and a portrait-led hero. Manrope is used for display headings and DM Sans for body text.

## Navigation and information architecture
Intro → About → Education → Subjects/Skills → Projects → Activities → Future Plans → Contact → Privacy. Sitemap source: `diagrams/sitemap.mmd`. Use-case and component diagrams are editable Mermaid sources in the same folder. Desktop/mobile wireframes are described in `diagrams/`.

## Design decisions and trade-offs
1. **Static HTML/CSS/JS instead of a framework.** This reduces setup and hosting complexity and is suitable for a small portfolio. Trade-off: content and translation updates are manual rather than component-driven.
2. **Single-page navigation.** Visitors can scan the whole profile quickly and automated section markers remain easy to verify. Trade-off: the page is longer; clear section headings and sticky navigation mitigate this.
3. **Four language options, three required by the assignment.** Mongolian is included as an additional language. Trade-off: translation maintenance is larger; all strings are centralized in one dictionary.
4. **Project summaries with conservative links.** Only supplied public repositories are linked; other coursework entries are labeled as coursework. Trade-off: not every project has a direct repository link.
