# AI Exchange 01 — Project Planning and Requirement Breakdown

- id: 1
- date: 2026-12-06
- tool: ChatGPT
- model: GPT-6
- stage: planning

## Prompt summary
Planning the scope, main sections, and implementation order for a multilingual personal portfolio website.

## Representative prompt
Act as a software project mentor. I am building a personal portfolio website for a university assignment. Help me turn the assignment brief into a practical scope and implementation plan. The site should introduce the student, show education, skills, projects, interests, future plans and contact information. It should support English, Kazakh, Russian and Mongolian. Keep the solution suitable for a student project using HTML, CSS and vanilla JavaScript. Separate essential requirements from optional improvements.

## Representative AI response
A suitable scope is a single-page, responsive portfolio with clearly identified sections and a small number of interactive features. I would organise the work in this order:

1. Confirm the required content and collect accurate student information.
2. Create the semantic page structure and section navigation.
3. Add the visual system: typography, spacing, colour palette and reusable cards.
4. Add the four language versions and connect them to a language selector.
5. Implement mobile navigation and project-detail interactions.
6. Test the page at desktop and mobile widths, then publish it.

Keep the first release focused. A login system, database or visitor-message backend is not necessary unless the assignment explicitly asks for one. Use a requirements checklist so each required section can be checked before submission.

## Student review and decision
Kept the single-page static-site approach and organised the portfolio around the required sections. The project remained within HTML, CSS and vanilla JavaScript instead of adding an unnecessary backend.

## Result in the project
Scope definition, page sections and task order.

## Evidence
- `src/index.html`
- `src/styles.css`
- `src/app.js`