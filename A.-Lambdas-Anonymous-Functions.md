Here is an example of a lambda that takes no arguments and returns a value

Since the parser won't know how many arguments the lambda has until runtime, they are required to be called with parenthesis
```
return1 = || {
    return 1
}
put return1()
// 1
```

arguments are put between the two |s
```
add = |a b|{
    return a + b
}
put add(1 1)
// 2
```

Object fields can be lambdas, meaning you can make pseudoclasses like this

```
fooconstructor {
   foo = object
   foo:val = 0
   foo:increment = |self|{
      self:val = self:val + 1
   }
   return foo
}


instance_of_foo = fooconstructor
instance_of_foo:increment(instance_of_foo)
put instance_of_foo:val
/// 1
```





before the haskell ppl come, no, this isn't technically a lambda, i also don't care