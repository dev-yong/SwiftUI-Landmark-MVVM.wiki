### DynamicViewProperty

- `View` 의 외부 property에 연결된 `View` type의 저장된 변수를 나타냅니다.
- 이 변수는 `body()` 가 호출되기 직전에 유효한 값이 주어집니다.
- `DynamicViewProperty` 프로토콜을 준수하는 것으로는 `State`, `ObjectBinding`, `EnvironmentObject` 등이 있습니다.

```swift
/// Represents a stored variable in a `View` type that is
/// "linked" to some external property of the view. These variables
/// will be given valid values immediately before `body()` is called.
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
public protocol DynamicViewProperty {

    /// Called immediately before the view's body() function is
    /// executed, after updating the values of any link variables
    /// stored in `self`.
    mutating func update()
}
```
