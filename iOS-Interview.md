### How values are captured in a closure

So values copied when captured using a capture list, while they’re not copied when referenced directly — for example when accessed as properties, or when a local variable is captured within the same scope as it was defined in.

```
func test() {
  var x = 10
  let block = {
    print("x = \(x)")
  }
  x = 11
  block() // <-- what will be the output?
}

test()
```

