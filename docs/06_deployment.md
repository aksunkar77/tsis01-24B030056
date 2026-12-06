# 06 — Deployment and Launch Evidence

## Hosting Information

| Item | Value |
|---|---|
| Website | https://aksunkar77.github.io/tsis01-24B030056/ |
| Repository | https://github.com/aksunkar77/tsis01-24B030056 |
| Hosting platform | GitHub Pages |
| Deployment method | GitHub Actions |
| Release tag | v1.0 (earlier project snapshot) |
| Latest checked workflow | Run 40 (6 December 2026) |
| Latest checked workflow status | Successful — commit `934969da295e29c9bdb1c504002f1c24f3e7ea2e` |

## Deployment Process

The portfolio is published using GitHub Pages. The source code is stored in the public GitHub repository, and the deployment workflow publishes the website files from the `src/` directory.

The process used was:

1. Push the website source files to the GitHub repository.
2. Configure GitHub Pages to use the repository's Actions workflow.
3. Run the GitHub Actions deployment workflow.
4. Check the workflow result in the Actions tab.
5. Open the public HTTPS website to verify that it loads.

## Launch Verification

The latest GitHub Actions deployment run checked was **run 40**, triggered by the T1 requirements update on 6 December 2026. It completed with a **successful** conclusion for commit `934969da295e29c9bdb1c504002f1c24f3e7ea2e`.

[View successful deployment run](https://github.com/aksunkar77/tsis01-24B030056/actions/runs/47656256680).

Website URL:

https://aksunkar77.github.io/tsis01-24B030056/

A successful workflow run confirms that GitHub Pages deployment completed. It does not independently confirm that every page interaction works in a browser. The live URL should still be opened manually after the final source or deployment changes.

## Hosting Limitations

The course lesson describes deployment using InfinityFree. This project uses GitHub Pages instead. The website is publicly hosted through HTTPS, but the hosting provider and deployment process differ from the lesson. Confirm with the instructor that GitHub Pages is accepted for this assignment.

The website is static and does not include authentication, a database or a working contact form.

## Release Tag

The repository has a `v1.0` tag, but it points to an earlier project snapshot and does not include the latest documentation updates. Do not treat it as the final state of the current `main` branch. Create or update the final release tag only after all required changes and evidence have been completed and verified.
