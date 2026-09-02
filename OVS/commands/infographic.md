# OpenVisualSpec `/INFOGRAPHIC` Command

**Specification Version:** 0.1.0  
**Status:** Draft

## 1. Identity

- **Canonical name:** `/INFOGRAPHIC`
- **Category:** Visual composition / information-dense visual
- **Primary intent:** Express a request for an information-dense visual with explicit hierarchy, structured grouping, concise labels, and purposeful spatial relationships.
- **Verification status:** `experimental`

## 2. Semantic Definition

`/INFOGRAPHIC` represents a request for an information-dense visual with:

- explicit visual hierarchy;
- structured grouping of related information;
- concise labels;
- purposeful spatial relationships.

The semantic definition is authoritative. The slash syntax is shorthand.

## 3. Visual Intent Contribution

When interpreted into a Visual Intent, `/INFOGRAPHIC` may contribute requirements to relevant intent dimensions, including:

- **Purpose:** communicate or organize information visually;
- **Composition:** explicit hierarchy and structured grouping;
- **Typography:** concise labels where textual labelling is required;
- **Constraints:** preservation of meaningful relationships between information elements.

These are semantic contributions, not model-specific execution instructions.

The command does not establish values for Visual Intent fields that are not defined by its semantic definition.

## 4. Capability Classification

`/INFOGRAPHIC` MUST be classified according to the target context using the capability categories defined by OpenVisualSpec:

- Native Capability
- Prompt Macro
- External Dependency
- Unreliable / Non-deterministic

The command syntax itself does not establish native capability.

## 5. Composition

`/INFOGRAPHIC` MAY be combined with other commands.

Combined commands contribute their respective semantic requirements to the resulting Visual Intent.

If requirements conflict, the conflict MUST NOT be silently discarded or resolved by assuming undocumented precedence.

## 6. Model Independence

The command does not specify:

- a model;
- a provider;
- a prompt template;
- sampler or generation settings;
- seed;
- guidance value;
- provider API parameter;
- execution mechanism.

Model-specific execution belongs to the execution or adapter layer.

## 7. Verification

The command MUST NOT be considered verified solely because it produces a plausible infographic.

Verification SHOULD consider:

- instruction adherence;
- consistency;
- reproducibility;
- known limitations;
- model compatibility;
- evaluation results.

## 8. Provenance

A verified implementation SHOULD record, where available:

- test date;
- target system;
- model/version;
- test methodology;
- evidence location.

## 9. Non-Goals

`/INFOGRAPHIC` does not:

- guarantee an infographic-quality output;
- create a capability unavailable to the target system;
- represent provider-specific syntax;
- bypass model restrictions;
- define a universal prompt;
- guarantee textual accuracy.

## 10. Example

```text
/INFOGRAPHIC
```

with an accompanying visual intent describing the information to communicate.

A combined request may use:

```text
/INFOGRAPHIC
/INSTITUTIONAL
/16X9
/DATAFIRST
```

The meaning of additional commands must be independently defined before their semantics are relied upon.

## 11. Normative Boundary

This command specification defines the semantic meaning of `/INFOGRAPHIC`.

It does not define a machine-readable serialization, validator, scoring threshold, or provider-specific execution contract.
