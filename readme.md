# OrangeHRM Manual QA Test Suite

## Project overview

This repository contains the manual test scenarios and execution records for
testing the OrangeHRM web application. Testing is manual-first: establish and
review the test cases, execute them against the agreed test environment, and
record evidence and defects before selecting and building an automation suite.

The test inventory and working execution sheet are maintained in
[OrangeHRMTestScenarios.xlsx](./OrangeHRMTestScenarios.xlsx).

## System under test

| Item | Details |
|---|---|
| Application | OrangeHRM |
| Current test environment | [OrangeHRM public demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login) |
| Test approach | Manual functional testing |
| Test data | Use accounts and data approved for the environment; do not use real personal or confidential data |

The public demo is shared and may change, be reset, or be unavailable. Record the
environment and execution date with each test run. Do not treat this demo as a
production environment or assume its data will persist.

## Repository contents

| Artifact | Purpose |
|---|---|
| [OrangeHRMTestScenarios.xlsx](./OrangeHRMTestScenarios.xlsx) | Scenario inventory, test-case steps and results, a login decision table, and a bug-report sheet |

## Test scope and current baseline

The workbook currently names **Login Page** and **Register Page** scenarios. Its
scenario summary lists 9 login cases and 17 registration cases, while the
detailed test-case sheet currently contains only 2 login cases. Treat the
scenario totals as planning targets, not as evidence that those cases have
been written or executed.

Before expanding the inventory:

- Confirm which OrangeHRM deployment and version are in scope.
- Verify whether user self-registration is available in that environment. Keep
  the Register Page scenario out of execution if the feature is not available
  or is not in scope.
- Complete and review the test cases for each approved scenario.
- Check that each case has a unique ID, clear preconditions, reproducible steps,
  suitable test data, and an observable expected result.

### Initial functional focus

- Login with valid credentials.
- Reject invalid credentials and display the expected feedback.
- Validate required-field behavior and relevant boundary or input cases.
- Verify navigation and access after login where those behaviors are in scope.
- Cover registration only after confirming that the feature is available.

This list is a starting point for test design, not a claim that all cases have
already been documented.

## Manual test execution setup

### Prerequisites

- A supported desktop browser and a reliable network connection.
- The approved OrangeHRM test URL and authorized test account(s).
- The current version of the test-case workbook.
- A place to capture screenshots or other evidence, following the team's data
  handling rules.

No local application installation or test runner is required for the current
manual test process.

### Before a test run

1. Confirm the application URL, environment, and availability.
2. Record the run date, tester, browser and version, and any relevant
   environment or build information.
3. Confirm that the account and test data are approved and available.
4. Review the case steps and expected results; note any blocked or ambiguous
   cases before execution.
5. Start from the stated preconditions. Reset the browser or test data when a
   case requires a clean state.

### Execute and record

For each test case:

1. Follow the steps in order using only the stated test data.
2. Compare the observed behavior with the expected result.
3. Record the actual result and set the status to **Pass**, **Fail**, or
   **Blocked**. Leave unexecuted cases as **Not Run**.
4. For a failure, capture concise reproduction steps and relevant evidence,
   then create or update a defect report.
5. Keep the case result and linked defect ID together in the workbook.

Use **Blocked** only when execution cannot proceed because of an environment,
access, data, or dependency issue. Record the reason; do not mark a blocked case
as passed.

## Test case standard

Use one row per independently verifiable test. Each case should include:

| Field | Guidance |
|---|---|
| Test case ID | Unique and stable, for example `TC-LOGIN-001` |
| Scenario ID | Links the case to a scenario, for example `TS-LOGIN` |
| Title | Describes the behavior being verified |
| Priority | Risk-based priority, such as P0 (critical), P1 (high), P2 (medium), or P3 (low) |
| Preconditions | Required account, application state, permissions, and setup |
| Test data | Specific, safe data required to execute the case |
| Steps | Numbered, actionable steps with one clear action per step |
| Expected result | Observable outcome for the relevant step or final state |
| Actual result | What happened during this execution |
| Status | Not Run, Pass, Fail, or Blocked |
| Evidence / defect | Evidence reference and defect ID when applicable |

Keep test data separate from credentials and secrets. Never commit private
credentials, access tokens, or real personal data to this repository.

## Defect reporting

Log each reproducible failure with:

- A concise title describing the observed issue.
- Environment, browser/version, date, and test account role (not its password).
- Preconditions and numbered reproduction steps.
- Expected result and actual result.
- Severity/priority using the team's agreed definitions.
- Relevant screenshot or evidence reference, with sensitive data removed.
- Linked test-case ID and any related defect.

Re-test a defect after a fix is available. Record the re-test result and retain
the original failure history rather than silently replacing it.

## Completion criteria for a manual cycle

A manual cycle is ready to close when:

- The in-scope scenarios and test cases have been reviewed.
- Every in-scope case has an execution status, including a reason for each
  blocked or not-run case.
- Failures have corresponding defect records and evidence where appropriate.
- High-priority defects and residual risks have been reviewed with the
  responsible stakeholders.
- The summary records the environment, execution dates, coverage, and outcome.

## Future automation

Automation is a follow-up phase, not part of the current repository baseline.
Once the manual cases are stable:

1. Prioritize repeatable, high-value regression cases and agree on the
   automation tool and supported browsers.
2. Keep test IDs and expected behavior traceable from the manual inventory to
   automated tests.
3. Use controlled test data and environment configuration; keep secrets in the
   approved secret store rather than in source control.
4. Run automated checks in a separate, clearly reported pipeline and retain
   failure evidence.
5. Continue manual exploratory testing for new, changing, or experience-focused
   behavior.

## Contribution and maintenance

Update the workbook when scenarios, steps, expected results, or execution
outcomes change. Keep this README aligned with the actual test environment and
process. Review scenario totals against the detailed case inventory so planned
coverage is not mistaken for completed test design.