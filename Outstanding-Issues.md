# Empty Lines

## Variable Declaration Statements

Consider the following statements:

```
Integer a = 1
;

Integer b = 2;
```

Ideally this should be formatted as:

```
Integer a = 1;

Integer b = 2;
```

Howver, the Apex compiler does not calculate the location for `VariableDeclStmnt` so there is no way for us to know when the first statement actually ends. The best we can do is find the last location for a child node of a statement and see if it's followed by an empty line in the original code; and if it is, we'll add an empty line in the formatted code. However, the last child node is `1`, not the `;` so the formatted code won't include an empty line:

```
Integer a = 1;
Integer b = 2;
```