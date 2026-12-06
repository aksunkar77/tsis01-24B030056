# 04 — Testing plan and results

The detailed test cases are in `tests.csv`. All tests are currently marked **NOT RUN** because browser execution and deployment checks must be performed by the student on their own machine and hosted URL. Do not change a result to PASS without performing the steps and recording evidence.

## Automated/static checks
- Verify each required `data-testid` language button exists.
- Verify all eight required `data-section` markers exist.
- Verify image alt text, viewport and UTF-8 metadata.
- Search external links for HTTPS and `noopener noreferrer`.

## Manual checks
Run the language, navigation, filtering, keyboard, 375px mobile and desktop checks in `tests.csv`. Ask at least one other person to review the site and record their feedback in `docs/evidence/` after the review actually occurs.

## Security and privacy checks
Confirm there is no authentication, form submission, analytics, tracking cookie, secret, API key or private contact information. Confirm only language preference is stored locally.

## Limitations
A successful local preview does not prove hosted HTTPS, DNS, or hosting-path correctness. Re-test the deployed website after upload.
