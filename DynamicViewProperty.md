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

### State

```swift
/// A linked View property that instantiates a persistent state
/// value of type `Value`, allowing the view to read and update its
/// value.
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
@propertyDelegate public struct State<Value> : DynamicViewProperty, BindingConvertible {

    /// Initialize with the provided initial value.
    public init(initialValue value: Value)

    /// The current state value.
    public var value: Value { get nonmutating set }

    /// Returns a binding referencing the state value.
    public var binding: Binding<Value> { get }

    /// Produces the binding referencing this state value
    public var delegateValue: Binding<Value> { get }

    /// Produces the binding referencing this state value
    /// TODO: old name for storageValue, to be removed
    public var storageValue: Binding<Value> { get }
}
```

### ObjectBinding

```swift
/// A dynamic view property that subscribes to a `BindableObject` automatically invalidating the view
/// when it changes.
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
@propertyDelegate public struct ObjectBinding<BindableObjectType> : DynamicViewProperty where BindableObjectType : BindableObject {

    /// A wrapper of the underlying `BindableObject` that can create `Binding`s to its properties
    /// using dynamic member lookup.
    @dynamicMemberLookup public struct Wrapper {

        /// Creates a `Binding` to a value semantic property of a reference type.
        ///
        /// If `Value` is not value semantic, the updating behavior for any views
        /// that make use of the resulting `Binding` is unspecified.
        public subscript<Subject>(dynamicMember keyPath: ReferenceWritableKeyPath<BindableObjectType, Subject>) -> Binding<Subject> { get }
    }

    public var value: BindableObjectType

    public init(initialValue: BindableObjectType)

    public var delegateValue: ObjectBinding<BindableObjectType>.Wrapper { get }

    public var storageValue: ObjectBinding<BindableObjectType>.Wrapper { get }
}
```

### EnvironmentObject

```swift
/// A linked View property that reads a `BindableObject` supplied by an ancestor
/// view that will automatically invalidate its view when the object changes.
///
/// - Precondition: A model must be provided on an ancestor view by calling
///     `store(model:)`.
@available(iOS 13.0, OSX 10.15, tvOS 13.0, watchOS 6.0, *)
@propertyDelegate @dynamicMemberLookup public struct EnvironmentObject<BindableObjectType> : DynamicViewProperty where BindableObjectType : BindableObject {

    /// The current model supplied by an ancestor view.
    @inlinable public var value: BindableObjectType { get }

    public var delegateValue: ObjectBinding<BindableObjectType>.Wrapper { get }

    public var storageValue: ObjectBinding<BindableObjectType>.Wrapper { get }

    public init()

    /// Creates a new `Binding` focused on `Subject` using a key path.
    public subscript<Subject>(dynamicMember keyPath: ReferenceWritableKeyPath<BindableObjectType, Subject>) -> Binding<Subject> { get }
}
```