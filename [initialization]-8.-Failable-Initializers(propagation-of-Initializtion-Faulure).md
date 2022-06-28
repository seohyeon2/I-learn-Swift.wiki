# Propagation of Initialization Failure
- 초기화 실패 전파?

>A failable initializer of a class, structure, or enumeration can delegate across to another failable initializer from the same class, structure, or enumeration.
- 클래스, 구조체 또는 열거형의 실패가능한 이니셜라이저는 동일한 클래스, 구조체 또는 열거형의 다른 실패 가능한 이니셜라이저에 위임할 수 있습니다.

>Similarly, a subclass failable initializer can delegate up to a superclass failable initializer.
- 유사하게, 하위 클래스 실패 가능 이니셜라이저는 슈퍼클래스 실패 가능 이니셜라이저까지 위임할 수 있습니다.

>In either case, if you delegate to another initializer that causes initialization to fail, the entire initialization process fails immediately, and no further initialization code is executed.
- 두 캐이스 모두 초기화를 실패하게 하는 다른 이니셜라이저에 위임하면 전체 초기화 프로세스가 즉시 실패하고 더 이상의 초기화 코드가 실행되지 않습니다.

>NOTE
A failable initializer can also delegate to a nonfailable initializer.
- 실패가능 이니셜라이저는 실패할 수 없는 이니셜라이저에 위임할 수도 있습니다. 

>Use this approach if you need to add a potential failure state to an existing initialization process that doesn’t otherwise fail.
- 다른 방법으로는 실패하지 않는 기존 초기화 프로세스에 잠재적인 실패상태를 추가해야 하는 경우 이 접근 방식을 사용합니다.

>The example below defines a subclass of Product called CartItem.
- 아래 예제에서는 CartItem의 Product를 상속받습니다.
 
>The CartItem class models an item in an online shopping cart.
- CartItem클래스는 온라인 쇼핑 카트의 항목을 모델링 합니다.
 
> CartItem introduces a stored constant property called quantity and ensures that this property always has a value of at least 1:
- CartItem호출된 저장 상수 프로퍼티를 도입하고 quantity프로퍼티가 항상 최소한 1 보다 

```swift
class Product {
    let name: String
    init?(name: String) {
        if name.isEmpty { return nil }
        self.name = name
    }
}

class CartItem: Product {
    let quantity: Int
    init?(name: String, quantity: Int) {
        if quantity < 1 { return nil }
        self.quantity = quantity
        super.init(name: name)
    }
}
```

>The failable initializer for CartItem starts by validating that it has received a quantity value of 1 or more.
- CartItem의 실패 가능한 이니셜라이저는 수량 값이 1 이상인지 확인하는 것으로 시작합니다.
 
> If the quantity is invalid, the entire initialization process fails immediately and no further initialization code is executed.
-  수량이 올바르지 않으면 전체 초기화 프로세스가 즉시 실패하고 추가 초기화 코드가 실행되지 않습니다.
  
>Likewise, the failable initializer for Product checks the name value, and the initializer process fails immediately if name is the empty string.
- 마찬가지로 제품의 실패 가능한 이니셜라이저는 이름 값을 확인하고 name이 빈 문자열이면 이니셜라이저 프로세스가 즉시 실패합니다.

>If you create a CartItem instance with a nonempty name and a quantity of 1 or more, initialization succeeds:
- 이름이 비어 있지 않고 수량이 1 이상인 CartItem 인스턴스를 생성하면 초기화에 성공합니다.

```swift=
if let twoSocks = CartItem(name: "sock", quantity: 2) {
    print("Item: \(twoSocks.name), quantity: \(twoSocks.quantity)")
}
// Prints "Item: sock, quantity: 2"
````

> If you try to create a CartItem instance with a quantity value of 0, the CartItem initializer causes initialization to fail:
- 수량 값이 0인 CartItem 인스턴스를 생성하려고 하면 CartItem Initializer가 초기화에 실패합니다.

```swift
if let zeroShirts = CartItem(name: "shirt", quantity: 0) {
    print("Item: \(zeroShirts.name), quantity: \(zeroShirts.quantity)")
} else {
    print("Unable to initialize zero shirts")
}
// Prints "Unable to initialize zero shirts"
```

> Similarly, if you try to create a CartItem instance with an empty name value, the superclass Product initializer causes initialization to fail:
- 마찬가지로 빈문자열로 CartItem인스턴스를 만들려고 하면 슈퍼클래스 이니셜라이저로 인해 초기화가 실패합니다.

```swift
if let oneUnnamed = CartItem(name: "", quantity: 1) {
    print("Item: \(oneUnnamed.name), quantity: \(oneUnnamed.quantity)")
} else {
    print("Unable to initialize one unnamed product")
}
// Prints "Unable to initialize one unnamed product"
````

## Overriding a Failable Initializer
- 실패가능 이니셜라이저 재정의

You can override a superclass failable initializer in a subclass, just like any other initializer.
- 다른 이니셜라이저와 마찬가지로 서브클래스에서 슈퍼클래스 실패 가능 이니셜라이저를 재정의할 수 있습니다.

Alternatively, you can override a superclass failable initializer with a subclass nonfailable initializer. 
- 서브클래스의 실패불가능 이니셜라이저를 사용해서 슈퍼클래스의 실패가능 이니셜라이저를 재정의 할 수도 있습니다.

This enables you to define a subclass for which initialization can’t fail, even though initialization of the superclass is allowed to fail.
- 이를 통해 슈퍼클래스의 초기화가 실패하더라도 초기화가 실패불가능한 하위 클래스를 정의할 수 있습니다.

>Note that if you override a failable superclass initializer with a nonfailable subclass initializer, the only way to delegate up to the superclass initializer is to force-unwrap the result of the failable superclass initializer.
- 실패 불가능한 서브 클래스 이니셜라이저를 사용하여 실패 가능한 슈퍼 클래스 이니셜라이저를 재정의하는 경우 슈퍼 클래스 이니셜라이저에 델리게이트 업하는 유일한 방법은 실패 가능한 슈퍼 클래스 이니셜라이저의 결과를 강제로 해제하는 것입니다.

>NOTE
You can override a failable initializer with a nonfailable initializer but not the other way around.
-  실패 불가능한 이니셜라이저로 실패가능한 이니셜라이저를 재정의 할 순 있지만 그반대의 경우는 불가능하다.

>The example below defines a class called Document.
- 아래 예제는 Document클래스를 정의합니다.

>This class models a document that can be initialized with a name property that’s either a nonempty string value or nil, but can’t be an empty string:
- 이 Document클래스의 모델은 name 프로퍼티를 초기화 할 수 있다 그것은문자열 값이 있을 수도 있고 없을 수도 있다 하지만 그것은 빈 문자열은 될 수 없다.
- 
```swift
class Document {
    var name: String?
    // this initializer creates a document with a nil name value
    init() {}
    // this initializer creates a document with a nonempty name value
    init?(name: String) {
        if name.isEmpty { return nil }
        self.name = name
    }
}
```

>The next example defines a subclass of Document called AutomaticallyNamedDocument.
- 다음 예제에서는 Document를 상속받은 AutomaticallyNamedDocument클래스를 정의합니다.

>The AutomaticallyNamedDocument subclass overrides both of the designated initializers introduced by Document.
- Automatically Named Document 하위 클래스는 Document에서 도입한 지정된 이니셜라이저를 모두 재정의합니다.
 
>These overrides ensure that an AutomaticallyNamedDocument instance has an initial name value of "[Untitled]" if the instance is initialized without a name, or if an empty string is passed to the init(name:) initializer:
- 이러한 재정의는 인스턴스가 이름 없이 초기화되거나 빈 문자열이 init(name:) Initializer에 전달되는 경우 Automatically Named Document 인스턴스의 초기 이름 값이 "[제목 없음]"이 되도록 합니다

```swift
class AutomaticallyNamedDocument: Document {
    override init() {
        super.init()
        self.name = "[Untitled]"
    }
    override init(name: String) {
        super.init()
        if name.isEmpty {
            self.name = "[Untitled]"
        } else {
            self.name = name
        }
    }
}
```

>The AutomaticallyNamedDocument overrides its superclass’s failable init?(name:) initializer with a nonfailable init(name:) initializer.
- AutomaticallyNamedDocument는 그것의 슈퍼클래스의 실패가능이니셜라이저를 재정의 하고있다 실패 불가능한 이니셜라이저로.
 
> Because AutomaticallyNamedDocument copes with the empty string case in a different way than its superclass, its initializer doesn’t need to fail, and so it provides a nonfailable version of the initializer instead.
- AutomaticallyNamedDocument클래스는 superclass와 다른 방식으로 빈 문자열 대소문자를 처리하므로 이니셜라이저가 실패할 필요가 없으므로 대신 실패하지 않는 버전의 이니셜라이저를 제공합니다.

> You can use forced unwrapping in an initializer to call a failable initializer from the superclass as part of the implementation of a subclass’s nonfailable initializer.
- 이니셜라이저의 강제 언래핑 기능을 사용하여 하위 클래스의 실패 불가능한 이니셜라이저의 구현중 일부로 슈퍼클래스에서 실패 가능한 이니셜라이저를 호출할 수 있습니다.

> For example, the UntitledDocument subclass below is always named "[Untitled]", and it uses the failable init(name:) initializer from its superclass during initialization.
- 예를 들어, 아래의 UntitledDocument 하위 클래스는 항상 "[Untitled]"로 명명되며, 초기화 중에 슈퍼클래스의 실패 가능한 init(name:) 이니셜라이저를 사용합니다.
```swift
class UntitledDocument: Document {
    override init() {
        super.init(name: "[Untitled]")!
    }
}
```
>In this case, if the init(name:) initializer of the superclass were ever called with an empty string as the name, the forced unwrapping operation would result in a runtime error.
- 이 경우 슈퍼클래스의 init(name:)이니셜라이저가 이름으로 빈 문자열을 사용하여 호출된 경우 강제로 래핑 해제 작업을 수행하면 런타임 오류가 발생합니다.
 
> However, because it’s called with a string constant, you can see that the initializer won’t fail, so no runtime error can occur in this case.
- 그러나, 문자열 상수로 호출되기 때문에 초기화가 실패하지 않으므로 이 경우 런타임 오류가 발생하지 않음을 알 수 있습니다.

## The init! Failable Initializer
- 초기화! 실패가능 이니셜라이저.

>You typically define a failable initializer that creates an optional instance of the appropriate type by placing a question mark after the init keyword (init?).
- 일반적으로 init 키워드(init?) 뒤에 물음표를 붙여 적절한 유형의 선택적 인스턴스를 만드는 실패 가능한 이니셜라이저를 정의합니다.
 
>Alternatively, you can define a failable initializer that creates an implicitly unwrapped optional instance of the appropriate type.
- 또는 적절한 유형의 암시적으로 래핑되지 않은 선택적 인스턴스를 생성하는 실패 가능한 이니셜라이저를 정의할 수 있습니다.
 
> Do this by placing an exclamation point after the init keyword (init!) instead of a question mark.
- 물음표 대신 init키워드에 느낌표를 붙이면 됩니다.(init!)

>You can delegate from init? to init! and vice versa, and you can override init? with init! and vice versa.
- init?을 init!으로 위임 할 수 있다 그 반대도 가능하다,너는 재정의 할수 있다 init?을 init!으로 그반대도 가능하고

>You can also delegate from init to init!, although doing so will trigger an assertion if the init! initializer causes initialization to fail.
- 또한 init!에서 init!로 위임할 수 있지만, 그렇게 하면 init! 초기화 실패 시 어설션이 트리거됩니다.

## Required Initializers
- 필수 이니셜라이저

>Write the required modifier before the definition of a class initializer to indicate that every subclass of the class must implement that initializer:
- 클래스 이니셜라이저의 정의 앞에 required수정자를 작성하여 클래스의 모든 하위 클래스가 해당 이니셜라이저를 구현해야 함을 나타냅니다.

```swift
class SomeClass {
    required init() {
        // initializer implementation goes here
    }
}
```

>You must also write the required modifier before every subclass implementation of a required initializer, to indicate that the initializer requirement applies to further subclasses in the chain. 
- 또한 필수 Initializer의 모든 하위 클래스 구현 전에 필요한 수정자를 작성하여 Initializer 요구 사항이 체인의 추가 하위 클래스에 적용됨을 표시해야 합니다.

>You don’t write the override modifier when overriding a required designated initializer:
- 필수 지정 이니셜라이저를 재정의 할 때는 override키워드를 쓰지 않습니다.

```swift
class SomeSubclass: SomeClass {
    required init() {
        // subclass implementation of the required initializer goes here
    }
}
````

>NOTE
You don’t have to provide an explicit implementation of a required initializer if you can satisfy the requirement with an inherited initializer.
- 상속된 이니셜라이저로 요구 사항을 충족할 수 있는 경우 필수 이니셜라저의 명시적 구현을 제공할 필요가 없습니다.

## Setting a Default Property Value with a Closure or Function
- 클로저 또는 함수로 기본 프로퍼티 값 설정하기

>If a stored property’s default value requires some customization or setup, you can use a closure or global function to provide a customized default value for that property.
- 저장프로퍼티 기본값에 사용자 지정 또는 설정이 필요한 경우 클로저 또는 전역 함수를 사용하여 해당 프로퍼티에 대한 사용자 지정 기본값을 제공할 수 있습니다.

> Whenever a new instance of the type that the property belongs to is initialized, the closure or function is called, and its return value is assigned as the property’s default value.
- 프로퍼티가 속한 형식의 새 인스턴스가 초기화될 때마다 클로저 또는 함수가 호출되고 반환 값이 프로퍼티의 기본값으로 할당됩니다.

>These kinds of closures or functions typically create a temporary value of the same type as the property, tailor that value to represent the desired initial state, and then return that temporary value to be used as the property’s default value.
- 이러한 종류의 클로저 또는 함수는 일반적으로 프로퍼티와 동일한 유형의 임시값을 만들고 원하는 초기 상태를 나타내도록 해당 값을 조정한 다음 프로퍼티의 기본값으로 사용할 임시 값을 반환합니다.

>Here’s a skeleton outline of how a closure can be used to provide a default property value:
- 다음은 클로저를 사용하여 기본 프로퍼티 값을 제공하는 방법에 대한 기본 개요입니다.
```swift
class SomeClass {
    let someProperty: SomeType = {
        // create a default value for someProperty inside this closure
        // someValue must be of the same type as SomeType
        return someValue
    }()
}
````

>Note that the closure’s end curly brace is followed by an empty pair of parentheses. This tells Swift to execute the closure immediately.
- 클로저의 끝 중괄호 뒤에는 한 쌍의 빈 괄호가 옵니다. 이것은 스위프트에게 클로저를 즉시 실행하도록 지시합니다.
 
> If you omit these parentheses, you are trying to assign the closure itself to the property, and not the return value of the closure.
- 이 괄호를 생략하면 클로저의 반환값이 아니라 속성에 클로저 자체를 할당하려고 하는 것입니다.

>NOTE
If you use a closure to initialize a property, remember that the rest of the instance hasn’t yet been initialized at the point that the closure is executed.
- 클로저를 사용하여 프로퍼티를 초기화하는 경우 클로저가 실행되는 시점에서 인스턴스의 나머지 부분이 아직 초기화되지 않았음을 기억하십시오.

>This means that you can’t access any other property values from within your closure, even if those properties have default values.
- 즉, 해당 프로퍼티에 기본값이 있더라도 클로저 내에서 다른 속성 값에 엑세스할 수 없습니다.

You also can’t use the implicit self property, or call any of the instance’s methods.
- 또한 암시적 self속성을 사용하거나 인스턴스의 메서드를 호출할 수 없습니다.

The example below defines a structure called Chessboard, which models a board for the game of chess. Chess is played on an 8 x 8 board, with alternating black and white squares.
- 아래 예제는 체스 게임용 보드를 모델링하는 Chessboard라는 구조체를 정의합니다. 체스는 8 x 8 판에 검은색과 흰색의 정사각형이 번갈아 가며 진행됩니다.

<img src = "https://i.imgur.com/eu8NNnE.png" width = 300>

>To represent this game board, the Chessboard structure has a single property called boardColors, which is an array of 64 Bool values.
- 이 게임보드를 표현하기 위해 체스보드 구조에는 64개의 Bool 값의 배열인 boardColors라는 단일 속성이 있습니다.

>A value of true in the array represents a black square and a value of false represents a white square.
- 배열에서 true 값은 검은색 정사각형을 나타내고 false 값은 흰색 정사각형을 나타냅니다.

>The first item in the array represents the top left square on the board and the last item in the array represents the bottom right square on the board.
- 배열의 첫 번째 항목은 보드의 왼쪽 상단 사각형을 나타내고 배열의 마지막 항목은 보드의 오른쪽 하단 사각형을 나타냅니다.

>The boardColors array is initialized with a closure to set up its color values:
- 배열은 boardColors색상 값을 설정하기 위해 클로저로 초기화 됩니다.

```swift
struct Chessboard {
    let boardColors: [Bool] = {
        var temporaryBoard: [Bool] = []
        var isBlack = false
        for i in 1...8 {
            for j in 1...8 {
                temporaryBoard.append(isBlack)
                isBlack = !isBlack
            }
            isBlack = !isBlack
        }
        return temporaryBoard
    }()
    func squareIsBlackAt(row: Int, column: Int) -> Bool {
        return boardColors[(row * 8) + column]
    }
}
```

> Whenever a new Chessboard instance is created, the closure is executed, and the default value of boardColors is calculated and returned.
- 새 Chessboard 인스턴스가 생성될 때마다 클로저가 실행되고 boardColors의 기본값이 계산되어 반환됩니다.

>The closure in the example above calculates and sets the appropriate color for each square on the board in a temporary array called temporaryBoard, and returns this temporary array as the closure’s return value once its setup is complete.
- 위 예제의 클로저는 임시 보드라고 하는 임시 배열에서 보드의 각 사각형에 대한 적절한 색상을 계산하고 설정하고 설정이 완료되면 이 임시 배열을 클로저의 반환 값으로 반환합니다.
 
>The returned array value is stored in boardColors and can be queried with the squareIsBlackAt(row:column:) utility function:
- 반환된 배열 값은 boardColors에 저장되며 squareIsBlackAt(행:열:) 유틸리티 함수를 사용하여 쿼리할 수 있습니다.
- 
```swift
let board = Chessboard()
print(board.squareIsBlackAt(row: 0, column: 1))
// Prints "true"
print(board.squareIsBlackAt(row: 7, column: 7))
// Prints "false"
```