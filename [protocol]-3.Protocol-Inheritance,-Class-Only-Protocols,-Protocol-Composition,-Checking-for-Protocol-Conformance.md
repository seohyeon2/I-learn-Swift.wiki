# 2022.06.15 아침스터디

## Protocol Inheritance
프로토콜 상속

>A protocol can inherit one or more other protocols and can add further requirements on top of the requirements it inherits.
- 프로토콜은 하나 이상의 다른 프로토콜을 상속 할 수 있으며 상속된 요구사항에 추가 요구사항을 추가 할 수 있습니다.

>  The syntax for protocol inheritance is similar to the syntax for class inheritance, but with the option to list multiple inherited protocols, separated by commas:
- 프로토콜 상속 구문은 클래스 상속 구문과 비슷하지만 여러 상속 프로토콜을 쉼표로 구분하여 나열하는 옵션이 있습니다.

```swift=
protocol InheritingProtocol: SomeProtocol, AnotherProtocol {
    // protocol definition goes here
}
Here’s an example of a protocol that inherits the TextRepresentable protocol from above:

protocol PrettyTextRepresentable: TextRepresentable {
    var prettyTextualDescription: String { get }
}
```

>This example defines a new protocol, PrettyTextRepresentable, which inherits from TextRepresentable.
- 이 예에서는 TextRepresentable를 상속하는 새 프로토콜 PrettyTextRepresentable을 정의합니다.

>  Anything that adopts PrettyTextRepresentable must satisfy all of the requirements enforced by TextRepresentable, plus the additional requirements enforced by PrettyTextRepresentable.
- TextRepresentable프로토콜을 채택하는 PrettyTextRepresentable은 모든 요구사항과 시행하는 추가요건을 모두 충족해야 합니다. 

> In this example, PrettyTextRepresentable adds a single requirement to provide a gettable property called prettyTextualDescription that returns a String.
- 이 예에서는 문자열을 반환하는 prettyTextualDescription 읽기전용 프로퍼티를 제공하기 위한 단일 요구사항을 추가 합니다.

>The SnakesAndLadders class can be extended to adopt and conform to PrettyTextRepresentable:
- SnakesAndLadders는 아래와 같이 확장되고 PrettyTextRepresentable채택할 수 있습니다.

```swift
extension SnakesAndLadders: PrettyTextRepresentable {
    var prettyTextualDescription: String {
        var output = textualDescription + ":\n"
        for index in 1...finalSquare {
            switch board[index] {
            case let ladder where ladder > 0:
                output += "▲ "
            case let snake where snake < 0:
                output += "▼ "
            default:
                output += "○ "
            }
        }
        return output
    }
}
```

> This extension states that it adopts the PrettyTextRepresentable protocol and provides an implementation of the prettyTextualDescription property for the SnakesAndLadders type.
-  이 확장은 PrettyTextRepresentable프로토콜을 채택하고 SnakesAndLadders 타입의 prettyTextualDescription프로퍼티의 실행을 제공합니다 
  
>    Anything that’s PrettyTextRepresentable must also be TextRepresentable, and so the implementation of prettyTextualDescription starts by accessing the textualDescription property from the TextRepresentable protocol to begin an output string.
>    
PrettyTextRepresentable인 모든 것은 TextRepresentable이어야 하므로 Pretty의 구현TextDescription은 TextRepresentable 프로토콜에서 textDescription 속성에 액세스하여 출력 문자열을 시작하는 것으로 시작합니다.
- PrettyTextRepresentable프로토콜은 TextRepresentable을 준수해야 하므로 문자열의 아웃풋을 시작하기 위해 TextRepresentable프로토콜의 textualDescription프로퍼티는 prettyTextualDescription를 실행한다.
     
>  It appends a colon and a line break, and uses this as the start of its pretty text representation.
 - 콜론과 줄바꿈을 추가하고 이것을 pretty텍스트 표현의 시작으로 사용합니다.
   
> It then iterates through the array of board squares, and appends a geometric shape to represent the contents of each square:
- 그런 다음 정사각형 배열을 반복하고 각 정사각형의 내용을 나타내는 기하하적 모양을 추가 합니다.

>If the square’s value is greater than 0, it’s the base of a ladder, and is represented by ▲.
- 정사각형의 값이 0보다 크면 사다리의 기본(바닥)이 되는 부분이며 ▲로 표현됩니다.
>If the square’s value is less than 0, it’s the head of a snake, and is represented by ▼.
- 정사각형의 값이 0보다 작으면 뱀의 머리이며 ▼로 표시됩니다.
Otherwise, the square’s value is 0, and it’s a “free” square, represented by ○.
- 그렇지 않으면 정사각형의 값은 0이고 ○로 표시되는 "자유?" 정사각형입니다.
The prettyTextualDescription property can now be used to print a pretty text description of any SnakesAndLadders instance:
- 이제 속성을 사용하여 모든 인스턴스 prettyTextualDescription에 대한 예쁜 텍스트 설명을 인쇄 할 수 있습니다.
```swift
print(game.prettyTextualDescription)
// A game of Snakes and Ladders with 25 squares:
// ○ ○ ▲ ○ ○ ▲ ○ ○ ▲ ▲ ○ ○ ○ ▼ ○ ○ ○ ○ ▼ ○ ○ ▼ ○ ▼ ○
```

## Class-Only Protocols
You can limit protocol adoption to class types (and not structures or enumerations) by adding the AnyObject protocol to a protocol’s inheritance list.
- 프로토콜 상속 리스트에 AnyObject프로토콜을 추가하여 프로토콜 채택을 클래스 유타입(클래스 또는 열거형이 아님)으로 제한할 수 있습니다.
```swift
protocol SomeClassOnlyProtocol: AnyObject, SomeInheritedProtocol {
    // class-only protocol definition goes here
}
In the example above, SomeClassOnlyProtocol can only be adopted by class types.
- 위의 예제에서는, SomeClassOnlyProtocol은 클래스타입 에서만 채택할 수 있습니다. 

It’s a compile-time error to write a structure or enumeration definition that tries to adopt SomeClassOnlyProtocol.
이것을 채택하기 위해 구조체나 열거형을 만드는 것은 컴파일 타임 오류입니다.

```
NOTE

Use a class-only protocol when the behavior defined by that protocol’s requirements assumes or requires that a conforming type has reference semantics rather than value semantics. For more about reference and value semantics, see Structures and Enumerations Are Value Types and Classes Are Reference Types.
- 클래스 전용 프로토콜을 사용합니다. 해당 프로토콜의 요구사항에 의애 정의된 동작이 일치하는 유형에 값의미가 아닌 참조 의미가 있다고 가정하거나 요구하는 경우 클래스 전용 프로토콜을 사용합니다. 참조 및 값 의미 체계에 대한 자세한 내용은  Structures and Enumerations Are Value Types와 Classes Are Reference Types부분을 보세요.

## Protocol Composition
- 프로토콜 구성

>It can be useful to require a type to conform to multiple protocols at the same time.
- 동시에 여러 프로토콜을 채택하는 것은 유용할 수 있습니다.

> You can combine multiple protocols into a single requirement with a protocol composition.
- 프로토콜 구성을 사용하여 여러 프로토콜을 단일 요구사항으로 결합할 수 있습니다.
    
> Protocol compositions behave as if you defined a temporary local protocol that has the combined requirements of all protocols in the composition.
- 프로토콜 구성은 모든 프로토콜의 요구사항이 일시적으로 결합된 로컬 프로토콜을 정의한 것처럼 작동합니다.
       
> Protocol compositions don’t define any new protocol types.
- 프로토콜 구성은 새로운 프로토콜을 정의하지 않습니다.

>Protocol compositions have the form SomeProtocol & AnotherProtocol. You can list as many protocols as you need, separating them with ampersands (&). In addition to its list of protocols, a protocol composition can also contain one class type, which you can use to specify a required superclass.
- 프로토콜 구성은 SomeProtocol & AnotherProtocol 이런 모양을 가집니다. 앰퍼센드로 구분하여 필요한 만큼 프로토콜을 나열할 수 있습니다. 프로토콜 목록 외에도 프로토콜 구성은 필수 슈퍼클래스를 지정하는데 사용할 수 있는 하나의 클래스 타입이 포함될 수 있습니다.

>Here’s an example that combines two protocols called Named and Aged into a single protocol composition requirement on a function parameter:
- 이 예제에서는 두개의 프로토콜 Named와 Aged를 하나의 프로토콜 구성으로 합쳐진 함수 파라미터 요구사항이다:
```swift=
protocol Named {
    var name: String { get }
}
protocol Aged {
    var age: Int { get }
}
struct Person: Named, Aged {
    var name: String
    var age: Int
}
func wishHappyBirthday(to celebrator: Named & Aged) {
    print("Happy birthday, \(celebrator.name), you're \(celebrator.age)!")
}
let birthdayPerson = Person(name: "Malcolm", age: 21)
wishHappyBirthday(to: birthdayPerson)
// Prints "Happy birthday, Malcolm, you're 21!"
```

>In this example, the Named protocol has a single requirement for a gettable String property called name.
- 이 예에서 Named프로토콜에는 name 읽기전용 프로퍼티가 단일 요구사항으로 있습니다.

> The Aged protocol has a single requirement for a gettable Int property called age.
- Aged프로토콜도 age 읽기전용 프로퍼티가 단일 요구사항으로 있습니다.  
    
> Both protocols are adopted by a structure called Person.
- 두 프로토콜 모두 Person구조체에 채택되었습니다.

>The example also defines a wishHappyBirthday(to:) function.
- 이 예에서 wishHappyBirthday라는 함수를 정의하고 있습니다

>The type of the celebrator parameter is Named & Aged, which means “any type that conforms to both the Named and Aged protocols.” It doesn’t matter which specific type is passed to the function, as long as it conforms to both of the required protocols.
- celebrator매개변수에 적힌 Named & Aged는 두 프로토콜을 모두 준수하는 유형임을 의미합니다. 필수적인 프로토콜 두가지를 모두 준수하는 한 함수에 전달되는 특정 타입은 중요하지 않습니다.

>The example then creates a new Person instance called birthdayPerson and passes this new instance to the wishHappyBirthday(to:) function.
- 그런 다음 이 예제에서는 Person인스턴스를 birythdayPerson으로 만들어주고 새 인스턴스를 wishHappyBirthday함수에 전달합니다.

>Because Person conforms to both protocols, this call is valid, and the wishHappyBirthday(to:) function can print its birthday greeting.
- Person 구조체는 두개의 프로토콜을 모두 준수하기 때문에 이 호출은 유효하며 함수는 생일 인사말을 프린트할 수 있습니다.

>Here’s an example that combines the Named protocol from the previous example with a Location class:
- Named프로토콜과 다음의 Location클래스와 결한한 예제입니다.
```swift
class Location {
    var latitude: Double
    var longitude: Double
    init(latitude: Double, longitude: Double) {
        self.latitude = latitude
        self.longitude = longitude
    }
}
class City: Location, Named {
    var name: String
    init(name: String, latitude: Double, longitude: Double) {
        self.name = name
        super.init(latitude: latitude, longitude: longitude)
    }
}
func beginConcert(in location: Location & Named) {
    print("Hello, \(location.name)!")
}

let seattle = City(name: "Seattle", latitude: 47.6, longitude: -122.3)
beginConcert(in: seattle)
// Prints "Hello, Seattle!"
```

>The beginConcert(in:) function takes a parameter of type Location & Named, which means “any type that’s a subclass of Location and that conforms to the Named protocol.” In this case, City satisfies both requirements.
- beginConcert함수는 Location & Named타입을 파라미터로 받습니다. 이것은 Location의 서브클래스이면서 Named프로토콜을 채택하고 있다는것을 뜻합니다. 이 케이스에서 City는 두가지 요구사항을 모두 충족합니다.

>Passing birthdayPerson to the beginConcert(in:) function is invalid because Person isn’t a subclass of Location.
- beginConcert함수에 birthdayPerson을 전달하는 것은 유효하지않습니다 Person은 Location의 서브클래스가 아니기 때문입니다.

> Likewise, if you made a subclass of Location that didn’t conform to the Named protocol, calling beginConcert(in:) with an instance of that type is also invalid.
- 마찬가지로, Named 프로토콜을 채택하지 않은 Location서브클래스를 만들어도 beginConcert(in:)함수의 인스턴스로 호출하는 것도 유효하지 않습니다.

## Checking for Protocol Conformance
- 프로토콜 적합성 확인

>You can use the is and as operators described in Type Casting to check for protocol conformance, and to cast to a specific protocol.
- is 및 as 연산자를 사용하여 프로토콜의 적합성을 확인하고 특정 프로토콜로 타입 캐스팅 할 수 있습니다.
 
> Checking for and casting to a protocol follows exactly the same syntax as checking for and casting to a type:
- 프로토콜을 확인 및 캐스팅은 캐스팅과 타입 확인과 정확이 동일한 구문을 따릅니다.:

> The is operator returns true if an instance conforms to a protocol and returns false if it doesn’t.
- 'is'연산자는 인스턴스가 프로토콜을 준수하면 true를 반환 그렇지않다면 false를 반환한다.

>The as? version of the downcast operator returns an optional value of the protocol’s type, and this value is nil if the instance doesn’t conform to that protocol.
- 'as?' 다운캐스팅 연산자는 프로토콜 타입의 옵셔널값을 반환하며 이 값은 nil 즉 인스턴스가 해당 프로토콜을 준수하지 않을 수도 있음을 뜻합니다.

>The as! version of the downcast operator forces the downcast to the protocol type and triggers a runtime error if the downcast doesn’t succeed.
- 'as!' 다운캐스팅 연산자는 프로토콜 타입 다운캐스팅을 강제로 실행하고 다운캐스팅에 실패한다면 런타임 오류가 발생시키는 트리거가 됩니다.

>This example defines a protocol called HasArea, with a single property requirement of a gettable Double property called area:
- 이 예제는 HasArea프로토콜이 area단일 읽기 전용 프로퍼티 요구사항을 준수하고 있음을 정의합니다.
```swift
protocol HasArea {
    var area: Double { get }
}
```
>Here are two classes, Circle and Country, both of which conform to the HasArea protocol:
- 다음은 Circle, Country클래스에서 HasArea프로토콜을 채택하고 요구사항을 준수하고 있음을 보여줍니다.

```swift
class Circle: HasArea {
    let pi = 3.1415927
    var radius: Double
    var area: Double { return pi * radius * radius }
    init(radius: Double) { self.radius = radius }
}
class Country: HasArea {
    var area: Double
    init(area: Double) { self.area = area }
}
```

>The Circle class implements the area property requirement as a computed property, based on a stored radius property.
- Circle클래스는 radius 저장 프로퍼티를 기반으로 area프로퍼티를 계산프로퍼티로 구현합니다.
 
>The Country class implements the area requirement directly as a stored property. Both classes correctly conform to the HasArea protocol.
- Country클래스는 area요구사항을 저장 프로퍼티로 직접 구현합니다. 두가지 클래스 모두 HasArea프로토콜을 올바르게 준수하고 있습니다.

>Here’s a class called Animal, which doesn’t conform to the HasArea protocol:
- 여기의 Animal클래스는 HasArea프로토콜을 준수하지 않는 클래스입니다.
```swift
class Animal {
    var legs: Int
    init(legs: Int) { self.legs = legs }
}
```
>The Circle, Country and Animal classes don’t have a shared base class. Nonetheless, they’re all classes, and so instances of all three types can be used to initialize an array that stores values of type AnyObject:
- Cicle, Country 그리고 Animal 클래스에는 공유되는 베이스 클래스가 없습니다. 그럼에도 불구하고, 모두 클래스이고 세가지 타입의 인스턴스를 모두 사용하여 타입 타입 Anyobject의 값을 저장하는 배열을 초기화 할 수 있습니다.

```swift
let objects: [AnyObject] = [
    Circle(radius: 2.0),
    Country(area: 243_610),
    Animal(legs: 4)
]
```

>The objects array is initialized with an array literal containing a Circle instance with a radius of 2 units; a Country instance initialized with the surface area of the United Kingdom in square kilometers; and an Animal instance with four legs.
- 이 객체는 Circle인스턴스는 반지름값이 2.0으로 초기화 된 배열리터럴을 만들고 Country인스턴스는 영국의 표면적이(제곱킬로미터) 초기화되었고, Animal인스턴스는 다리가 4개로 초기화 되었습니다.

>The objects array can now be iterated, and each object in the array can be checked to see if it conforms to the HasArea protocol:
- 이제 배열을 반복할 수 있습니다. 그리고 배열 안의 각 객체가 HasArea프로토콜을 채택하고 있는지 확인할 수 있습니다.
```swift
for object in objects {
    if let objectWithArea = object as? HasArea {
        print("Area is \(objectWithArea.area)")
    } else {
        print("Something that doesn't have an area")
    }
}
// Area is 12.5663708
// Area is 243610.0
// Something that doesn't have an area
```
>Whenever an object in the array conforms to the HasArea protocol, the optional value returned by the as? operator is unwrapped with optional binding into a constant called objectWithArea.
- 객체가 asArea프로토콜을 준수할 때마다, 연산자가 반환하는 옵셔널값은 as?라는 상수로 옵셔널 바인딩 되어서 래핑되어 집니다.

> The objectWithArea constant is known to be of type HasArea, and so its area property can be accessed and printed in a type-safe way.
- objectWithArea상수는 HasArea타입으로 알려져 있습니다. 그래서 그것의 area프로퍼티는 안전한 방식으로 접근하고 인쇄할 수 있습니다.

> Note that the underlying objects aren’t changed by the casting process. They continue to be a Circle, a Country and an Animal.
- 기본개체는 캐스팅 프로세스에 의해 변경되지 않습니다. 그것들은 계속해서 Circle, Countryu, Animal입니다. 
  
> However, at the point that they’re stored in the objectWithArea constant, they’re only known to be of type HasArea, and so only their area property can be accessed.
- 그러나 objectWithArea 상수에 저장되어지는 시점에서는 HasArea타입으로만 알려져 있으므로 해당 area속성에만 엑세스할 수 있습니다.
