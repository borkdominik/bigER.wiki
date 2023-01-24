**📖 Table of Contents**
1. [ER Model](#er-model)
   - [Notation](#notation)
   - [Comments](#comments)
2. [Entity](#entity)
   - [Weak Entity](#weak-entity)
   - [Inheritance](#inheritance)
3. [Attributes](#attributes)
   - [Datatype](#datatype)
   - [Classifier](#classifier)
4. [Relationship](#relationship)
   - [Degree](#degree)
   - [Cardinality](#cardinality)
   - [Participation](#participation)
   - [Roles](#roles)

> Last updated for: _v0.3.0_
<br>


## ER Model

ER models are specified in `.erd` files with the `erdiagram` keyword and a *model name*. After the header follows an optional [notation](#notation), before specification of the *model elements* (i.e. entities and relationships). 

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://user-images.githubusercontent.com/39776671/214162996-e357dced-d445-4e8a-a03c-277c168bc623.png" alt="Syntax Graph - Model" width="800px">
</details>

```java
// header (required)
erdiagram Name

// notation (optional)
notation=default

// model elements
entity E1 { id1 key }
entity E2 { id2 key }
relationship Rel { E1 -> E2 }  
```

<br>


### Notation

The `notation` option changes the representation in the ER diagram to a specific notation. 

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/notation-syntax.png" alt="Syntax Graph - Notation" width="500px"/>
</details>

| Notation Type  | Description  |
|---|---|
| `default`  | Default Notation  |
| `chen`  | Chen Notation |
| `bachman` | Bachman Notation |
| `crowsfoot` | Crow's Foot Notation |

See [Notations](https://github.com/borkdominik/bigER/wiki/Notations) for more information. 


<br>

### Comments

Single-line and multi-line comments are supported.

```java
// single-line comment

/*
    multi-line comment
*/
```

<br>

## Entity

An `entity` includes a *name* and [attributes](#attributes) within curly braces. 

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/entity-syntax.png" width="800px"/>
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

The preceding `weak` keyboard defines a weak entity. While a `key` attribute is used in strong entities, weak entities use a `partial-key` for identification. The dependency is declared with an additional `weak relationship`. 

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

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/attribute-syntax.png" width="600px"/>
</details>


```java
// Basic
attr

// Datatype
attr: VARCHAR(255)
attr : integer

// Classifiers
attr key
attr partial-key 
attr derived
```

<br>

### Datatype

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/datatype-syntax.png" width="400px"/>
</details>

<br>

### Classifier

| Classifier  | Description  |
|---|---|
| `none`  | Simple |
| `key`  | Key attributes uniquely identify entities |
| `partial-key`  | Partial key, used for weak entities |
| `derived` | Can be derived from another attribute (e.g., *age* from *birthday*) |

<br>

## Relationship

<details>
  <summary><strong>Syntax Graph</strong> <em>(click to open)</em></summary>
  <img src="https://raw.githubusercontent.com/borkdominik/bigER/documentation/docs/images/relationship-syntax.png" width="1000px"/>
  <img width="700px" alt="Syntax Graph - Relation Entity" src="https://user-images.githubusercontent.com/39776671/214442362-d2175c8a-62fe-4612-a382-d940aae65d3e.png">

</details>


<br>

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

<br>

### Cardinality

Cardinality corresponds to the _maximum_ constraint in the number of allowed entity instances. The value for cardinality can be either `1` (one) or `N` (many).

```
// 1-1 (One-To-One)
relationship Rel1 {
    E1[1] -> E2[1]
}

// 1-N (One-To-Many)
relationship Rel2 {
    E1[1] -> E2[N]
}

// N-N (Many-To-Many)
relationship Rel3 {
    E1[N] -> E2[N]
}
```

### Participation

Participation corresponds to the _minimum_ constraint and can be either `0` or `1`.

```java
// zero-or-one (0..1) -> one-and-only-one (1..1)
relationship Rel1 {
    Entity1[0..1] -> Entity2[1..1]
}

// [1..1] is the same as [1] (one)
relationship Rel2 {
    Entity3[1..1] -> Entity4[1]
}

// zero-or-more (0..N) -> one-or-more (1..N)
relationship Rel3 {
    Entity5[0..N] -> Entity6[1..N]
}

// [1..N] is the same as [N] (many)
relationship Rel4 {
    Entity7[1..N] -> Entity8[N]
}
```
<br>

### Roles

Roles can be specified after cardinality- and participation constraints.

```java
relationship Rel {
    E1[ 1 | "role1" ] -> E2[ 1..N | "role2" ]
}
```

