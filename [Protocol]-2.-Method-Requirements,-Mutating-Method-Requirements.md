# protocol

>Method Requirements
- 메서드 요구사항
>Protocols can require specific instance methods and type methods to be implemented by conforming types
- 프로토콜은 타입을 준수한 특정 인스턴스 메서드와 타입 메서드를 요구 할 수 있습니다.

 These methods are written as part of the protocol’s definition in exactly the same way as for normal instance and type methods, but without curly braces or a method body.
 - 이 메서드들은 일반적인 인스턴스 및 타입메서드와 같은 방식으로 정의 되지만 중괄호나 메서드 본문은 없습니다.
 
 Variadic parameters are allowed, subject to the same rules as for normal methods.
 - 일반적인 메서드와 동일한 규칙을 따라서 매개변수를 작성하는 것도 허용이 됩니다.
 
 Default values, however, can’t be specified for method parameters within a protocol’s definition.
- 그러나 프로토콜의 정의 내에서 메서드 매개변수에 기본값을 정의할 수는 없습니다.

As with type property requirements, you always prefix type method requirements with the static keyword when they’re defined in a protocol.
- 타입프로퍼티 유구사항과 마찬가지로 타입 메서드에는 static키워드를 접두어로 붙여줘야 한다. 프로토콜의 정의 내에서도.

This is true even though type method requirements are prefixed with the class or static keyword when implemented by a class:
- 클래스에 의해서 타입메서드가 구현될 때 static키워드와 class키워드가 붙는 것도 마찬가지 입니다.
```swift
protocol SomeProtocol {
    static func someTypeMethod()
}
```
The following example defines a protocol with a single instance method requirement:
- 다음 예제에서는 단일 인스턴스 메서드 요구사항이 있는 프로토콜을 정의합니다.

```swift
protocol RandomNumberGenerator {
    func random() -> Double
}
```

This protocol, RandomNumberGenerator, requires any conforming type to have an instance method called random, which returns a Double value whenever it’s called.
- 이 RandomNumberGenerator 프로토콜을 준수하는 타입은 random()이라는 메서드를 항상 갖고 있어야 합니다.

Although it’s not specified as part of the protocol, it’s assumed that this value will be a number from 0.0 up to (but not including) 1.0.
- 프로토콜의 일부로 저장되지는 않았지만 이값은 0.0에서 1.0까지의 숫자로 가정합니다.(포함하지 않음)

The RandomNumberGenerator protocol doesn’t make any assumptions about how each random number will be generated—it simply requires the generator to provide a standard way to generate a new random number.
- RandomNumberGenerator프로토콜은 랜덤넘버가 만들어지는 방식에 대해서는 어떠한 가정도 하지 않습니다. 단지 새로운 랜덤 넘버를 생성하는 표준방법만 제공하면 됩니다.

Here’s an implementation of a class that adopts and conforms to the RandomNumberGenerator protocol.
- RandomNumberGenerator프로토콜은 아래의 클래스에서 채택되어졌습니다.

This class implements a pseudorandom number generator algorithm known as a linear congruential generator:
- 이 클래스는 선형합동 생성기로 알려진 의사난수(擬似亂數) 생성기 알고리즘을 구현하고 있습니다. 
```swift
class LinearCongruentialGenerator: RandomNumberGenerator {
    var lastRandom = 42.0
    let m = 139968.0
    let a = 3877.0
    let c = 29573.0
    func random() -> Double {
        lastRandom = ((lastRandom * a + c)
            .truncatingRemainder(dividingBy:m))
        return lastRandom / m
    }
}
let generator = LinearCongruentialGenerator()
print("Here's a random number: \(generator.random())")
// Prints "Here's a random number: 0.3746499199817101"
print("And another one: \(generator.random())")
// Prints "And another one: 0.729023776863283"
```
### Mutating Method Requirements
- mutating메서드 요구사항

It’s sometimes necessary for a method to modify (or mutate) the instance it belongs to.
- 가끔 메서드가 속한 인스턴스를 수정(또는 변경)해야 하는 경우가 있습니다.

For instance methods on value types (that is, structures and enumerations) you place the mutating keyword before a method’s func keyword to indicate that the method is allowed to modify the instance it belongs to and any properties of that instance.
- 값타입의 인스턴스 메서드의 경우(즉 구조체나 열거형) 메서드 선언시 mutating키워드를 붙여 줘서 이 메서드가 인스턴스의 프로퍼티에 속한 인스터스를 수정할 수 있음을 나타내 주어야합니다.

This process is described in Modifying Value Types from Within Instance Methods.
- 이 프로세스는 인스턴스 메서드 내에서 값타입의 수정을 설명하고 있습니다.

If you define a protocol instance method requirement that’s intended to mutate instances of any type that adopts the protocol, mark the method with the mutating keyword as part of the protocol’s definition.
- 프로토콜을 채택하는 모든 유형의 인스턴스를 변환하기 위한 프로토콜 인스턴스 메서드 요구 사항을 정의하는 경우 프로토콜 정의의 일부분으로 mutating키워드를 사용하여 메서드를 표시하십시오.

This enables structures and enumerations to adopt the protocol and satisfy that method requirement.
- 이를 통해 구조체와 열거형이 프로토콜을 채택하고 메서드 요구사항을 충족할 수 있습니다.

NOTE

If you mark a protocol instance method requirement as mutating, you don’t need to write the mutating keyword when writing an implementation of that method for a class.
- 프로토콜 인스턴스 메서드 요구사항을 mutating으로 표시하면 클래스에 대해 해당 메서드의 구현을 작성 할 때 mutating키워드를 작성할 필요가 없습니다.

The mutating keyword is only used by structures and enumerations.
- mutating키워드는 구조체와 열거형에서만 사용합니다.

The example below defines a protocol called Togglable, which defines a single instance method requirement called toggle.
- 아래의 예제는 toggle이라는 인스턴스 메서드를 정의하고 있는 Togglable이라는 프로토콜을 정의합니다. 

As its name suggests, the toggle() method is intended to toggle or invert the state of any conforming type, typically by modifying a property of that type.
- 이름에서 알 수 있듯이 toggle()메서드는 해당 타입의 프로퍼티를 수정하여 해당 타입의 상태를 전환하거나 반전시키기 위한 것입니다. 

The toggle() method is marked with the mutating keyword as part of the Togglable protocol definition, to indicate that the method is expected to mutate the state of a conforming instance when it’s called:
- toggle()메서드는 Togglable프로토콜의 한 부분으로 mutating키워드를 붙여서 정의합니다. 이 메서드가 호출될때 인스턴스의 상태를 변경할 것이 예상됨을 보여주기 위함입니다.

```swift
protocol Togglable {
    mutating func toggle()
}
```

If you implement the Togglable protocol for a structure or enumeration, that structure or enumeration can conform to the protocol by providing an implementation of the toggle() method that’s also marked as mutating.
- 구조체나 열거형에서 Togglable프로토콜을 채택하는 경우 해당 구조체나 열거형은 mutating키워드가 붙어있는 toggle()메서드의 구현을 제공하여 프로토콜에 적합하다.

The example below defines an enumeration called OnOffSwitch. This enumeration toggles between two states, indicated by the enumeration cases on and off.
- 아래 예제에서는 OnOffSwitch 열거형을 정의하고 있습니다. 이 열거형 케이스로 선언된 두가지 상태를 전환합니다.

The enumeration’s toggle implementation is marked as mutating, to match the Togglable protocol’s requirements:
- 열거형의 toggle구현은 Togglable 프로토콜의 요구사항인 mutating과 일치하도록 표시 됩니다. 

```swift
enum OnOffSwitch: Togglable {
    case off, on
    mutating func toggle() {
        switch self {
        case .off:
            self = .on
        case .on:
            self = .off
        }
    }
}
var lightSwitch = OnOffSwitch.off
lightSwitch.toggle()
// lightSwitch is now equal to .on
```