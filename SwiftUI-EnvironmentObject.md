```swift
@propertyDelegate @dynamicMemberLookup public struct EnvironmentObject<BindableObjectType> : DynamicViewProperty where BindableObjectType : BindableObject {

    /// The current model supplied by an ancestor view.
    @inlinable public var value: BindableObjectType { get }
    public init()
}
```

- 상위의 `View` 에서 제공하는 `BindableOjbect` 를 사용하여, 해당 `BindableObject` 가 변경될 때마다 현재의 `View` 를 무효화하는 `DynamicViewProperty` 입니다.
- `EnvironmentObject` 는 상위 `View` 에서 `environmentObject(_:)` 를 호출하여 설정해야합니다.

https://developer.apple.com/documentation/swiftui/environmentobject

