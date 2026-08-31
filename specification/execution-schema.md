# Execution Schema

Execution describes how a canonical Visual Intent is translated into
an actual model-specific generation request.

## Execution Object

An execution SHOULD record:

- OpenVisualSpec version
- command(s)
- visual intent
- context
- constraints
- target system
- model
- model version
- adapter
- expanded instruction
- supplied references
- tools used
- output format
- timestamp

## Principle

The canonical specification MUST remain independent of the model.

Model-specific instructions belong to the adapter/execution layer.