# OpenVisualSpec Evaluation Test Vector: INFOGRAPHIC-001

**Specification Version:** 0.1.0  
**Status:** Draft

## 1. Test Vector Identity

- **Test Case ID:** `INFOGRAPHIC-001`
- **Command:** `/INFOGRAPHIC`
- **Evaluation Type:** Semantic and structural adherence

## 2. Expected Properties

The evaluator checks the following properties independently:

| ID | Property | Expected |
|---|---|---|
| E01 | Visual hierarchy | Clear hierarchy between primary and secondary information |
| E02 | Structured grouping | Related information is grouped coherently |
| E03 | Concise labels | Principal information uses concise labels |
| E04 | Spatial relationships | Placement communicates meaningful relationships |
| E05 | Metric-label integrity | Each metric remains associated with its intended label |
| E06 | Output orientation | Result is landscape-oriented |

## 3. Result States

Each property SHOULD be recorded as one of:

- `pass`
- `fail`
- `not-evaluated`

No result state is assigned automatically from visual plausibility.

## 4. Evidence Record

For every evaluated property, record:

- property ID;
- observed result;
- evidence or evaluator note.

Example:

```text
E01: pass
Evidence: Primary headline and major metrics are visually dominant.
```

## 5. Failure Recording

A `fail` result SHOULD identify the observed failure.

Example:

```text
E05: fail
Evidence: One metric is visually separated from its corresponding label.
```

## 6. Interpretation

The vector measures adherence to the documented `/INFOGRAPHIC` test properties.

It does not establish:

- universal command capability;
- model superiority;
- provider capability;
- guaranteed future output;
- a universal score.

## 7. Execution Status

This file defines an evaluation vector only.

**NOT EXECUTED — no generated output or execution metadata is supplied here.**
