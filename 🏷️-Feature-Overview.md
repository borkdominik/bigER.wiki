> ### ⚠️ This page is still work in progress and might contain outdated information or change over time.

<br>

The bigER modeling tool offers *Hybrid Modeling* of Entity Relationship models, allowing to create ER Diagrams either with a textual editor or by interacting with the corresponding graphical view. Both components are synchronized, however, the textual model acts the leading model, meaning the diagram is generated out of the textually specified model elements. 


Features of the bigER Modeling Tool can be put into four different categories:
- **ER Concepts** - ER model concepts supported by the language
- **Textual Editor** - Smart editing features for the textual code editor (including supported LSP methods)
- **Diagram**
- **Generator**

<br>

### ER Concepts

| Concept | Text | Diagram | Generator | Additional Info | 
| ------- | :--: | :-----: | :-------: | --------------- |
| **Entity**  | ✔️ | | | `entity` |
| Weak Entity | ✔️ | | | `weak entity`  |
| Inheritance | ✔️ | | | `entity A extends B` |
| **Binary Relationship**  | ✔️ | | | `relationship`<br> `A -> B` |
| Ternary Relationship | ✔️ | | | `A -> B -> C`  |
| Recursive Relationship | ✔️ |  | | `A -> A`  |
| Cardinality | ✔️ | | | `A[1] -> B[N]` (1:1, 1:N, N:N)  |
| Min-Max Notation |  | | | For now: `A["0..1"]` -> `A["1..N"]` <br> (not supported with SQL generation) |
| Partial/Full Participation | | | | |
| **Attribute** | ✔️ | | | `name: datatype classification` |
| Datatypes | ✔️ | | | `string`, `int`, `double`, `boolean`, `datetime` |
| Classifications | ✔️ | | | `key`, `partial-key`, `optional`, `derived`, `multi-valued` |

> See the [Language Documentation](https://github.com/borkdominik/bigER/wiki/Language-Documentation) for more details.

<br>

### Textual Editor

The textual editor offers both declarative and programmatic language features. Declarative language features are realized through configuration files, while the programmatic language features are offered by a language server communicating through the [*Language Server Protocol (LSP)*](https://microsoft.github.io/language-server-protocol/).

#### Declarative language features 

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


#### Programmatic language features 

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

### Diagram



<br>

### Generator


