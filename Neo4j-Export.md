The Neo4j export maps the ER model to a corresponding graph representation, with entities mapped to nodes and relationships to edges. 

TODO

## Examples

*ER Model*

```
erdiagram BasicExample

entity E1 {
    a1: int key
    a2: string
}
entity E2 {
    a3: int key
    a4: double
}
relationship R1 {
    E1[1] -> E2[N] 
}
```

*Neo4j Export*

```sql
// entities
CREATE (E1:E1 {name: "E1", E1_a1: "int", E1_a2: "string"})
CREATE (E2:E2 {name: "E2", E2_a3: "int", E2_a4: "double"})
// relationships
CREATE (E1)-[R1:R1{name: "R1" }]->(E2)
// extends relationships (IS_A)
// constraints
CREATE CONSTRAINT IF NOT EXISTS FOR (x:E1) REQUIRE x.E1_a1 IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (x:E2) REQUIRE x.E2_a3 IS UNIQUE;
```
