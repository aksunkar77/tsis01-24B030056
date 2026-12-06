# AI Exchange 05 — Manual Testing and Evidence

- id: 5
- date: 2026-12-06
- tool: ChatGPT
- model: GPT-6
- stage: testing

## Prompt summary
Preparing a practical manual test plan for a multilingual portfolio website and recording test results honestly.

## Representative prompt
Prepare a practical manual test plan for a static multilingual portfolio website. Include language switching, navigation, mobile menu, responsive sections, project details, contact links, browser console and the deployed URL. Each test should have a clear action and expected result. Distinguish between checks that have evidence and checks that still need to be performed.

## Representative AI response
Use a test register with an ID, feature, steps, expected result, actual result, status and evidence filename. Test the website in small groups:

- **Language:** Select each language and confirm both visible text and the HTML `lang` value.
- **Navigation:** Activate each section link and confirm the correct section is reached.
- **Mobile menu:** Open and close the menu, then follow a section link.
- **Content:** Inspect Education, Skills, Projects, Interests, Future Plans and Contact.
- **Project details:** Open a project card and close its detail view.
- **Browser:** Check the console for errors during normal interaction.
- **Deployment:** Open the public HTTPS URL and confirm that the latest site loads.

Mark a test PASS only when the expected result was observed. If no separate evidence exists, leave it NOT RUN rather than inferring success from a related screenshot. A manual test record is not the same as an automated test suite or a complete accessibility audit.

## Student review and decision
Used browser screenshots and observed actions to record the checks. Checks without separate evidence, including refresh, second-browser compatibility and a full keyboard-only review, were left as NOT RUN rather than marked successful.

## Result in the project
Test cases, evidence filenames and honest PASS/NOT RUN status.

## Evidence
- `docs/04_testing.md`
- `docs/tests.csv`
- Browser screenshots, if included in `docs/evidence/`