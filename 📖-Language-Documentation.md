This page contains the documentation for the language.  


**_----- Work in progress -----_**

## General

### Header
The header has to include the `erdiagram` keyword followed by a name for the model. To enable SQL code generation use the `generateSql` flag next.

```
erdiagram University
generateSql
```

### Comments
Both single-line and multi-line comments are supported.

```
// Single-line comment

/* 
   Multi-line
   comment
*/
```


## Entity

Entities are created with the `entity` keyword followed by a unique name and can contain [Attributes](##Attributes) within curly braces.
 
```
entity Student {
   student_id: int key
}
```

### Weak entities

### Inheritance


## Relationship

Relationships are created with the `relationship` keyword followed by a unique name and contain the participating entities within curly braces. Cardinality is stated within square brackets.


```
relationship publishes {
   Professor[1] -> Publication[N]
}
```

Relationships can also include [Attributes](##Attributes).


```
relationship take_exam {
   Student[N] -> Exam[N]
   points: double
}
```

### Ternary Relationship

```
relationship takes_exam {
    Course[N] -> Professor[1] -> Student[N]
}
```

### Recursive Relationship

## Attributes

Attributes follow the form `name: datatype classification`.

### Datatypes

The following datatypes can be used:

* `string`
* `int`
* `double`
* `boolean`
* `datetime`

### Classification

* `key`
* `partial-key` (only for weak entities)
* `optional`
* `derived`
