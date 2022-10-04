> ⚠️ Multi-notation support is still an experimental feature!


Supported Notations:
- [Default](#default)
- [Bachman](#bachman)
- [Crow's Foot](#crows-foot)
- [Chen](#chen)
- [UML](#uml)

The notation can be changed in the header of `.erd` files:

```java
erdiagram Example

// options can be in any order
generate=off   
notation=default

// elements ...
```

> The `default` option is used if the notation is not specified.


## Default

Option: `default`

The `default` option is currently the only notation that is supported for generating SQL code (`generate=sql`). Valid relationships for code generation are *One* `1` or *Many* `N` relationships.



| Syntax | Description  | Diagram |
| ------ | ------------ | ------- |
| `A` or `A[]`  | None | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/default-none.png" width="300" height="100"> |
| `A[1]`  | One |<img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/default-one.png" width="400" height="100">|
| `A[N]` | Many | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/default-many.png" width="400" height="100"> |
| `A["abc"]`   | Custom | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/default-custom.png" width="400" height="100"> |
| `A[min,max]`  | Between `min` and `max` | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/minmax-1.png" width="400" height="100"> |
| `A[min,*]`  | Between `min` and no bound | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/minmax-2.png" width="400" height="100">|


## Bachman


| Syntax | Description  | Diagram |
| ------ | ------------ | ------- |
| `A[0]`  | Zero or One (0..1) | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/bachman-zero.png" width="350" height="100"> |
| `A[0+]`  | Zero or More (0..N) |<img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/bachman-zero-plus.png" width="350" height="100">|
| `A[1]` | One and only One (1..1)| <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/bachman-one.png" width="350" height="100"> |
| `A[1+]`   | One or More (1..N) | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/bachman-one-plus.png" width="350" height="100"> |


## Crow's Foot

| Syntax | Description  | Diagram |
| ------ | ------------ | ------- |
| `A[?]`  | Zero or One | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/crows-zero-or-one.png" width="250" height="100"> |
| `A[0+]`  | Zero or More |<img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/crows-zero-or-more.png" width="250" height="100">|
| `A[1]` | One and only One | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/crows-one-or-one.png" width="250" height="100"> |
| `A[1+]`   | One or More | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/crows-one-or-more.png" width="250" height="100"> |

## Chen

| Syntax | Description  | Diagram |
| ------ | ------------ | ------- |
| `A[1]`  | One | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/chen-one.png" width="350" height="100"> |
| `A[N]`  | Many | <img src="https://raw.githubusercontent.com/borkdominik/bigER/main/docs/img/chen-many.png" width="350" height="100">|



## UML

**⚠️ TODO**

