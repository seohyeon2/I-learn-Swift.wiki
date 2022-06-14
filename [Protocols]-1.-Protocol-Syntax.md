# Protocols

>A protocol defines a blueprint of methods, properties, and other requirements that suit a particular task or piece of functionality. 

프로토콜은 메서드, 프로퍼티, 그리고 특정 작업이나 기능의 부분이 적합한 다른 요구사항의 청사진을 정의합니다.

>The protocol can then be adopted by a class, structure, or enumeration to provide an actual implementation of those requirements. 

프로토콜은 요구사항의 구현을 제공하기 위해 클래스, 구조체, 또는 열거형에 의해 채택될 수 있습니다.

>Any type that satisfies the requirements of a protocol is said to conform to that protocol.

프로토콜의 요구사항에 충족하는 모든 타입은 프로토콜에 준수 (conform) 한다고 합니다.

>In addition to specifying requirements that conforming types must implement, you can extend a protocol to implement some of these requirements or to implement additional functionality that conforming types can take advantage of.

준수하는 타입의 요구사항을 명시하는 것 외에도, 요구사항의 일부를 구현 하거나 준수하는 타입에 추가 기능을 구현하기 위해 프로토콜을 확장할 수 있습니다.

## Protocol Syntax

> You define protocols in a very similar way to classes, structures, and enumerations:

클래스, 구조체, 그리고 열거형과 유사한 방법으로 프로토콜을 정의합니다:

```swift
protocol SomeProtocol {
    // protocol definition goes here
}
```

>Custom types state that they adopt a particular protocol by placing the protocol’s name after the type’s name, separated by a colon, as part of their definition. 

사용자 정의 타입은 콜론으로 구분된 타입의 이름 뒤에 특정 프로토콜의 이름을 위치시켜 정의의 부분으로 특정 프로토콜을 채택합니다.

>Multiple protocols can be listed, and are separated by commas:

여러 프로토콜을 나열할 수 있으며 쉼표로 구분됩니다.

```swift
struct SomeStructure: FirstProtocol, AnotherProtocol {
    // structure definition goes here
}
````

>If a class has a superclass, list the superclass name before any protocols it adopts, followed by a comma:

만약 클래스가 상위 클래스를 가졌다면, 콤마로 구분하여 채택한 모든 프로토콜 전에 상위 클래스 이름을 위치 시킵니다.

```swift
class SomeClass: SomeSuperclass, FirstProtocol, AnotherProtocol {
    // class definition goes here
}
```

## Property Requirements
>A protocol can require any conforming type to provide an instance property or type property with a particular name and type. 

프로퍼티는 특정 이름과 타입을 가진 인스턴스 프로퍼티 또는 타입 프로퍼티를 제공하기 위해 모든 준수하는 타입을 요구할 수 있습니다. 

>The protocol doesn’t specify whether the property should be a stored property or a computed property—it only specifies the required property name and type. 

프로토콜은 요구된 프로퍼티 이름과 타입만 지정하고 프로퍼티가 저장된 프로퍼티 또는 계산된 프로퍼티 인지에 대한 것은 지정하지 않습니다.

>The protocol also specifies whether each property must be gettable or gettable and settable.

프로토콜은 각 프로퍼티가 gettable 인지 gettable과 settable 인지도 지정해줘야 합니다.

>If a protocol requires a property to be gettable and settable, that property requirement can’t be fulfilled by a constant stored property or a read-only computed property. 

만약 프로토콜이 gettable과 settable인 프로퍼티를 요구할 경우, 프로퍼티 요구사항은 저장된 프로퍼티 상수 또는 읽기전용 계산된 프로퍼티는 충족할 수 없습니다. 

>If the protocol only requires a property to be gettable, the requirement can be satisfied by any kind of property, and it’s valid for the property to be also settable if this is useful for your own code.

만약 프로토콜이 gettable인 프로퍼티만 요구할 경우, 이 요구사항은 모든 종류의 프로퍼티에 충족될 수 있고 이것이 유용한 경우 settable 또한 프로퍼티에 대해 유효합니다. -> get인 경우 구현부서 set도 쓸 수 있고, get set인 경우는 둘다 써줘야함

>Property requirements are always declared as variable properties, prefixed with the var keyword. 

프로퍼티 요구사항은 항상 var 키워드와 함께 변수 프로퍼티로 선언됩니다.

>Gettable and settable properties are indicated by writing { get set } after their type declaration, and gettable properties are indicated by writing { get }.

gettable과 settable 프로퍼티는 타입 선언 뒤에 { get set } 으로 작성하여 나타내고 gettable 프로퍼티는 { get } 으로 작성하여 나타냅니다.

```swift
protocol SomeProtocol {
    var mustBeSettable: Int { get set }
    var doesNotNeedToBeSettable: Int { get }
}
````

>Always prefix type property requirements with the static keyword when you define them in a protocol. 

항상 프로토콜에서 정의할 때 static 키워드를 타입 프로퍼티 요구사항에 접두사로 둡니다.


>This rule pertains even though type property requirements can be prefixed with the class or static keyword when implemented by a class:

이 규칙은 타입 프로퍼티 요구사항은 클래스에 의해 구현될 때 class 또는 static 키워드를 붙일 수 있는 경우에도 적용됩니다.

```swift
protocol AnotherProtocol {
    static var someTypeProperty: Int { get set }
}
````

>Here’s an example of a protocol with a single instance property requirement:

다음은 단일 인스턴스 프로퍼티 요구사항을 가지는 프로토콜의 예입니다:

```swift
protocol FullyNamed {
    var fullName: String { get }
}
```

>The FullyNamed protocol requires a conforming type to provide a fully qualified name. 

fullyNamed 프로토콜은 완벽한 이름을 제공하기 위해 준수하는 타입을 요구합니다.

>The protocol doesn’t specify anything else about the nature of the conforming type—it only specifies that the type must be able to provide a full name for itself. 

이 프로토콜은 다른 준수하는 타입을 지정하지 않으며 타입이 자체에 대한 전체 이름을 제공해야 된다고만 지정합니다.

>The protocol states that any FullyNamed type must have a gettable instance property called fullName, which is of type String.

이 프로토콜은 모든 FullyNamed 타입이 String 타입의 fullName 이라는 gettable 인스턴스 프로퍼티를 가져야 합니다.

>Here’s an example of a simple structure that adopts and conforms to the FullyNamed protocol:

다음은 FullyNamed 프로토콜은 채택하고 준수하는 구조체에 대한 예입니다:

```swift
struct Person: FullyNamed {
    var fullName: String
}

let john = Person(fullName: "John Appleseed")
// john.fullName is "John Appleseed"
```


>This example defines a structure called Person, which represents a specific named person. 

이 예제는 특정 이름을 가진 사람을 나타내는 Person 이라는 구조체를 정의합니다. 

>It states that it adopts the FullyNamed protocol as part of the first line of its definition.

정의의 첫번째 줄의 부분으로 FullyNamed 프로토콜을 채택합니다.

>Each instance of Person has a single stored property called fullName, which is of type String. 

Person 의 각 인스턴스는 String 타입의 fullName 이라는 단일 저장된 프로퍼티를 가집니다.


>This matches the single requirement of the FullyNamed protocol, and means that Person has correctly conformed to the protocol.(Swift reports an error at compile time if a protocol requirement isn’t fulfilled.)

이것은 FullyNamed 프로토콜의 단일 요구사항과 일치하고 Person 은 프토로콜을 올바르게 준수하고 있다고 얘기합니다 (Swift는 프로토콜 요구사항이 충족되지 않으면 컴파일 시 에러가 발생합니다).

>Here’s a more complex class, which also adopts and conforms to the FullyNamed protocol:

다음은 FullyNamed 프로토콜은 채택하고 준수하는 더 복잡한 클래스입니다:

```swift
class Starship: FullyNamed {
    var prefix: String?
    var name: String
    init(name: String, prefix: String? = nil) {
        self.name = name
        self.prefix = prefix
    }
    var fullName: String {
        return (prefix != nil ? prefix! + " " : "") + name
    }
}
var ncc1701 = Starship(name: "Enterprise", prefix: nil)
// ncc1701.fullName is "USS Enterprise"
// ncc1701.fullName is "Enterprise"
```
> This class implements the fullName property requirement as a computed read-only property for a starship. 

이 클래스는 스타십에 대해 계산된 읽기전용 프로퍼티로 fullName 프로퍼티 요구사항을 구현합니다.

>Each Starship class instance stores a mandatory name and an optional prefix.

각 Starship 클래스 인스턴스는 필수로 name 과 옵셔널 prefix 를 저장합니다. 

>The fullName property uses the prefix value if it exists, and prepends it to the beginning of name to create a full name for the starship.

fullName 프로퍼티는 prefix 값이 존재하면 사용하고 스타십에 대한 전체 이름을 생성하기 위해 name 의 앞에 추가합니다.