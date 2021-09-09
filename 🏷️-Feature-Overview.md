### Supported ER concepts

| ER Concept  | Status | Additional Info | 
| ------------- | -------------| ------------- |
| **Entity**  | ☑️ | `entity`  |
| Weak Entity | ☑️ | `weak entity`  |
| Inheritance | ☑️ | `entity A extends B` |
| **Relationship**  | ☑️ | `relationship`  |
| Binary | ☑️ | `A -> B`  |
| Ternary | ☑️ |  `A -> B -> C`  |
| Recursive  | ☑️ |  `A -> A`  |
| Cardinality | ☑️ | `A[1] -> B[N]` (1:1, 1:N, N:N)  |
| Min-Max |  | For now: `A["0..1"]` -> `A["1..N"]` |
| **Attribute** | ☑️ |  `name: datatype classification` |
| Datatypes | ☑️ |  `string`, `int`, `double`, `boolean`, `datetime` |
| Classifications | ☑️ |  `key`, `partial-key`, `optional`, `derived`, `multi-valued` |

See the [Language Documentation](https://github.com/borkdominik/bigER/wiki/Language-Documentation) for how to use the language.

## Editor 

_Supported [Language Server Protocol (LSP)](LSP) Features_


## Diagram


## Generator

Generates `CREATE TABLE` statements

