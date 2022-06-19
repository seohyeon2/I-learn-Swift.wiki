## Default Initalizers(기본 이니셜라이저)

> `Swift` provides a default initializer for any structure or class that provides default values for all of its properties and doesn’t provide at least one initializer itself

`Swift`는 모든 속성에 대한 기본값을 제공하고 하나 이상의 초기화 자체를 제공하지 않는 모든 구조 또는 클래스에 대한 기본 초기화를 제공 합니다.

> The default initializer simply creates a new instance with all of its properties set to their default values.

기본 이니셜라이저는 모든 속성이 기본값으로 설정된 새 인스턴스를 생성합니다.

> This example defines a class called `ShoppingListItem`, which encapsulates the name, quantity, and purchase state of an item in a shopping list:

아래 코드는 쇼핑 목록에 있는 항목의 이름, 수량 및 구매 상태를 캡슐화하는 `ShoppingListItem`이라는 클래스를 정의 합니다.

```swift
class ShoppingListItem {
    var name: String?
    var quantity = 1
    var purchased = false
}
var item = ShoppingListItem()
```

> Because all properties of the `ShoppingListItem` class have default values, and because it’s a base class with no superclass, 

`ShoppingListItem` 클래스의 모든 속성에는 기본값이 있고 상위 클래스가 없는 기본 클래스이기에

>  ShoppingListItem automatically gains a default initializer implementation that creates a new instance with all of its properties set to their default values.

`ShoppingListItem`은 모든 속성이 기본값으로 설정된 새 인스턴스를 생성하는 기본 이니셜라이저 구현을 자동으로 얻습니다.

> (The `name` property is an optional `String` property, and so it automatically receives a default value of `nil`, even though this value isn’t written in the code.)

(`name`속성은 옵셔널 `String`속성이므로 이 값이 코드에 작성되지 않아도 기본값 `nil`을 자동으로 받습니다.)

>  The example above uses the default initializer for the ShoppingListItem class to create a new instance of the class with initializer syntax

위의 예는 `ShoppingListItem` 클래스의 기본 이니셜라이저를 사용하여 이니셜라이저 구문으로 클래스의 새 인스턴스를 생성 합니다.

>  written as `ShoppingListItem()`, and assigns this new instance to a variable called `item`.

`ShoppingListItem()`으로 작성되고 이 새 인스턴스를 `item`이라는 변수에 할당 합니다.

### Memberwise Initializers for Structure Types(구조체 유형에 대한 멤버별 이니셜라이저)

> Structure types automatically receive a memberwise initializer if they don’t define any of their own custom initializers. 

구조체 유형은 자체 사용자 정의 이니셜라이저를 정의 하지 않으면 자동으로 멤버별 이니셜라이저를 수신 합니다.

> Unlike a default initializer, the structure receives a memberwise initializer even if it has stored properties that don’t have default values.

기본 이니셜라이저와 달리 구조체는 기본값이 없는 저장된 속성이 있어도 멤버별 이니셜라이저를 받습니다.

> The memberwise initializer is a shorthand way to initialize the member properties of new structure instances.

멤버별 이니셜라이저는 새 구조체 인스턴스의 멤버 속성을 초기화하는 약식 방법입니다.

> Initial values for the properties of the new instance can be passed to the memberwise initializer by name.

새 인스턴스의 속성에 대한 초기 값은 이름으로 멤버별 이니셜라이저에 전달할 수 있습니다.

> The example below defines a structure called `Size` with two properties called width and height. 

아래 예제 코드는 너비와 높이라는 두 가지 속성이 있는 `Size`구조체 입니다.

> Both properties are inferred to be of type `Double` by assigning a default value of `0.0`.

두 속성 모두 기본값 `0.0`을 할당하여 `Double`유형으로 유추됩니다.

> The `Size` structure automatically receives an `init(width: height: ) `memberwise initializer, which you can use to initialize a new `Size` instance:

`Size`구조체는 새로운 `Size` 인스턴스를 초기화하는데 사용할 수 있는 `init(width: height: )`멤버별 이니셜라이저를 자동으로 받습니다.

```swift
struct Size {
    var width = 0.0, height = 0.0
}
let twoByTwo = Size(width: 2.0, height: 2.0)
```

> When you call a memberwise initializer, you can omit values for any properties that have default values

멤버별 이니셜라이저를 호출할 떄 기본값이 있는 모든 속성의 값을 생략할 수 있습니다.

> In the example above, the Size structure has a default value for both its height and width properties. 

위의 예제 코드에서 `Size` 구조체는 `height` 및 `width` 속성 모두에 대한 기본값을 갖습니다.

> You can omit either property or both properties, and the initializer uses the default value for anything you omit. For example:

속성 중 하나 또는 두 속성을 모두 생략할 수 있으며 이니셜라이저는 생략된 모든 항목에 대한 기본값을 제공합니다. 예를 들면

```swift
let zeroByTwo = Size(height: 2.0)
print(zeroByTwo.width, zeroByTwo.height)
// Prints "0.0 2.0"

let zeroByZero = Size()
print(zeroByZero.width, zeroByZero.height)
// Prints "0.0 0.0"
```