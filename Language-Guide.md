# Language Guide

<!-- <img src="./images/full-syntax-graph.png"/> -->

## Comments

```java
// single-line comment

/*
    multi-line comment
*/
```

## Model

Each ER model requires a header that is located at the top of every `.erd` file. The header includes the `erdiagram` keyword with a name for the model.

<img src="./images/header-syntax.png" height="120px"/>

**Example**
```json
erdiagram ModelName

// -- Options
generate=off // optional
notation=default // optional

// -- Entities and Relationships
```



### Generate

Controls the Code Generator.

<img src="./images/generate-syntax.png" height="50px"/>

**Options**

| Option  | Description  |
|---|---|
| `off`  | Turns the code generator off.   |
| `sql`  | Generate SQL tables in form of `CREATE TABLE` statements.  |

### Notation

Changes the notation of the corresponding ER diagram.

<img src="./images/notation-syntax.png" height="50px"/>

**Options**

| Notation  | Description  |
|---|---|
| `default`  | Default Notation  |
| `chen`  | Chen Notation |
| `minmax`  | Min-Max Notation |
| `bachman` | Bachman Notation |
| `crowsfoot` | Crow's Foot Notation |
| `uml` | UML Notation |







## Entity

Entities are specified through the `entity` keyword followed with a *name* (ideally in upper-case). Optionally, the preceeding `weak` keyword defines entities as *weak*, and entities can *extend* another entity to inherit the attributes when using `extends`. Curly braces following the name are required and can include *attributes* (go to Section). 

<img src="./images/entity-syntax.png" height="75px"/>

```json
// -- Basic Entity
entity Basic {}

// -- with Attributes
entity WithAttr { 
    attr1 key
    attr2
}
```

### Weak Entity

```json
entity StrongEntity {
    attr key
}

weak entity WeakEntity { 
    attr partial-key
}

weak relationship depends {
    WeakEntity -> StrongEntity
}
```


### Inheritance

> ⚠️ (experimental)

```
entity Vehicle {
    manufacturer
    cost
}

entity Car extends Vehicle {
    serial_nr
}
```



## Attributes

<img src="./images/attribute-syntax.png" height="60px"/>

```json
// -- Basic
attr

// -- Datatype
attr: VARCHAR(255)
attr : integer

// -- Key
attr key
attr: INTEGER key

// -- Partial Key
attr partial-key 
attr: INTEGER partial-key

// -- Other Types
attr optional
attr derived
attr multi-valued
```

## DataType

<img src="./images/datatype-syntax.png" height="60px"/>

## Attribute Type

| Type  | Description  |
|---|---|
| `none`  | Simple |
| `key`  | Key attributes uniquely identify entities |
| `partial-key`  | Partial key, used for weak entities |
| `optional` | Optional attributes can have no value (i.e., *NULL*)  |
| `derived` | Can be derived from another attribute (e.g., *age* from *birthday*) |
| `multi-valued` | UML Notation |

## Relationship

<img src="./images/relationship-syntax.png" height="120px"/>

