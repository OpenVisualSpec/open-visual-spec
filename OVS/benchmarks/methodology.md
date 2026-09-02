# OpenVisualSpec Benchmark Methodology

**Specification Version:** 0.1.0  
**Status:** Draft

## 1. Purpose

This document defines a repeatable structure for evaluating OpenVisualSpec commands and visual-intent executions.

The methodology evaluates observed outcomes under documented conditions. It does not establish universal claims about models, providers, commands, or prompts.

## 2. Benchmark Unit

A benchmark consists of one or more test cases.

Each test case SHOULD identify:

- test case ID;
- input visual intent;
- command set;
- target system;
- model and version, where known;
- execution configuration;
- expected properties;
- observed output;
- evaluation result;
- evaluator;
- failure modes;
- evidence;
- test date.

## 3. Controlled Conditions

Comparisons SHOULD keep relevant conditions consistent, including where applicable:

- input intent;
- command set;
- reference materials;
- output requirements;
- target system;
- model/version;
- execution configuration;
- evaluation procedure.

Any material difference in conditions MUST be documented.

## 4. Evaluation Dimensions

A benchmark MAY evaluate:

- instruction adherence;
- semantic accuracy;
- visual hierarchy;
- layout accuracy;
- text accuracy;
- constraint compliance;
- consistency;
- reproducibility;
- aesthetic quality;
- failure rate.

A benchmark need not use every dimension.

## 5. Evidence

Evidence SHOULD identify the artifacts required to reproduce or inspect the result, such as:

- input specification;
- command set;
- execution record;
- generated output;
- evaluation record;
- relevant configuration;
- test date.

Unsupported observations MUST NOT be presented as measured results.

## 6. Comparison Rules

A comparison MUST state its test conditions.

A result observed for one model, version, date, provider, or execution configuration MUST NOT automatically be generalized to other conditions.

When conditions differ, the comparison MUST identify the difference rather than treating the results as directly equivalent.

## 7. Reproducibility

Where reproducibility is evaluated, the benchmark SHOULD record the conditions necessary to repeat the test.

A reproducibility result applies only to the documented test procedure and conditions.

## 8. Failure Recording

Failures SHOULD be recorded explicitly rather than removed from the dataset.

A failure record SHOULD identify:

- test case;
- expected property;
- observed behaviour;
- failure category;
- relevant conditions;
- evidence.

## 9. Verification Boundary

Benchmark results provide evidence for evaluation and verification.

A successful benchmark result does not by itself establish native model capability or guarantee future behaviour.

Command verification remains distinct from benchmark execution.

## 10. Versioning

Benchmark methodology changes that alter the meaning of recorded results SHOULD be versioned.

Historical results SHOULD retain the methodology version under which they were produced.

## 11. Non-Goals

This methodology does not:

- define a universal model ranking;
- guarantee generated output quality;
- prescribe a specific model or provider;
- define provider-specific execution parameters;
- replace the Visual Intent or Evaluation schemas;
- treat a single successful output as proof of general capability.
