# Language Documentation

This page contains the documentation for the language. 

_-- Work in progress --_ 

## General

The `erdiagram` keyword together with a name always has to be included at the top. 
To generate SQL Code use the `generateSql` keyword next.

```
erdiagram University
generateSql

...
```


## Entity

Entities are created with the `entity` keyword followed by a unique name. [Attributes](##Attributes) of an Entity are contained within curly braces.

> Entities have to include a primary key for models to be valid and generate SQL code.
 
```
entity Student {
   student_id: int key
}
```

### Weak entities

### Inheritance


## Relationship

Relationships are created with the `relationship` keyword followed by a unique name. The participating relationships are contained within curly braces. Relationships can also include [Attributes](##Attributes).

```
relationship publishes {
   Professor[N] -> Publishes[N]
}
```

### Recursive Relationship

### Ternary Relationship

```
relationship takes_exam {
    Course[N] -> Professor[1] -> Student[N]
}
```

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
