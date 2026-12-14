<!--
Title: `<type>(<scope>): MAIR-XXX <ticket name>` (Conventional Commits, it drives the release).
Ask a review from the team (CarolinHugo, LAURETbenjamin, MathTek, Quentintnrl), minus yourself.

Mechanical PR (MAIR-1248): a version bump, a regenerated contract or a lockfile only. It needs no
issue, no Jira ticket and no reviewer, and the "Personal data" section may be removed: the GDPR check
recognizes it from the diff (mairie360/CICD tests/gdpr/pr/mechanical.mjs). Anything else is functional.
A functional ticket is validated once, on all its PRs together (REVUE_DE_CODE.md): list them below.
-->

Closes #<issue> · Jira: https://mairie-360.atlassian.net/browse/MAIR-XXX

Other PRs of the ticket: <!-- e.g. mairie360/Mairie360_API#12, mairie360/Mairie360_BFF#8, or none -->

## What

## Tests

## Personal data
<!--
GDPR (MAIR-295): tick exactly one, the CI checks it (mairie360/CICD gdpr-pr-cicd.yml).
Personal data is anything that identifies or describes an agent: names, e-mail, phone, user ids,
what they did and when, free text they write, IP addresses, devices, sessions, cookies.
"Yes" when the PR adds, renames or drops such a column, returns it in a response, stores, logs,
exports, sends it to a third party, deletes it, or changes who can read it.
-->
- [ ] No: this PR does not add, change, expose, log, send or delete personal data.
- [ ] Yes: it does.
  Inventory: <!-- Database: update gdpr/inventory.yaml in this PR. Other repos: link the Database PR that updates it, or say why it does not change. -->
