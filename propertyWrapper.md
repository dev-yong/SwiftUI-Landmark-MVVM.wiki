# propertyWrapper

- swift-evolution의 proposal 중 [SE-0258](https://github.com/apple/swift-evolution/blob/master/proposals/0258-property-wrappers.md) 의 내용입니다.

- `propertyWrapper` 와 `propertyDelegate` 는 동일한 것입니다만, `propertyWrapper` 로 개정된다고 합니다. (참고 : https://stackoverflow.com/questions/56510768/difference-between-propertydelegate-and-propertywrapper)

- property wrapper 타입은 wrapper로 사용하는 property에 대한 저장소를 제공합니다.
- `propertyWrapper` 인스턴스는 이름 뒤 괄호 내에 initializer 인수를 제공하여 직접 초기화할 수 있습니다. e.g. `@UserDefault(key: "Landmarks", default: JSONReader().load("Landmark"))`
- `State`, `Binding`, `ObjectBinding`, `EnvironmentObject` 등도 모두 `propertyWrapper` 입니다.

```swift
@propertyWrapper
struct UserDefault<Value: Codable> {
    let key: String
    let `default`: Value
    
    var value: Value {
        get {
            guard let data = UserDefaults.standard.data(forKey: key) else {
                return `default`
            }
            do {
                return try JSONDecoder().decode(Value.self, from: data)
            } catch {
                fatalError(error.localizedDescription)
            }
        }
        set {
            do {
                let data = try JSONEncoder().encode(newValue)
                UserDefaults.standard.set(data, forKey: key)
            } catch {
                fatalError(error.localizedDescription)
            }
        }
    }
}
```

```swift
final class CategoryViewModel: BindableObject {
  	// `landmarks`는 `UserDefault`라는 property wrapper 저장소를 이용하게 됩니다.
    @UserDefault(key: "Landmarks",
                 default: JSONReader().load("Landmark"))
    private var landmarks: [Landmark]  {
        didSet {
            didChange.send(self)
        }
    }
  	...
}
```