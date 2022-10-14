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



## Overview

| Syntax | Description |  Bachman | Chen | Crow's Foot |
| ------ | ------ | ------ | ------- | ------- |
| `[0..1]`| Zero or One | <img width="175" alt="Bachman Zero or One" src="https://user-images.githubusercontent.com/39776671/195888052-f3805138-bd73-4c91-8a3f-2c1a171d931a.png"> | <img width="175" alt="Chen Zero or One" src="https://user-images.githubusercontent.com/39776671/195888821-d79efaf1-22aa-4555-b773-8fef5a170a50.png"> | <img width="175" alt="Crows Foot Zero or One" src="https://user-images.githubusercontent.com/39776671/195888835-9a1f8ca1-8b61-4114-b058-9640d2f41413.png"> |
| `[0..N]`| Zero or Many  | <img width="175" alt="Bachman Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888057-62679d01-6075-46ef-bf8f-451f9f3a7cb2.png"> | <img width="175" alt="Chen Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888826-665c5d1e-8f22-48a5-9ddc-fe97b1dd9048.png"> | <img width="175" alt="Crows Foot Zero or Many" src="https://user-images.githubusercontent.com/39776671/195888839-27c82d7a-ab36-420e-bd42-43d253da17db.png"> |
| `[1]` or `[1..1]` | One and only One  | <img width="175" alt="Bachman One" src="https://user-images.githubusercontent.com/39776671/195888055-953f6f8b-a3f9-4d7b-bd2a-d038dccbab49.png"> | <img width="179" alt="Chen One" src="https://user-images.githubusercontent.com/39776671/195888814-1f9b1d95-b048-4152-a6d9-21173f865a81.png"> | <img width="175" alt="Crows Foot One" src="https://user-images.githubusercontent.com/39776671/195888829-05177648-72c6-46c3-8b48-1ee77198be12.png"> |
| `[N]` or `[1..N]`| One or Many | <img width="175" alt="Bachman Many" src="https://user-images.githubusercontent.com/39776671/195888059-49bd8006-efa7-440a-a07f-c1bc6b7627d9.png"> | <img width="175" alt="Chen Many" src="https://user-images.githubusercontent.com/39776671/195888820-7d2622b2-700d-4999-a542-a5e653b34dfc.png"> | <img width="175" alt="Crows Foot Many" src="https://user-images.githubusercontent.com/39776671/195888832-1207d3dd-d5f5-4b93-8864-c757ae13711a.png"> |


