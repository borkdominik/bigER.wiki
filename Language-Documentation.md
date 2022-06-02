> ⚠️ This page is still work in progress, for now, please use the example below to get started:

<details>
  <summary>example.erd (click to expand)</summary>

```
erdiagram University
generateSql

entity Person {
    full_name: string key
    birthday: datetime
    age: int derived
}

entity Student extends Person {
    matr_nr: int key
    undergraduate: boolean
}

entity Course {
    course_id: int key
    title: string
}

weak entity Lecture {
    lect_nr: int partial-key
}

weak relationship contains {
    Course[1] -> Lecture[N]
}

entity Professor extends Person {
    pers_nr: int key
}

entity Publication {
    pub_id: int key
    title: string
    research_area: string optional
}

relationship takes_exam {
    Course[N] -> Professor[1] -> Student[N]
    points: double
}

relationship publishes {
    Publication[N] -> Professor[N]
}
```
</details>



<br>

Elements:
- Header and Options
- Entity
- Relationship
- Attribute
- Comment


## Header and Options

Each `.erd` file is required to have a header located at the top. The basic header consists of the `erdiagram` keyword followed by a name for the model. 

```java
// Basic Header
erdiagram name
```

The header can be further extended with options. Only supported so far is the `generate` option with the value `sql`. By default the value is set to `off`. 

```java
// Header with generate option
erdiagram name {
   generate=sql
}

```
<br>

<br>

## Entity
 
Entities are created with the `entity` keyword followed by a name and optionally contain [Attributes](##Attributes) within curly braces. Note that names for entities have to be unique within a file.
 
```
// Entity without attributes
entity Basic

// Entity with attributes
entity Student {
   student_id: int key
}
```

**Weak entities**

Entities can be further classified as `weak`, meaning their existence depends on another (strong) entity. This requires the weak entity to contain a partial key and the 


**Inheritance**

<br>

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
<br>

**Ternary Relationship**  
```
relationship takes_exam {
    Course[N] -> Professor[1] -> Student[N]
}
```
<br>

### Recursive Relationship

<br>

## Attributes

Attributes follow the form `name: datatype classification`.

<br>

**Datatypes**

The following datatypes can be used:

* `string`
* `int`
* `double`
* `boolean`
* `datetime`

<br>

**Classification**

* `key`
* `partial-key` (only for weak entities)
* `optional`
* `derived`

## Comments

Both, single-line and multi-line comments are supported.

```java
// Single-line comment

/* 
   Multi-line
   comment
*/
```
