A variable can also be an array, behaving very similar to arrays in other languages
```
arrayvariable = array
arrayvariable[0] = 1
put arrayvariable[0]
```
will return 1

to add a value to the end of an array, do this
```
v = array
v[len v] = 1
```

if a index is assigned to beyond the current length of the array, the gap will be filled with nulls
```
v[0] = "foo"
v[2] = "bar"

put v
// ["foo,null,"bar"]
```


 