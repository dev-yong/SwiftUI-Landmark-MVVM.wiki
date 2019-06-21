```swift
/// A type of object that serves notifies the framework when changed.
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
public protocol BindableObject : AnyObject, DynamicViewProperty, Identifiable, _BindableObjectViewProperty {

    /// A type that publishes an event when the object has changed.
    associatedtype PublisherType : Publisher where Self.PublisherType.Failure == Never

    /// An instance that publishes an event when the object has changed.
    ///
    /// A `View`'s subhierarchy is forcibly invalidated whenever
    /// the `didChange` of its `model` publishes an event.
    var didChange: Self.PublisherType { get }
}
```

https://developer.apple.com/documentation/swiftui/bindableobject
