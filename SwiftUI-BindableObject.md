```swift
public protocol BindableObject : AnyObject, DynamicViewProperty, Identifiable {
    /// A type that publishes an event when the object has changed.
    associatedtype PublisherType : Publisher where Self.PublisherType.Failure == Never

    /// An instance that publishes an event when the object has changed.
    ///
    /// A `View`'s subhierarchy is forcibly invalidated whenever
    /// the `didChange` of its `model` publishes an event.
    var didChange: Self.PublisherType { get }
}
```

- `View` 의 모델 역할을 하는 객체입니다.
- `didChange` 속성은 object에 변화가 있을 때, 이벤트를 방출합니다.
  - `View` 의 하위계층구조는 model(`BindableObject`)의 `didChange` 가 이벤트를 방출할때마다 강제적으로 무효화됩니다.

https://developer.apple.com/documentation/swiftui/bindableobject