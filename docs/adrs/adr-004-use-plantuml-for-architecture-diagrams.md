# ADR-004: Use PlantUML for Architecture Diagrams

## Status
Accepted

## Context

As the BlueZone project aims to support multiple competing implementations using the “Ports and Adapters” architecture and Set-Based Engineering principles, it becomes essential to maintain shared architectural documentation that is:

- **Readable** and **consistent** across technology stacks
- **Version-controlled** alongside the source code
- **Maintainable** in plain text formats (for diffs, reviews, and CI)
- **Capable of expressing diverse views** such as class diagrams, component diagrams, and sequence flows

We require a diagramming tool that integrates cleanly with the Git-based workflow and supports automated documentation pipelines.

## Decision

We will use **PlantUML** as the standard tool for generating all architecture, design, and interaction diagrams in the BlueZone project.

PlantUML offers:

- Text-based syntax compatible with version control
- Support for multiple diagram types: class, component, sequence, activity, etc.
- Simple automation through CLI tools and `Makefile`-based workflows
- Wide adoption and integration into many IDEs, CI pipelines, and Markdown renderers

### Integration

- All `.puml` source files will be stored under the `diagrams/` directory in the `bluezone-app` repository.
- A standard `Makefile` will support rendering `.puml` files to `.png` and `.svg` targets using the shared `plantuml.jar` binary.
- The `scripts/install.sh` script will install Java and download the correct version of PlantUML for local and CI use.

Generated diagrams will be committed alongside their `.puml` source unless project policy changes.

## Benefits

- **Consistent, portable diagrams** across all implementations and documentation
- **Version-controlled text format** allows code review, diffing, and collaboration
- **Low-overhead tooling** for developers in any environment
- **Reusable in Markdown-based documentation** with image embedding

## Consequences

- Requires Java to be installed or provisioned in CI environments
- May be unfamiliar to contributors who prefer GUI-based diagramming tools
- Requires shared conventions for organizing diagram files and naming

## Out of Scope

- Tooling for editing diagrams in WYSIWYG or graphical mode (contributors may use IDE plugins at their discretion)
- Styling standards (e.g., fonts, layout) will evolve incrementally and are not mandated in this ADR

## References

- [PlantUML Language Reference Guide](https://plantuml.com/guide)
- [PlantUML CLI Usage](https://plantuml.com/command-line)
- [Set-Based Engineering in Software (Sterkin, 2025)](https://medium.com/@asher-sterkin/focus-on-core-value-and-keep-cloud-infrastructure-flexible-with-ports-adapters-af79c5fa1e56)

## Date
2025-05-04
