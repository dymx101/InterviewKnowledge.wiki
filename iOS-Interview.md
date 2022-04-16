### 1. How values are captured in a closure?

So values copied when captured using a capture list, while they’re not copied when referenced directly — for example when accessed as properties, or when a local variable is captured within the same scope as it was defined in. 
(See: https://www.swiftbysundell.com/articles/swifts-closure-capturing-mechanics/)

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
### 2. Why Equatable can't be referenced directly?
When we try to reference a generic protocol directly — that is, a protocol that has either associated types, or requires the conforming type (which Self refers to) to be known. That’s because an equality check can only be performed between two values that are known to be of the exact same type, since the two arguments passed to it could be of any type conforming to Equatable.
(See: https://www.swiftbysundell.com/questions/referencing-generic-protocols/)

```
// What's wrong with this function?
func valueDidChange(from old: Equatable, to new: Equatable) {
    guard old != new else {
        return
    }
}
// Error: Protocol 'Equatable' can only be used as a generic constraint because it has
Self or associated type requirements.
```
### 3. Associated typed protocol, can't be referenced directly.
Same reason `Question #2` as above.
```
// What's wrong with this code
protocol Loadable {
    associatedtype Target
    func load() -> Target
}

func loadTarget(from loadable: Loadable) {
  let target = loadable.load()
  ...
}
// Error: Protocol 'Loadable' can only be used as a generic constraint because it has Self or associated type requirements
```