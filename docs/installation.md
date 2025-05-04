# Installation

This is reposiotry is supposed to be included in a programming language specific repository as a [github subtree](https://docs.github.com/en/get-started/using-git/about-git-subtree-merges) using the following command:

```shell
# Add as subtree named 'common'
git subtree add --prefix=common https://github.com/asterkin/bluezone-app.git main
```

To install system modules, common for all programming languages (e.g. UML diagrams generation), invoke:

```shell
./scripts/install.sh
```

## UML Diagrams Generation

The [Makefile](../Makefile) included in this repository provides a generic solution for generating UML diagrams from the [PlantUML](https://pdf.plantuml.net/1.2021.1/PlantUML_Language_Reference_Guide_en.pdf) specification source file.
***TODO: guidelines how to use it the language-specific projects***
