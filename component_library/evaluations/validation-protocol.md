# Validation Protocol

Commercial product validation should measure pipeline-level performance and fail-closed behavior.

## Core metrics

- Absolute area error in ft²
- Percent area error
- Confidence interval coverage
- Confidence calibration
- Cannot-estimate rate
- False confident failure rate
- Source availability rate
- Time/cost per estimate

## Suggested ground truth

- Internally measured roof reports
- Licensed commercial roof reports
- Manual annotations created during development only
- Synthetic/simple geometry tests
- Known public benchmark datasets where license permits commercial evaluation

## Component-level tests

Every component should have:

- fixture inputs
- expected output type
- failure-mode tests
- provenance assertions
- commercial/production policy assertions
