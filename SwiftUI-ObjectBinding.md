```swift
@propertyDelegate public struct ObjectBinding<BindableObjectType> : DynamicViewProperty where BindableObjectType : BindableObject {
  
    @dynamicMemberLookup public struct Wrapper { }

    public var value: BindableObjectType

    public init(initialValue: BindableObjectType)
}
```

- 자동적으로 `BindableObject` 를 subscribe하는 `DynamicViewProperty` 입니다.
- `BindableObject` 의 `didChange` 가 이벤트를 방출할 때 `View` 를 무효화합니다.
- `ObjectBinding.Wrapper` 는 `@dynamicMemberLookup` 를 이용하여 `BindableObject` 의 속성에 `Binding` 을 생성할 수 있게 합니다.

![image-20190621194821321](./image/ObjectBinding.png)

https://developer.apple.com/documentation/swiftui/objectbinding