# 01 — Requirements Baseline

## Project overview
A responsive, single-page personal portfolio that introduces Serekbol Aksunkar, presents education, skills and selected project work, and provides links to public professional resources.

## Target audience
- Course instructors and classmates reviewing the portfolio.
- Recruiters or academic contacts interested in the student's background and work.
- General visitors who want to explore the student's skills and projects.

## User goals
- Understand the student's education and Information Systems focus.
- Review technical skills, language proficiency and selected projects.
- Navigate the portfolio comfortably on desktop and mobile.
- Read the content in a preferred supported language.
- Open the student's public GitHub profile and supplied project repositories.

## Scope
The portfolio includes:
- Introductory profile and education information.
- Skills and language proficiency.
- Project cards with category filtering.
- Interests and future plans.
- Contact/public profile links.
- English, Kazakh and Russian, with Mongolian as an additional language option.
- Responsive navigation and layout.

## Out of scope
- User accounts, authentication or a database.
- A backend or server-side content management system.
- A contact form that collects or stores visitor data.
- Analytics, tracking cookies or user-generated content.
- Private contact information or unpublished project materials.

## Constraints and assumptions
- The project is a static front-end website.
- Content and project descriptions must be based on information supplied by the student.
- Only public GitHub links intended for sharing are included.
- The portfolio should work at common desktop, tablet and mobile viewport sizes.
- Translation wording may require review by fluent speakers.

## Risks and mitigations
- **Incorrect project details:** describe coursework and team projects accurately and avoid claiming work that was not completed individually.
- **Translation errors:** review language versions before submission.
- **Broken assets or links:** use valid relative paths and check all public links.
- **Responsive layout issues:** test at narrow and wide viewport widths.
- **Privacy exposure:** do not publish private contact details or collect visitor data.

## Agile backlog and iterations

### Iteration 1 — Core portfolio
- Build semantic page structure and main navigation.
- Add profile introduction and education section.
- Add skills and language information.
- Implement language selection.
- Implement responsive layout and basic accessibility.

### Iteration 2 — Projects and final quality
- Add project cards and category filters.
- Add interests, future plans and public profile links.
- Review translations and alternative text.
- Check mobile layout, navigation, asset paths and external links.
- Perform final functional and accessibility checks.

## Definition of success
- All listed functional and non-functional requirements are addressed.
- The eight user stories have testable Given/When/Then acceptance criteria.
- Visitors can navigate the portfolio and use its language selector and project filters.
- The layout works at desktop, tablet and 375px mobile width without horizontal scrolling.
- Public links and local assets work, and no sensitive visitor data is collected.

## Detailed requirements
See [requirements.csv](requirements.csv) for functional requirements, non-functional requirements, user stories, acceptance criteria, priorities and iteration assignments.
