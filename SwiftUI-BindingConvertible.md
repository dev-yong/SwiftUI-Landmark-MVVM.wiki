- 저장된 값에 바인딩을 제공할 수 있는 type입니다.

- `$` prefix 혹은 `.binding` 을 이용하여 `Binding` 로 변환할 수 있습니다.

  ```swift
  @State var showFavoritesOnly = true
  
  Toggle(isOn: $showFavoritesOnly) {
    Text("Favorites only")
  }
  ```

```swift
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
@dynamicMemberLookup public protocol BindingConvertible {
    /// The type of the value represented by the binding.
    associatedtype Value
    /// A binding to the persistent storage of `self`.
    var binding: Binding<Self.Value> { get }
    /// Creates a new `Binding` focused on `Subject` using a key path.
    subscript<Subject>(dynamicMember keyPath: WritableKeyPath<Self.Value, Subject>) -> Binding<Subject> { get }
}
```

https://developer.apple.com/documentation/swiftui/bindingconvertible

