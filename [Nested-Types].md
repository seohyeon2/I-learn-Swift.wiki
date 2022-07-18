# Nested Types

>Enumerations are often created to support a specific class or structure’s functionality. 

열거형은 보통 특정한 클래스나 구조체의 기능을 지원하기 위해 생성됩니다.

>Similarly, it can be convenient to define utility classes and structures purely for use within the context of a more complex type.

비슷하게, 더 복잡한 타입의 문맥(context)내에서 사용하기 위해 순수하게 유틸리티 클래스와 구조체를 정의하는 것이 편리할 수 있습니다. 

```swift
// 유틸리티 클래스 : static 메서드만 포함하는 클래스
class Utility {
    static func someFunction1 {}
    static func someFunction {}
}
```


>To accomplish this, Swift enables you to define nested types, whereby you nest supporting enumerations, classes, and structures within the definition of the type they support.

이를 달성하기 위해, Swift 중첩된 타입(nested types)을 정의할 수 있으며, 이로써 지원되는 열거형, 클래스 및 구조체를 해당 유형이 지원하는 정의 내에 중첩할 수 있습니다.

>To nest a type within another type, write its definition within the outer braces of the type it supports. 

다른 유형 내에 유형을 중첩하려면, 해당 유형이 지원하는 외부 괄호 안에 해당 유형을 정의합니다.

```swift
struct BlackjackCard { // 외부괄호

    enum Suit: Character { // 중첩유형 정의!
        case spades = "♠", hearts = "♡", diamonds = "♢", clubs = "♣"
    }
}
```

>Types can be nested to as many levels as are required.

타입은 필요한 수준까지 중첩될 수 있습니다.


## Nested Types in Action

>The example below defines a structure called `BlackjackCard`, which models a playing card as used in the game of Blackjack. 

아래의 예제는 블랙잭 게임에서 사용되는 게임 카드를 모델링하는 `BlackjackCard` 라는 구조체를 정의합니다. 

>The `BlackjackCard` structure contains two nested enumeration types called `Suit` and `Rank`.

`BlackjackCard` 구조체는 `Suit` 와 `Rank` 라는 2개의 중첩된 열거형을 포함합니다.

>In Blackjack, the Ace cards have a value of either one or eleven. 

블랙잭에서, 에이스 카드의 값은 1 또는 11 입니다. 

>This feature is represented by a structure called `Values`, which is nested within the `Rank` enumeration:

이러한 특징은 `Rank` 열거형 내에 중첩된 `Values` 라는 구조체로 나타냅니다:

```swift
struct BlackjackCard {

    // nested Suit enumeration 
    // 중첩된 열거형 : Suit - 카드 모양 나타내는 역햘
    enum Suit: Character {
        case spades = "♠", hearts = "♡", diamonds = "♢", clubs = "♣"
    }

    // nested Rank enumeration
    // 중첩된 열거형 : Rank
    enum Rank: Int {
        case two = 2, three, four, five, six, seven, eight, nine, ten
        case jack, queen, king, ace
        
        // 중첩된 구조체 : Values
        struct Values {
            let first: Int, second: Int?
        }
        
        // 계산된 프로퍼티 (computed property)
        var values: Values {
            switch self {
            case .ace:
                return Values(first: 1, second: 11)
            case .jack, .queen, .king:
                return Values(first: 10, second: nil)
            default:
                return Values(first: self.rawValue, second: nil)
            }
        }
    }

    // BlackjackCard properties and methods
    // custom initializers가 없기 때문에, 암시적 멤버별 초기화 구문을 갖고 있음
    let rank: Rank, suit: Suit
    
    // 계산된 프로퍼티 (computed property)
    var description: String {
        var output = "suit is \(suit.rawValue),"
        output += " value is \(rank.values.first)"
        if let second = rank.values.second {
            output += " or \(second)"
        }
        return output
    }
}
```

>The `Suit` enumeration describes the four common playing card suits, together with a raw `Character` value to represent their symbol.

`Suit` 열거형은 기호를 나타내는 원시 `Character` 값과 함께 4개의 일반적인 카드 모양을 나타냅니다.

>The `Rank` enumeration describes the thirteen possible playing card ranks, together with a raw `Int` value to represent their face value. 
>(This raw Int value isn’t used for the Jack, Queen, King, and Ace cards.)

`Rank` 열거형은 액면가를 나타내는 원시 `Int` 값과 함께 가능한 13개의 카드 순위를 나타냅니다 
(이 원시 `Int` 값은 Jack, Queen, King, 그리고 Ace 카드에는 사용되지 않습니다).

>As mentioned above, the `Rank` enumeration defines a further nested structure of its own, called `Values`. 

위에서 말했듯이, `Rank` 열거형은 `Values` 라는 자신의 중첩된 구조체를 더 정의합니다.

>This structure encapsulates the fact that most cards have one value, but the Ace card has two values. 

이 구조체는 대부분의 카드는 하나의 값을 가지지만 에이스 카드는 2개의 값을 가지는 사실을 캡슐화 합니다.

>The `Values` structure defines two properties to represent this:

`Values` 구조체는 아래는 나타내기 위한 2개의 프로퍼티를 정의합니다:

> - `first`, of type `Int`

- `Int` 타입의 `first`

> - `second`, of type `Int?`, or `“optional Int”`

- `Int?` 또는 `"옵셔널 Int"` 타입의 `second`

>`Rank` also defines a computed property, `values`, which returns an instance of the `Values` structure. 

`Rank` 는 `Values` 구조체의 인스턴스를 반환하는 `values` 라는 계산된 프로퍼티도 정의합니다.

>This computed property considers the rank of the card and initializes a new `Values` instance with appropriate values based on its rank. 

이 계산된 프로퍼티는 카드의 순위를 고려하고 그 순위를 기반으로 적절한 값으로 새로운 `Values` 인스턴스를 초기화 합니다. 

>It uses special values for `jack, queen, king, and ace.` 

`jack, queen, king`, 그리고 `ace` 에 대한 특별한 값을 사용합니다. 

>For the numeric cards, it uses the `rank`’s raw `Int` value.

숫자 카드에 대해서는, `rank`의 원시 `Int` 값을 사용합니다.

>The `BlackjackCard` structure itself has two properties—`rank` and `suit`. 

`BlackjackCard` 구조체 자체는 `rank` 와 `suit` 의 2개의 프로퍼티를 가지고 있습니다.

>It also defines a computed property called description, which uses the values stored in rank and suit to build a description of the name and value of the card. 

이름과 카드의 값의 설명을 만들기 위해 `rank` 와 `suit` 에 저장된 값을 사용하는 `description` 이라는 계산된 프로퍼티도 정의합니다. 

>The `description` property uses optional binding to check whether there’s a second value to display, and if so, inserts additional description detail for that second value.

`description` 프로퍼티는 화면에 표시하기 위해 두번째 값이 있는지 확인하고 있으면 두번째 값에 대해 상세 설명을 추가합니다.

>Because `BlackjackCard` is a structure with no custom initializers, it has an implicit memberwise initializer, as described in [Memberwise Initializers for Structure Types]. 

왜나하면 BlackjackCard 는 사용자 지정 초기화 구문이 없는 구조체이기 때문에 [Memberwise Initializers for Structure Types] 에서 설명 했듯이 암시적 멤버별 초기화 구문을 가지고 있습니다. 

>You can use this initializer to initialize a new constant called `theAceOfSpades`:

`theAceOfSpades` 라는 새로운 상수를 초기화 하기 위해 초기화 구문을 사용할 수 있습니다

```swift
let theAceOfSpades = BlackjackCard(rank: .ace, suit: .spades)
print("theAceOfSpades: \(theAceOfSpades.description)")
// Prints "theAceOfSpades: suit is ♠, value is 1 or 11"
```

>Even though `Rank` and `Suit` are nested within `BlackjackCard`, their type can be inferred from context, and so the initialization of this instance is able to refer to the enumeration cases by their case names (`.ace` and `.spades`) alone. 

`Rank` 와 `Suit` 은 `BlackjackCard` 내에 중첩되어 있지만 타입은 컨텍스트로 부터 유추될 수 있기 때문에 이 인스턴스의 초기화는 케이스 이름 (`.ace` 와 `.spades`) 만으로 열거형 케이스를 참조할 수 있습니다. 

>In the example above, the `description` property correctly reports that the Ace of Spades has a value of 1 or 11.

위의 예제에서 `description` 프로퍼티는 스페이드의 에이스는 1 또는 11 의 값을 가지고 있다고 올바르게 보고 합니다.

## Referring to Nested Types

>To use a nested type outside of its definition context, prefix its name with the name of the type it’s nested within:

정의 컨텍스트 외부에서 중첩된 타입을 사용하기 위해 해당 이름에 중첩된 타입의 이름을 접두사로 붙입니다:

```swift
let heartsSymbol = BlackjackCard.Suit.hearts.rawValue
// heartsSymbol is "♡"
```

>For the example above, this enables the names of `Suit`, `Rank`, and `Values` to be kept deliberately short, because their names are naturally qualified by the context in which they’re defined.

위의 예제에서 `Suit`, `Rank` 그리고 `Values` 의 이름은 정의된 컨텍스트에 따라 자연스럽게 규정되기 때문에 의도적으로 짧게 유지할 수 있습니다.