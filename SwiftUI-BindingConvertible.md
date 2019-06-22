```swift
@dynamicMemberLookup public protocol BindingConvertible {
    /// The type of the value represented by the binding.
    associatedtype Value
    /// A binding to the persistent storage of `self`.
    var binding: Binding<Self.Value> { get }
}
```

- 저장된 값에 바인딩을 제공할 수 있는 type입니다.
- `State` 는  `$` prefix 혹은 `.binding` 을 이용하여 `Binding` 로 변환할 수 있습니다.

```swift
@State var showFavoritesOnly = true

Toggle(isOn: $showFavoritesOnly) {
  Text("Favorites only")
}
```

![image-20190621194821321](./image/State.png)

![image-20190621200358203](./image/Binding_Two_Way.png)

https://developer.apple.com/documentation/swiftui/bindingconvertible

