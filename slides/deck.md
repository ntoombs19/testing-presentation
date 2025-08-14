# Discussing Testing Goals and Practices

---

## Current Release Process (Today)

- Automated tests run on each PR to main
- New commits trigger all checks again
- PRs wait for manual QA before merge
- If bugs are found, dev updates the PR with fixes
- New commits are reviewed
- PR is manual tested gain
- If approved and passes testing, PR is merged
- A release branch is created and deployed

---

## Problems with this approach

- Too much time between a PR being created and merged
- Manual QA is often a bottleneck
- Feature dependencies are left sitting unmerged while new work must begin
- Manual testing happens in isolation
- Prone to frequent merge conflicts

Notes:
- PRs are left sitting unmerged for weeks at a time, waiting for manual testing. If QA finds something after the PR hasn't been touched in awhile, the longer it's been since the dev touched it, the harder it'll be for the developer to fix the issue because that context has to be regained.
- New features which depend on features that are sitting waiting to be reviewed/merged, have to merge in that branch to begin to make changes. This can lead to a lot of code conflicts and prevents that PR from being reviewable until the original PR can be merged.
- It tests features in isolation without consideration to how other features could have regressed as a consequence of the changes introduced by that feature.
- It leaves open the potential for another branch to be merged into main that introduces merge conflicts. Mistakes in resolving merge conflicts are a notorious source of bugs as devs often lack clarity around which single version or amalgamation should be ultimately put in main.

---

## Proposed Release Process (Future)

- PRs are merged immediately after approval and passing tests by the reviewer
- Merging places a PR in the merge queue which triggers staging deployment and E2E tests
- A week prior to release, a RC branch is created and deployed to a separate staging environment
- QA performs manual E2E testing on the RC environment
- Any bugs found become tasks; fixes are done from the RC branch
- Upon release, the RC branch is renamed to the release version and merged back to main

Notes:
- If the E2E tests pass, the PR is automatically merged, otherwise it is not merged and the check fails.
- An automation will be put in place to update the click up task to reduce the need for context switching to update task statuses.
---

## What Types of Tests Will Run

- Smoke
- Integration
- Feature
- Unit
- End-to-end (functional)
- Static code analysis

Notes:
Definitions:
- Smoke: Ensure no JavaScript errors or console logs appear on any route returning a view.
- Integration: For apps (e.g., Kiosk 2.0) that depend on Core API structures, confirm endpoint payload/response structures; for Core, also include tests for third-party dependencies.
- Feature: Near real-world scenarios targeting controller endpoints to cover common workflow paths.
- Unit: Target methods not covered by feature tests or those hidden behind logic that makes feature tests infeasible.
- End-to-end: Test core application functionality; aim to eventually replace manual functional testing so a working release can be made from main at any time.
- Static code analysis: TypeScript type checks and Larastan rules for PHP type checking and standards adherence.

---

## What Won’t Be Run (For Now)

- TypeScript (partial)
- Component tests
- Frontend unit tests

Notes:
Our frontend stack is outdated for modern testing: Vue 2, Webpack (not Vite), and significant breaking changes in Vue Test Utils from Vue 2 to Vue 3. While possible to overcome, it would require code that we’d rewrite after upgrading. Instead, we’ll refactor new Vue 3 components to improve TypeScript usage and add Vite unit tests and vue-test-utils component tests.

---

## How Will We Get There? - Phase 1

- Enforce ≥75% PHP coverage on new/changed lines
- Expand tests to include DB-interacting tests
- Write plain-English scenarios for E2E
- New deploy workflow: staging auto-deploy + E2E

Notes:
Details:
- Add a GitHub Actions job requiring 75% coverage for lines added in a PR. Tweak or allow exceptions as we learn.
- Update existing test workflow to include tests interfacing with the database.
- Create plain English test scenarios for automated E2E tests.
- Set up a new deployment process: a GitHub workflow triggers automatic deployments to staging; then E2E tests run.

---

## How Will We Get There? - Phase 2

- Add automated smoke tests
- Create Testing & Refactoring backlog tasks

Notes:
- Smoke tests could be done in phase 1 if there aren't too many errors to fix
- This will take the place of needing to refactor code in the context of a regular task.

---

## Questions?

Notes:
This slide deck abstracts details into notes to keep slides concise for presentation; refer to notes during delivery.