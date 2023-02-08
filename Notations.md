📖 **Table of Contents**
1. [Changing the Notation](#changing-the-notation)
2. [Overview of ER Notations](#overview-of-er-notations)
3. [UML Notation](#uml-notation)

## Changing the Notation
The notation can be changed in the header of `.erd` files:

```java
erdiagram Example

notation = default // change the notation

entity A {}
entity B {}

relationship Rel {
   A[1] -> B[N] // specify cardinality and participation constraint
}

```

The currently supported notations are:
- Default: `default` (used if the notation is not specified)
- Bachman: `bachman`
- Chen: `chen`
- Crow's Foot: `crowsfoot`
- UML: `uml`


## Overview of ER Notations

| Syntax | Description |  Bachman | Chen | Crow's Foot |
| ------ | ------ | ------ | ------- | ------- |
| `[0..1]`| Zero or One | <img width="175" alt="Bachman Zero or One" src="https://user-images.githubusercontent.com/39776671/195888052-f3805138-bd73-4c91-8a3f-2c1a171d931a.png"> | <img width="175" alt="Chen Zero or One" src="https://user-images.githubusercontent.com/39776671/195888821-d79efaf1-22aa-4555-b773-8fef5a170a50.png"> | <img width="175" alt="Crows Foot Zero or One" src="https://user-images.githubusercontent.com/39776671/195888835-9a1f8ca1-8b61-4114-b058-9640d2f41413.png"> |
| `[0..N]`| Zero or Many  | <img width="175" alt="Bachman Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888057-62679d01-6075-46ef-bf8f-451f9f3a7cb2.png"> | <img width="175" alt="Chen Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888826-665c5d1e-8f22-48a5-9ddc-fe97b1dd9048.png"> | <img width="175" alt="Crows Foot Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888839-27c82d7a-ab36-420e-bd42-43d253da17db.png"> |
| `[1]` or `[1..1]` | One and only One  | <img width="175" alt="Bachman One" src="https://user-images.githubusercontent.com/39776671/195888055-953f6f8b-a3f9-4d7b-bd2a-d038dccbab49.png"> | <img width="179" alt="Chen One" src="https://user-images.githubusercontent.com/39776671/195888814-1f9b1d95-b048-4152-a6d9-21173f865a81.png"> | <img width="175" alt="Crows Foot One" src="https://user-images.githubusercontent.com/39776671/195888829-05177648-72c6-46c3-8b48-1ee77198be12.png"> |
| `[N]` or `[1..N]`| One or Many | <img width="175" alt="Bachman Many" src="https://user-images.githubusercontent.com/39776671/195888059-49bd8006-efa7-440a-a07f-c1bc6b7627d9.png"> | <img width="175" alt="Chen Many" src="https://user-images.githubusercontent.com/39776671/195888820-7d2622b2-700d-4999-a542-a5e653b34dfc.png"> | <img width="175" alt="Crows Foot Many" src="https://user-images.githubusercontent.com/39776671/195888832-1207d3dd-d5f5-4b93-8864-c757ae13711a.png"> |

## UML Notation

UML is often used for data modeling and its concepts are similar to ER modeling with slight variations. In bigER, the UML notation has the following differences:
- Binary relationships are rendered as direct connections with no connecting diamond node
- Visibility of attributes can be specified
- Aggregation and Composition relationships can be specified 

### Binary- & Ternary Relationships

| Binary without labels | Binary with labels |
| --- | --- |
|<img width="400" alt="UML Notation: binary relationship without edge labels" src="https://user-images.githubusercontent.com/39776671/217596196-323f684c-1edb-4830-9f81-975ce50a9d0e.png">| <img width="400" alt="UML Notation: binary relationship with edge labels" src="https://user-images.githubusercontent.com/39776671/217597276-1e244d97-e7d1-417f-9922-92ebeac3bef4.png">|

| Ternary without labels | Ternary with labels |
| --- | --- |
|<img width="400" alt="UML Notation: ternary relationship without edge labels" src="https://user-images.githubusercontent.com/39776671/217595987-37199866-9bc3-4727-9154-d7a02c7dac3f.png">|<img width="400" alt="UML Notation: ternary relationship with edge labels" src="https://user-images.githubusercontent.com/39776671/217597735-88bb8ebd-22b9-4abe-8e05-c391fb26b550.png">|

### Visibility

The UML Notation allows specifying the _visibility_ of attributes. The visibility is shown in the diagram, and it has no effect on the output of the generators. 

<details><summary>Show Textual ER Model <em>(click to open)</em></summary>
<br/>

```
entity Example1 {
    + attr1: INT key
    - attr2: VARCHAR
    # attr3: VARCHAR
    ~ attr4: DATE
}

entity Example2 {
    public attr1: INT key
    private attr2: VARCHAR
    protected attr3: VARCHAR
    package attr4: DATE
}
```

</details>

<img width="450" alt="Screenshot 2023-02-08 at 18 16 44" src="https://user-images.githubusercontent.com/39776671/217603754-cb862b2e-f8fc-471a-a8e0-401a2c44aef3.png">


### Aggregation & Composition

| Name | Syntax | Diagram |
| --- | --- | --- |
| Aggregation (right) | `A -* B` | <img width="400" alt="Aggregation (right)" src="https://user-images.githubusercontent.com/39776671/217606693-779402a4-ba8d-490f-9a39-ee6c8b6eb5ac.png"> |
| Aggregation (left) | `A *- B` |<img width="400" alt="Aggregation (left)" src="https://user-images.githubusercontent.com/39776671/217606699-6a8ccee8-8210-49de-83ca-7695f3610140.png"> |
| Composition (right) | `A -o B` | <img width="400" alt="Composition (right)" src="https://user-images.githubusercontent.com/39776671/217606703-72a7de4e-1913-4bad-887b-b19eb38ebc3f.png">|
| Composition (left) | `A o- B` | <img width="400" alt="Composition (left)" src="https://user-images.githubusercontent.com/39776671/217606706-3b7e735c-02bd-4d73-ba1f-916a14e998c4.png"> |









