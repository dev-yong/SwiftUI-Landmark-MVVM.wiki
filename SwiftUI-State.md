```swift
/// A linked View property that instantiates a persistent state
/// value of type `Value`, allowing the view to read and update its
/// value.
@propertyDelegate public struct State<Value> : DynamicViewProperty, BindingConvertible {
    /// Initialize with the provided initial value.
    public init(initialValue value: Value)
    /// The current state value.
    public var value: Value { get nonmutating set }
    /// Returns a binding referencing the state value.
    public var binding: Binding<Value> { get }
}
```

- `View` 가 값을 읽고 모니터링하는 특정한 type의 영구 값입니다.

- `State` 의 값이 바뀌게 되면, view는 `body` 를 재계산합니다.

- `State` 는 그 자체로 값이 아니기 때문에 `value` 속성으로 값에 접근할 수 있습니다.

```swift
var showFavoriteOnlyState = State(initialValue: false)
showFavoriteOnlyState.value
```

- `State` 는 오직 해당 `View` 내에서만 접근해야하기 때문에 **`private` 으로 선언**하여야합니다.
- `BindingConvertible` 을 따르고 있어 `Binding` 으로 변환할 수 있습니다.
  - `$` prefix 혹은 `binding` 속성을 이용하여 `binding` 을 얻을 수 있습니다.

![image-20190621194821321](./image/State.png)

https://developer.apple.com/documentation/swiftui/state

