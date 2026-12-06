# AI Exchange 02 — Visual Design and Content Structure

- id: 2
- date: 2026-12-06
- tool: ChatGPT
- model: GPT-6
- stage: design

## Prompt summary
Planning a consistent visual design and responsive layout for a student portfolio website.

## Representative prompt
Review the intended direction for a student portfolio and propose a consistent interface. The design should feel clean and academic without looking like a generic business landing page. Use a light background, navy text, restrained blue accents, rounded content cards and a portrait-led introduction. Explain how the layout should change between desktop and mobile. Avoid decorative elements that make the content harder to read.

## Representative AI response
Use a small design system rather than styling each section independently. Set a consistent content width, spacing scale, heading hierarchy, border radius and button treatment. A pale blue background with navy typography gives the site a calm academic character; brighter blue can be reserved for active navigation and primary actions.

On desktop, use a horizontal navigation bar and multi-column cards where there is enough room. On mobile, reduce the header to the logo, language selector and menu control. Stack content cards vertically and keep text at a readable width. The portrait should support the introduction rather than compete with the heading.

For content, use short paragraphs, descriptive section titles and project summaries that explain what each project does. Avoid unsupported claims about experience or ownership.

## Student review and decision
Used the light-blue and navy palette, rounded cards and portrait-led introduction. I checked the visual result in the browser and requested adjustments where the layout or content did not match the intended portfolio.

## Result in the project
Visual style, section hierarchy and responsive layout direction.

## Evidence
- `src/index.html`
- `src/styles.css`