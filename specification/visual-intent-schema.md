# OpenVisualSpec Visual Intent Schema

**Specification Version:** 0.1.0  
**Status:** Draft

## 1. Purpose

A Visual Intent describes the desired visual outcome independently
of any specific model, provider, prompt syntax, or execution method.

## 2. Core Fields

### Subject

What is being represented?

### Purpose

Why is the visual being created?

### Medium

What visual medium or rendering approach is desired?

### Composition

How should the visual elements be arranged?

### Framing

What viewpoint, camera perspective, or framing is required?

### Lighting

What lighting conditions or tonal treatment are desired?

### Colour

What colour palette or colour constraints apply?

### Typography

What textual, typographic, or labelling requirements apply?

### Environment

What setting, background, or surrounding context is required?

### Mood

What emotional or visual tone is intended?

### Constraints

What must be included, excluded, preserved, limited, or avoided?

### Output

What aspect ratio, format, resolution, orientation, or delivery
requirements apply?

### References

What supplied images, documents, data, or other reference materials
inform the intended result?

## 3. Model Independence

A Visual Intent MUST remain independent of any particular AI model
or provider.

Model-specific instructions belong to the execution or adapter layer.

## 4. Completeness

A Visual Intent MAY use only the fields relevant to a particular task.

Not every visual task requires every field.

## 5. Principle

**Visual Intent defines what should be achieved; execution defines how
a target system is asked to achieve it.**