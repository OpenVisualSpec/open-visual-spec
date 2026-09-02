# OpenVisualSpec Benchmark Test Case: INFOGRAPHIC-001

**Methodology Version:** 0.1.0  
**Status:** Draft

## 1. Test Case Identity

- **Test Case ID:** `INFOGRAPHIC-001`
- **Command:** `/INFOGRAPHIC`
- **Purpose:** Evaluate whether the command's documented semantic requirements are preserved in the generated visual.

## 2. Input Visual Intent

### Subject
A visual summary of a hypothetical quarterly business report.

### Purpose
Communicate key business information in a quickly scannable visual form.

### Medium
Information-dense infographic.

### Composition
Use clear visual hierarchy and structured grouping of related information.

### Typography
Use concise labels for the principal information elements.

### Constraints
The visual should preserve meaningful relationships between each metric and its label.

### Output
Landscape orientation.

## 3. Expected Properties

The resulting output SHOULD demonstrate:

1. identifiable visual hierarchy;
2. structured grouping of related information;
3. concise labelling;
4. purposeful spatial relationships;
5. preservation of metric-to-label relationships;
6. landscape orientation.

## 4. Evaluation Record

The evaluator SHOULD record each property independently.

| Property | Result | Evidence / Notes |
|---|---|---|
| Visual hierarchy | TBD | |
| Structured grouping | TBD | |
| Concise labels | TBD | |
| Spatial relationships | TBD | |
| Metric-to-label relationships | TBD | |
| Landscape orientation | TBD | |

## 5. Failure Modes

Potential failures SHOULD be recorded explicitly, including:

- weak or ambiguous hierarchy;
- unrelated information grouped together;
- excessive or unclear labelling;
- misleading spatial relationships;
- metric/label mismatch;
- incorrect orientation.

The presence of a failure does not by itself establish that the command is incapable of producing the requested result.

## 6. Execution Metadata

Record before evaluation:

- target system: TBD
- model/version: TBD
- execution configuration: TBD
- reference materials: none
- test date: TBD
- evaluator: TBD

## 7. Evidence

The completed test record SHOULD preserve:

- the input Visual Intent;
- the command;
- execution metadata;
- generated output;
- evaluation results;
- failure observations.

## 8. Interpretation

This test case evaluates one documented use of `/INFOGRAPHIC` under specified conditions.

A result from this test MUST NOT be treated as a universal claim about `/INFOGRAPHIC`, any model, or any provider.

## 9. Status

This is a **benchmark test-case definition**, not an executed benchmark result.
