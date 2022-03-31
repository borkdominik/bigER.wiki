>  ⚠️ This page is still work in progress.


Features of the bigER Modeling Tool are summarized in four different sections:
- [**ER Concepts**](#er-concepts), displaying support for concepts of the ER model within the different components 
- [**Textual Editor**](#textual-editor), containing smart editing features for the textual code editor (including supported LSP methods)
- [**Diagram**](#diagram), showing how the model elements are rendered graphically and possible interactions
- [**Generator**](#generator) 

<br>

## ER Concepts

✅ Supported - ⏺ Partly supported - ❌ Not supported

| ER Concept    | Textual       | Graphical | Generator | Additional information
| ------------- |:-------------:| :--------:| :-------: | ------------
| **Entities**              | | | |
| Strong Entity             | ✅ | ✅ | ✅ |
| Weak Entity               | ✅ | ✅ | ✅ |
| **Relationships**         | | | |
| Binary Relationship       | ✅ | ✅ | ✅ | `A -> B`
| Unary Relationship        | ✅ | ✅ | ✅ | `A -> A`
| Ternary Relationship      | ✅ | ✅ | ✅ | `A -> B -> C`
| N-ary Relationship        | ❌ | ❌ | ❌ | Only up to ternary (3-ary) supported
| Cardinality               | ✅ | ✅ | ✅ | `1:1`, `1:N`, `N:1`, `N:N`
| Cardinality Constraints   | ⏺ | ⏺ | ❌ | Alternative notation: <br> `A["0..1"] -> B["1..N"]`
| Participation Constraints | ❌ | ❌ | ❌ | 
| Roles                     | ⏺ | ⏺ | ❌ | Alternative notation: <br> `A["role1"] -> A["role2"]`
| **Attributes**            | | | |
| Entity Attributes         | ✅ | ✅ | ✅ |
| Relationship Attributes   | ✅ | ⏺ | ✅ | Graphical: Visible only on hover
| Keys                      | ✅ | ✅ | ✅ | `key` (primary key) <br> `partial-key` (for weak entities)
| Datatypes                 | ✅ | ✅ | ✅ | 
| Composite Attribute       | ❌ | ❌ | ❌ | 
| Multi-valued Attribute    | ✅ | ✅ | ❌ | Generator: not supported
| Derived Attribute         | ✅ | ✅ | ✅ | 
| Optional Attribute        | ✅ | ✅ | ✅ |
| **EER Concepts**          | | | |
| Generalisation            | ✅ | ✅ | ✅ | 
| Aggregation               | ❌ | ❌ | ❌ |


<!-- Old table
| Concept | Text | Diagram | Generator | Additional Info | 
| ------- | :--: | :-----: | :-------: | --------------- |
| **Entity**  | ✔️ | ✔️ | ✔️ | Basic entity <br> (primary key required) |
| Weak Entity | ✔️ | ✔️ | ✔️ | Existence depends on another entity <br> (additional partial key required)  | 
| **Binary Relationship**  | ✔️ | ✔️ | ✔️ | `A -> B` |
| Ternary Relationship | ✔️ | ✔️ | ✔️ | `A -> B -> C`  |
| Recursive Relationship | ✔️ | ✔️ | ✔️ | `A -> A`  |
| **Cardinality** | ✔️ | ✔️ | 〰️ | Can be `1:1`, `1:N`, `N:1`, `N:N` <br> Custom values within `"` or `'`, e.g. `A["0..1"] -> A["1..N"]` <br> (Custom cardinality is not supported with SQL generation |
| Min-Max |  | | | Alternative notation for cardinality |
| Partial/Full Participation | | | | |
| **Attributes** | ✔️ | ✔️ | ✔️  | Can be declared for entities or relationships <br> (Relationship attributes are only visible in the diagram on hover)  |
| **Keys** | ✔️ | ✔️ | ✔️ | `key` (primary key) and `partial-key` (for weak entities) |
| Datatypes | ✔️ | ✔️ | ✔️ | `string`, `int`, `double`, `boolean`, `datetime` |
| Attribute Classifications | ✔️ | ✔️ | 〰️ | `key`, `optional`, `derived`, `multi-valued` <br> (only partially supported with SQL generation) |
| Generalization (EER) | ✔️ | ✔️ | ✔️ | Lower-level entities inherit common attributes from a higher-level entity |
| Aggregation (EER) | | | | |
-->

<br>

> See the [Language Documentation](https://github.com/borkdominik/bigER/wiki/Language-Documentation) for more details and how to use these concepts.



## Textual Editor

The textual editor contains various language features to assist in creating correct ER models and are categorized as either *declarative* or *programmatic*. Declarative language features are realized through configuration files, while the programmatic language features are offered by a language server communicating through the [Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/).

### Declarative language features 

| Feature  | Supported | Additional info  |
| ------------- | :------:| ------------- | 
| Syntax Highlight | ✔️ | With TextMate Grammar | 
| Snippets |  |  |
| Bracket matching | ✔️ |  |
| Bracket autoclosing | ✔️ |  |
| Bracket autosurrounding |  |  |
| Comment toggling | ✔️ |  |
| Auto indentation | |  |
| Folding | |  |


### Programmatic language features 

| LSP method  | Supported | Additional info  |
| ------------- | :------:| ------------- | 
| PublishDiagnostics | | | 
| Completion & Completion Resolve |  |  |
| Hover | |  |
| SignatureHelp | |  |
| Definition |  |  |
| TypeDefinition | |  |
| Implementation | |  |
| References | |  |
| DocumentHighlight | |  |
| DocumentSymbol | |  |
| CodeAction | |  |
| CodeLens & CodeLens Resolve | |  |
| DocumentLink & DocumentLink Resolve | |  |
| DocumentColor & Color Presentation | |  |
| Formatting | |  |
| RangeFormatting | |  |
| OnTypeFormatting | |  |
| Rename & Prepare Rename | |  |
| FoldingRange | |  |

<br>

## Diagram



<br>

## Generator


