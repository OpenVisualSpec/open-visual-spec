# OpenVisualSpec Command Schema

**Specification Version:** 0.1.0  
**Status:** Draft

## 1. Purpose

A Visual Command is a human-readable shorthand for expressing one
primary visual intent within OpenVisualSpec.

A Visual Command is not an official command, API parameter, or
privileged capability of any AI provider unless independently
documented as such.

## 2. Command Identity

Each command MUST define:

- canonical name
- category
- semantic definition
- primary intent
- specification version
- verification status

Example:

`/INFOGRAPHIC`

## 3. Semantic Meaning

The semantic definition is authoritative.

The slash syntax is shorthand only.

Example:

`/INFOGRAPHIC`

represents a request for an information-dense visual with explicit
hierarchy, structured grouping, concise labels, and purposeful
spatial relationships.

## 4. Capability Classification

Each command MUST distinguish between:

### Native Capability

The underlying visual operation is supported by the target system.

### Prompt Macro

The `/COMMAND` is user-defined semantic shorthand interpreted through
natural-language instructions.

### External Dependency

An external tool is required when the requested outcome depends on
functionality outside the target generation system.

### Unreliable / Non-deterministic

The term describes a subjective, ambiguous, or non-deterministic
outcome and should not be treated as a precise technical specification.

## 5. Command Composition

Commands MAY be combined.

Example:

```text
/INFOGRAPHIC
/INSTITUTIONAL
/16X9
/DATAFIRST
```


## 6. Required Separation



OpenVisualSpec MUST keep the following concepts distinct:

- Command
- Visual Intent
- Prompt
- Context
- Constraint
- Output Contract
- Model
- Model Version
- Adapter
- Output
- Evaluation Result

## 7. Verification

A command MUST NOT be classified as verified solely because it
produces a plausible output.

Verification SHOULD consider:

- instruction adherence
- consistency
- reproducibility
- known limitations
- model compatibility
- evaluation results

## 8. Provenance

A verified command SHOULD identify:

- test date
- target system
- model/version where known
- test methodology
- evidence location

## 9. Versioning

The specification follows:

`MAJOR.MINOR.PATCH`

Changes that alter the meaning or required structure SHOULD increment
the appropriate version number.

## 10. Non-Goals

OpenVisualSpec does not:

- bypass model restrictions;
- guarantee a particular output;
- claim vendor endorsement;
- represent unofficial syntax as official;
- imply that a prompt unlocks hidden model capabilities.

## 11. Core Principle

**Syntax describes intent; syntax does not create capability.**