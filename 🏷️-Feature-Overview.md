This page provides a detailed overview for the available features of the bigER tool.

## General 


## Language

See the [Language Documentation](https://github.com/borkdominik/bigER/wiki/Language-Documentation) for how to use the language.

_Supported ER concepts_

| ER Concept  | Textual Notation | 
| ------------- | ------------- |
| **Entity**  | `entity`  |
| Weak Entity | `weak entity`  |
| Inheritance | `entity A extends B` |
|   |   |
| **Relationship**  | `relationship`  |
| Binary | `A -> B`  |
| Ternary | `A -> B -> C`  |
| Recursive  | `A -> A`  |
| Cardinality | `A[1] -> B[N]` (1:1, 1:N, N:N) - Custom: `A["0..1"]` -> `A["1..N"]` |
|   |   |
| **Attribute** | `name: datatype classification` |
| Datatypes | `string`, `int`, `double`, `boolean`, `datetime` |
| Classifications | `key`, `partial-key`, `optional`, `derived`, `multi-valued` |


## Editor 

_Supported [Language Server Protocol (LSP)](LSP) Features_


## Diagram


## Generator

Generates `CREATE TABLE` statements

