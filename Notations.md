The notation can be changed by specifying `notation` with a concrete value in the header of an ER model. Currently, the following notations are supported:
- `default`
- `bachman`
- `crowsfoot`
- `chen`
- `minmax`
- `uml`

Example header for an ER model:

```
erdiagram Example
generate=off
notation=default // Specify notation (generate/notation can be in any order)

...
```


