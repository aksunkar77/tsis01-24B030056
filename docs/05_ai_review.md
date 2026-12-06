# 05 — AI-assisted review

This project used ChatGPT as a drafting and explanation assistant. The student remains responsible for verifying the code, content and submission. The table below records review decisions for suggestions that were considered during this build; replace or supplement with the exact suggestions and evidence from the actual exchange records before submission.

| ID | Suggestion | Decision | Reason | Evidence |
|---|---|---|---|---|
| R-01 | Use semantic HTML sections and landmarks | Accepted | Improves structure and navigation | `src/index.html` |
| R-02 | Centralize language strings in one translation object | Accepted | Reduces duplicated language-switch logic | `src/app.js` |
| R-03 | Use a responsive CSS grid with a mobile breakpoint | Accepted | Supports desktop and mobile layouts | `src/styles.css` |
| R-04 | Add persistent storage for every form field | Rejected | No form or user data is needed; storing more data conflicts with data minimization | `src/app.js`, `docs/02_content_privacy.md` |
| R-05 | Claim all projects are independently authored and link every card to one repo | Corrected | Some work is team/coursework and only two relevant repository URLs were supplied | Project cards in `src/index.html` |
