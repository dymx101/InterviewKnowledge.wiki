```
// What's wrong with this code
protocol ProviderDelegate: AnyObject {
  func didSomething()
}

protocol Provider {
  var delegate: ProviderDelegate? { get set }
}

class ProviderImp: Provider {
  weak var delegate: ProviderDelegate?
}

class Component {
  let provider: Provider = ProviderImp()
}

class Interactor: ProviderDelegate {
  func didSomething() {

  }
}

class Builder {
  func build() {
    let component = Component()
    let interactor = Interactor()
    component.provider.delegate = interactor
  }
}
```