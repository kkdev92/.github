<!--
Use this template to request a review of this change for inclusion in the project.
First read the relevant sections of PROJECT_GUIDE.md in the base repository, then read the contribution guidelines and review the entire diff before submitting,
including any AI-assisted code, tests, and descriptions. Give reviewers enough evidence
to check your reasoning and reproduce your results. If essential information is missing,
the maintainer may ask for details or close the PR. Required checks must pass before merge.
-->

## Merge candidate

Start with the [guide for the affected project](https://github.com/kkdev92/.github/blob/main/README.md#project-guides) before completing this template.

## 1. Purpose and acceptance criteria

- Related issue (if any):
- Who encounters the problem, and what happens today?
- What should happen after this change?
- What observable result would show that the change meets its goal?

<!-- For a bug, include the affected version and the smallest steps that reproduce it.
For a feature, give a concrete usage example. For a documentation change, identify the
passage and the task a reader should be able to complete after the edit. -->

## 2. Implementation and rationale

| Acceptance criterion | Relevant file and function or section | Test or manual steps | Observed result or CI job |
| --- | --- | --- | --- |
| | | | |

- Why did you choose this approach?
- Which existing code or APIs did you reuse? Explain why any new dependency or abstraction is needed.
- If you considered another approach or deliberately left related work out, explain why.

<!-- Keep unrelated formatting, dependency updates, and cleanup in separate changes. -->

## 3. Impact and compatibility

- Which users, callers, interfaces, or existing data does the change affect?
- What steps, if any, will users need to take when upgrading?
- Which existing behaviors must still work, and how did you check them?

<!-- Address the items relevant to your diff. For example:
- Public APIs, CLI options, configuration, stored data, or wire formats: show a before-and-after example.
- Generated code or snapshots: identify the source of truth and give the regeneration command.
- UI or localization: include before-and-after screenshots or output and the conditions you checked.
- Dependencies or packaging: explain what changed and how you checked the built artifact and license notices.
- Logs or diagnostics: explain how you checked that sensitive inputs stay out of the output.
- Performance claims: give before-and-after measurements using the same machine, input, and method.
- Hardware or external services: distinguish checks on real systems from checks with simulators or mocks.
-->

## 4. Verification and results

- Commit tested:
- Relevant environment and versions:

<!-- Use the affected repository's PROJECT_GUIDE.md to select checks.
For the repository-wide checks below, give the actual command and result or link to the CI job
for the commit above. The table in section 2 covers checks specific to each acceptance criterion. -->

- Build, static analysis, tests, and any required package or platform checks:

- For a bug fix, what happened when you ran the same test or steps before and after the fix?
- For a behavior change, which test would catch a regression? If automation is impractical, explain why and give the manual steps and observed result.
- If you changed or removed an assertion, expected value, or snapshot, why was the old expectation no longer correct?
- List failed or skipped checks, the reason for each, and what remains uncertain. If a check is inapplicable, briefly explain why.

## 5. Author checklist

- [ ] I read the affected project’s PROJECT_GUIDE.md and followed its instructions for this change.
- [ ] I reviewed the full diff, including new files, generated artifacts, and dependency changes. I can explain how each change contributes to the stated goal.
- [ ] I can explain the implementation choices and what the tests actually verify, including any AI-assisted work.
- [ ] I checked the results reported above against my own runs or the linked CI jobs and disclosed failed or skipped checks.
- [ ] I updated the affected documentation and examples where needed.
- [ ] I checked the diff and attachments for credentials and private data, and identified the sources and licenses of any third-party code or assets I included.
