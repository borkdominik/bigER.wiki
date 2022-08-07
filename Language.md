
<!-- <img src="./images/full-syntax-graph.png"/> -->

# Table of Contents
- [ER Model](#er-model)
   - [Generator](#generator)
   - [Notation](#notation)
- [Entity](#entity)
   - [Weak Entity](#weak-entity)
   - [Inheritance](#inheritance)
- [Attributes](#attributes)
   - [DataType](#datatype)
   - [Classifiers](#classifiers)
- [Relationship](#relationship)
  - [Degree](#degree)
  - [Cardinality](#cardinality)
- [Comments](#comments)  




## ER Model

ER models are specified in `.erd` files with the `erdiagram` keyword and a *model name*. 

After the header follow *options* for changing the [generator](#generator) or [notation](#notation) before the specification of *model elements*. 

<br>

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/header-syntax.png" width="50%"/>
</details>

```java
// header
erdiagram Name

// options, can be in any order
generate=off
notation=default

// model elements
entity A { id key }
entity B { id key }
relationship R { E1 -> E2 }  
```

<br>


### Generator

The `generate` option enables the code generator. By default it is set to `off`.

<br>

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/generate-syntax.png" width="25%">
</details>

| Option | Description  |
|---|---|
| `off` | Turns the code generator off.  |
| `sql`  | Generate SQL tables in form of `CREATE TABLE` statements.  |



<br>


### Notation

The `notation` option changes the representation in the ER diagram to a specific notation. By default, it is set to `default`. 

See [Notations](https://github.com/borkdominik/bigER/wiki/Notations) for more information. 

<br>

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/notation-syntax.png" width="25%"/>
</details>

| Option  | Description  |
|---|---|
| `default`  | Default Notation  |
| `chen`  | Chen Notation |
| `minmax`  | Min-Max Notation |
| `bachman` | Bachman Notation |
| `crowsfoot` | Crow's Foot Notation |
| `uml` | UML Notation |


<br>

## Entity

An `entity` includes a *name* and [attributes](#attributes) within curly braces. Entities can be declared [weak](#weak-entity) and [extend](#inheritance) other entities.

<!-- Entities are specified through the `entity` keyword followed with a *name* (ideally in upper-case). Optionally, the preceeding `weak` keyword defines entities as *weak*, and entities can *extend* another entity to inherit the attributes when using `extends`. Attributes are defined within curly braces. -->

<br>

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/entity-syntax.png" width="60%"/>
</details>

```java
// Basic Entity
entity Basic {}

// Entity with Attributes
entity WithAttr { 
    attr1 key
    attr2
}
```

<br>

### Weak Entity

```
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

<br>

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

<img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/attribute-syntax.png" width="40%"/>

```java
// Basic
attr

// Datatype
attr: VARCHAR(255)
attr : integer

// Classifiers
attr key
attr partial-key 
attr optional
attr derived
attr multi-valued
```

### DataType

<img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/datatype-syntax.png" width="25%"/>

### Classifier

| Classifier  | Description  |
|---|---|
| `none`  | Simple |
| `key`  | Key attributes uniquely identify entities |
| `partial-key`  | Partial key, used for weak entities |
| `optional` | Optional attributes can have no value (i.e., *NULL*)  |
| `derived` | Can be derived from another attribute (e.g., *age* from *birthday*) |
| `multi-valued` | UML Notation |

## Relationship

<img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/relationship-syntax.png" width="75%"/>

<img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/relationEntity-syntax.png" width="25%"/>

### Degree

<!-- The degree *n* refers to the amount of entities participating in a relationship, which can be *binary* (*n*=2) or *ternary* (*n*=3). There is also the option for self-references through a  *recursive relationship*.-->

```
relationship Binary {
    E1 -> E2
}

relationship Ternary {
    E1 -> E2 -> E3 
}

relationship Recursive {
    E1 -> E1
}
```


### Cardinality

```
relationship OneToOne {
    E1 [1] -> E2 [1]
}

relationship OneToMany {
    E1 [1] -> E2 [N]
}

relationship ManyToMany {
    E1 [N] -> E2 [N]
}

relationship Custom {
    E1 ["custom"] -> E2 ["(1, *)"]
}
```

## Comments

Single-line and multi-line comments are supported.

```java
// single-line comment

/*
    multi-line comment
*/
```

