# 05 — AI Review

## Purpose

AI tools were used to support the development and review of my personal portfolio website. I evaluated the suggestions before using them and decided whether each one was suitable for the project.

The following table records the main suggestions considered and the decisions made during development.

## AI Suggestion Review

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
|---|---|---|---|---|
| R-01 | Use a clear semantic page structure with separate sections. | Accepted | This makes the website easier to understand, maintain, and navigate. | `src/index.html` |
| R-02 | Keep translation text organized together for all supported languages. | Accepted | Centralized translation content makes it easier to update and compare language versions. | `src/app.js` |
| R-03 | Use responsive project cards and a mobile navigation menu. | Accepted | These elements improve content presentation and usability on smaller screens. | `src/styles.css`, `src/index.html` |
| R-04 | Describe every project as individual work. | Corrected | Not every project was completed individually. Some were coursework or team projects, so descriptions needed to represent my actual contribution accurately. | `src/index.html`, project descriptions |
| R-05 | Add a visitor message form to the Contact section. | Rejected | Contact links were sufficient for this portfolio. A form would introduce additional input handling and data privacy considerations. | `src/index.html`, Contact section |
| R-06 | Mark all planned checks as passed in the testing documentation. | Rejected | A test should only be marked as passed after it has actually been performed and verified. | `docs/04_testing.md`, `docs/tests.csv` |

## Student Evaluation

I did not accept every AI suggestion automatically. I considered whether each recommendation matched the project requirements and the actual implementation.

Some suggestions were useful because they improved the website structure, translation organization, and responsive layout. Other suggestions needed changes because they did not accurately represent the project or introduced unnecessary functionality.

For example, project descriptions were adjusted to distinguish individual work from coursework and team projects. I also decided not to add a visitor message form because the existing contact information was sufficient.

I rejected the suggestion to mark all planned tests as passed because testing results must reflect checks that were actually completed.

## Conclusion

AI was useful as a supporting tool for planning, implementation, and review. However, the final decisions were made by me after considering the project's scope, actual functionality, and available evidence.