# OpenVisualSpec Visual Intent — Canonical JSON Example

**Specification Version:** 0.1.0  
**Status:** Example

This example demonstrates a machine-readable representation of the currently documented Visual Intent fields.

It is an example, not a normative JSON Schema.

```json
{
  "subject": "Quarterly business report",
  "purpose": "Communicate key business information quickly",
  "medium": "Information-dense infographic",
  "composition": "Clear visual hierarchy with structured grouping",
  "typography": "Concise labels for principal information",
  "constraints": [
    "Preserve metric-to-label relationships"
  ],
  "output": {
    "orientation": "landscape"
  }
}
```

## Field Coverage

The example uses only fields defined by the Visual Intent specification:

- Subject
- Purpose
- Medium
- Composition
- Typography
- Constraints
- Output

Fields not needed by this example are omitted.

## Model Independence

No model, provider, prompt syntax, generation parameter, or execution mechanism is included.

## Status

This document does not establish:

- field types as normative requirements;
- cardinality rules;
- validation rules;
- serialization requirements;
- required fields;
- conflict-resolution semantics.

Those remain unspecified by the current foundational Visual Intent schema.
