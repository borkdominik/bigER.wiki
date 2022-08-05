The table below provides an overview of the supported ER concepts in bigER.

> ✅ - Supported  
⏺ - Partly supported  
❌ - Not supported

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

<br>



For more information on how to use the concepts, see the [Language Documentation](https://github.com/borkdominik/bigER/wiki/Language).
