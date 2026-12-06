# Project guide

## Scope
A static, single-page student portfolio for Serekbol Aksunkar. Required sections: intro, education, subjects, activities, projects, plans, contact and privacy.

## Commands
No build tooling is required. Open `src/index.html` directly or run VS Code Live Server with `src/` as the served directory.

## Conventions
- Keep text UTF-8.
- Use semantic HTML and preserve all `data-section`, `data-testid` and `data-i18n` markers.
- Add translations for all new visible text in `src/app.js`.
- Keep images in `src/assets/` and provide descriptive alt text.
- Keep all external links HTTPS and use `rel="noopener noreferrer"` with `target="_blank"`.
- Avoid adding tracking, authentication or collection of personal information.

## Acceptance criteria
- Required language buttons `lang-kk`, `lang-ru`, `lang-en` work and update `<html lang>`.
- Sections include all eight required `data-section` markers.
- Mobile layout has no horizontal overflow at 375px.
- Project filters, mobile navigation and language persistence work.
- No broken asset paths or insecure external URLs.
