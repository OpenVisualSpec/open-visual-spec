# OpenVisualSpec

**An open, model-neutral specification for expressing, compiling, testing, and evaluating visual intent for generative AI.**

> **Status:** Early Draft · Version 0.1.0

## What is OpenVisualSpec?

OpenVisualSpec is an open, model-neutral specification for describing visual intent in a structured and reusable way.

The project introduces a human-readable command layer such as:

```text
/INFOGRAPHIC
/REALISTIC
/PORTRAIT
/BLUEPRINT
```

These are user-defined semantic macros. They are not official commands, API parameters, or privileged capabilities of any AI provider unless that provider explicitly documents them as such.

Core Principle
Syntax describes intent; syntax does not create capability.

OpenVisualSpec keeps the following concepts separate:

Visual Command
Visual Intent
Prompt
Context
Constraint
Output Contract
Model
Model Version
Adapter
Output
Evaluation
Benchmark

This separation is fundamental to the project.

Why OpenVisualSpec Exists

Generative AI systems can interpret similar instructions differently across models, providers, model versions, contexts, and execution conditions.

OpenVisualSpec aims to make visual AI work more:

structured
model-neutral
testable
reproducible
evidence-based

The objective is not to create "magic prompts". The objective is to create a clearer specification layer between human intent and AI execution.

How OpenVisualSpec Works

The project is built around the following conceptual flow:

Human Intent
    ↓
Visual Command
    ↓
Visual Intent Specification
    ↓
Context + Constraints + Output Contract
    ↓
Model / System Adapter
    ↓
Model-specific Execution
    ↓
Generated Output
    ↓
Evaluation
    ↓
Refinement

The canonical specification remains independent of any particular model or provider.

Project Structure

open-visual-spec/
│
├── README.md
│
├── specification/
│   ├── README.md
│   ├── terminology.md
│   ├── command-schema.md
│   ├── visual-intent-schema.md
│   ├── execution-schema.md
│   └── evaluation-schema.md
│
├── commands/
│   ├── README.md
│   └── infographic.md
│
├── benchmarks/
│   ├── README.md
│   └── methodology.md
│
├── adapters/
│   └── README.md
│
└── docs/
    └── README.md

    Current Scope

OpenVisualSpec currently focuses on five foundational areas:

Visual Command Semantics
Defining reusable human-readable command macros.
Visual Intent Specification
Describing the desired visual outcome independently of a specific model.
Execution Structure
Defining how a visual specification can be translated into model-specific instructions.
Evaluation and Benchmarking
Establishing repeatable methods for assessing output quality and instruction adherence.
Evidence and Verification
Distinguishing documented capability, practical behaviour, experimental results, and unsupported claims.

What a Visual Command Is

A Visual Command is a concise shorthand for expressing a primary visual intent.

Example:
/INFOGRAPHIC

The command represents a semantic request for an information-dense visual with structured hierarchy, grouping, concise labels, and purposeful spatial relationships.

The slash notation itself does not create a new model capability.

What a Visual Command Is Not

A Visual Command is not:

a secret AI command;
a guaranteed model instruction;
an API parameter;
a mechanism for bypassing model restrictions;
proof of superior model performance;
an official command of an AI provider unless explicitly documented by that provider.
Model Neutrality

OpenVisualSpec is designed to remain independent of any single AI provider.

A canonical Visual Intent SHOULD be capable of being translated into instructions appropriate for different models or systems without changing the underlying user intent.

Model-specific behaviour belongs to the execution and adapter layers.

Evaluation Philosophy

OpenVisualSpec evaluates results and evidence, not marketing claims.

A command or prompt SHOULD be evaluated using documented conditions such as:

instruction adherence;
semantic accuracy;
layout accuracy;
text accuracy;
constraint compliance;
visual hierarchy;
consistency;
reproducibility;
failure modes.

Results MUST be interpreted within their documented test conditions.

A result observed on one model, version, date, or execution configuration MUST NOT automatically be treated as a universal property.

Verification Status

OpenVisualSpec uses the following verification states:

verified
partially-verified
experimental
deprecated

Verification status reflects the evidence available for a command or specification and may change as new testing becomes available.

Evidence and Provenance

Where practical, documented results SHOULD identify:

target system;
model and version;
test date;
execution conditions;
evaluation methodology;
evidence location.

The project favours transparent evidence over unsupported performance claims.

Roadmap
 Complete foundational specification v0.1.0
 Define the first complete command specification
 Establish the benchmark methodology
 Publish initial evaluation cases
 Add model adapter specifications
 Publish reproducible test results
 Build public documentation
 Develop validation and tooling support
 Explore agentic workflow integration
 Explore machine-readable and programmatic interfaces

 Open Source and Commercial Direction

The project is designed around an open specification and public knowledge base.

The long-term model may include open-source specifications and documentation together with separately developed commercial products and services such as advanced Power Prompts, optimisation workflows, specialised adapters, evaluation tooling, automation, or professional integrations.

Open-source components and commercial components will be clearly identified and separately licensed where appropriate.

Important Limitations

OpenVisualSpec does not guarantee a specific generated result.

Generative AI behaviour can vary due to:

model architecture;
model version;
provider;
context;
available tools;
reference material;
generation settings;
system changes;
evaluation conditions.

The project therefore treats reproducibility and verification as ongoing engineering problems rather than assumptions.

Contributing

OpenVisualSpec is intended to develop through transparent specifications, documented experimentation, reproducible testing, and community contribution.

Contributions should distinguish clearly between:

documented facts;
measured results;
experimental observations;
personal interpretations;
unsupported claims.

Contribution guidelines will be expanded as the project matures.

Project Status

OpenVisualSpec is currently an early-stage experimental specification project.

The repository is being developed incrementally, with the foundational specification established before the command library, benchmark suite, adapters, and tooling are expanded.

License

The licensing model for OpenVisualSpec is currently under review.

The applicable license for each open-source component will be published before broad external reuse, redistribution, or community contribution is invited.

Commercial materials, products, services, and future proprietary tooling may be governed by separate terms.
