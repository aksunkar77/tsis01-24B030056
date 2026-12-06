# AI Exchange 03 — Multilingual Implementation

- id: 3
- date: 2026-12-06
- tool: ChatGPT
- model: GPT-6
- stage: implementation

## Prompt summary
Planning a maintainable way to implement four languages using vanilla JavaScript.

## Representative prompt
Suggest a maintainable way to implement four languages in a static website using vanilla JavaScript. The page has navigation labels, headings, paragraphs, project details and buttons. The selected language should update the visible interface and the HTML document language. Explain a practical translation data structure and the main checks needed to avoid mixed-language content.

## Representative AI response
Keep translations in one structured JavaScript object, with one dictionary per language. Give corresponding interface elements stable keys, such as `nav.home`, `hero.intro`, `section.education` and `button.readMore`. The page can use `data-i18n` attributes or a small rendering function to update text from the selected dictionary.

When the visitor selects a language:
- Confirm that the requested dictionary exists.
- Update all elements that have translation keys.
- Set `document.documentElement.lang` to the correct language code.
- Update the active state of the language control.
- Preserve a clear fallback if a translation key is missing.

Do not translate only the navigation while leaving the page body in the previous language. Test every language on more than the first screen, including section headings, project details and buttons.

## Student review and decision
Used the four-language approach and checked the document language values in the browser. The supplied screenshots show the language selector and translated home-page content for kk, ru, en and mn.

## Result in the project
Translation structure and browser checks for document language.

## Evidence
- `src/app.js`
- `src/index.html`
- Language screenshots, if included in `docs/evidence/`