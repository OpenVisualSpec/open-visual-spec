# OpenVisualSpec Command → Visual Intent Mapping

**Specification Version:** 0.1.0  
**Status:** Proposed

## 1. Purpose

This document defines a proposed semantic mapping boundary between a Visual Command and a Visual Intent.

It does not change the meaning of either concept defined by the OpenVisualSpec foundational schemas.

A Visual Command is human-readable shorthand for expressing a primary visual intent. A Visual Intent describes the desired visual outcome independently of model, provider, prompt syntax, or execution method.

## 2. Mapping Principle

A command contributes semantic intent to a Visual Intent. It does not directly specify model execution instructions.

```text
Visual Command
      ↓
semantic interpretation
      ↓
Visual Intent
      ↓
execution / adapter layer
```

The mapping MUST preserve model independence.

## 3. Command Contribution

A command MAY contribute information to one or more Visual Intent fields when its semantic definition provides that information.

A command MUST NOT be interpreted as supplying information that is absent from its semantic definition.

A command does not automatically populate every Visual Intent field.

For example, `/INFOGRAPHIC` may contribute semantic requirements concerning information density, hierarchy, structured grouping, concise labels, and spatial relationships. It does not, by itself, establish a model, provider, sampler, guidance value, seed, or other execution parameter.

## 4. Existing Intent

When a command is applied to an existing Visual Intent, the command contributes additional semantic requirements rather than replacing unrelated intent.

Unrelated Visual Intent fields remain unchanged.

If the command and existing intent express incompatible requirements, the conflict MUST remain explicit until a defined conflict-resolution rule exists. Implementations MUST NOT silently discard either requirement.

## 5. Command Composition

When multiple commands are combined, their semantic contributions form a combined intent.

Conceptually:

```text
Command A + Command B
          ↓
combined semantic contributions
          ↓
Visual Intent
```

Composition does not imply that every combination is satisfiable by a target system. Capability and execution constraints remain downstream concerns.

## 6. Capability Boundary

Command semantics MUST NOT be treated as evidence that the target system possesses the requested capability.

Capability classification remains distinct from Visual Intent.

A Prompt Macro can therefore contribute semantic intent without creating a native model capability.

## 7. Verification Boundary

Successful generation output does not by itself validate the mapping.

Mapping verification SHOULD consider whether the resulting execution preserves the command's documented semantic requirements and the supplied Visual Intent.

## 8. Formalization Status

This document is **PROPOSED**.

The foundational schemas do not currently establish a complete machine-readable Command → Visual Intent transformation contract, field cardinality rules, serialization format, or formal conflict-resolution algorithm.

Those mechanisms require separate specification work before they can become normative implementation requirements.

## 9. Non-Goals

This document does not:

- define model-specific prompts;
- define provider API parameters;
- guarantee command capability;
- define a canonical serialization format;
- define a verification threshold;
- silently resolve conflicting intent;
- replace the foundational Command or Visual Intent schemas.
