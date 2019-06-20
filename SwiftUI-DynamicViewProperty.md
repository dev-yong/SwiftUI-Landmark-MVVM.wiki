- `View` 는 `body` 를 계산하기 전에 이러한 property에 유효한 값을 제공합니다.

- `DynamicViewProperty` 프로토콜을 준수하는 것으로는 `State`, `ObjectBinding`, `EnvironmentObject` 등이 있습니다.

```swift
public protocol DynamicViewProperty {

    /// Called immediately before the view's body() function is
    /// executed, after updating the values of any link variables
    /// stored in `self`.
    mutating func update()
}
```

https://developer.apple.com/documentation/swiftui/dynamicviewproperty