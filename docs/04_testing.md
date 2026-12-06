# 04 — Testing plan and results

The manual test record currently contains **15 PASS**, **0 FAIL** and **1 NOT RUN**.

## Test coverage
- Language switching: English, Kazakh and Russian (manual PASS records).
- Mongolian: the MN selector and translation dictionary are present in source code, but the live browser interaction and document language attribute still need to be checked (T-16 NOT RUN).
- Navigation and project filtering.
- External GitHub link.
- Responsive layouts at 375px and 768px.
- Portrait image and alternative text.
- Local storage, cookies and network-request privacy checks.
- Keyboard navigation.
- Local asset loading and browser console checks.
- Mobile menu behavior and language persistence.
- HTTPS for external links.

## Results
- **15 PASS**
- **1 NOT RUN**
- **0 FAIL**

The detailed test steps, expected results, actual results and outcomes are recorded in `tests.csv`. The existing PASS results are recorded as student-confirmed manual checks. T-16 is intentionally left NOT RUN because the live page could not be interactively verified during this update.

## Evidence status

The repository's `docs/evidence/` folder currently contains no screenshots. Add genuine screenshots of the completed checks if the assignment requires visual evidence. Do not treat the CSV test record as a substitute for screenshots when screenshots are explicitly required.

## Limitations
The site is a static portfolio and does not include authentication or a contact form.
