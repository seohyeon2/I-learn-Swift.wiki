## Delegation

> Delegation is a design pattern that enables a class or structure to hand off (or delegate) some of its responsibilities to an instance of another type. 

Delegation은 class나 struct나 일부 책임을 다른 타입의 인스턴스에 넘길 수 있도록 하는 디자인 패턴 입니다.

> This design pattern is implemented by defining a protocol that encapsulates the delegated responsibilities, such that a conforming type (known as a delegate) is guaranteed to provide the functionality that has been delegated.

Delegation 패턴은 위임된 책임을 캡슐화하는 protocol을 정의하여 구현 됩니다, 따라서 protocol을 채택한 타입이 위임된 기능을 제공하도록 보장됩니다.

> Delegation can be used to respond to a particular action, or to retrieve data from an external source without needing to know the underlying type of that source.

Deleagtion을 사용하여 특정 작업에 대해 응답하거나, 또는 해당 소스의 기본 타입을 알 필요 없이 외부 소스에서 데이터를 검색할 수 있습니다.

> The example below defines two protocols for use with dice-based board games:

아래 예는 주사위 기반 보드게임에 사용하기 위한 2개의 protocol을 정의한 예제 입니다.
```swift
protocol DiceGame {
    var dice: Dice { get }
    func play()
}
protocol DiceGameDelegate: AnyObject {
    func gameDidStart(_ game: DiceGame)
    func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int)
    func gameDidEnd(_ game: DiceGame)
}
```
> The DiceGame protocol is a protocol that can be adopted by any game that involves dice.

DicsGame 프로토콜은 주사위와 관련된 모든 게임에서 채택할 수 있는 Protocol 입니다.

> The DiceGameDelegate protocol can be adopted to track the progress of a DiceGame.

> To prevent strong reference cycles, delegates are declared as weak references

DiceGameDelegate protocol을 채택해서 DiceGame의 진행 상황을 추적할 수 있습니다.

> For information about weak references, see Strong Reference Cycles Between Class Instances.

강한 참조 사이클을 방지하기 위해 delegate는 weak참조로 선언합니다. 

> Marking the protocol as class-only lets the SnakesAndLadders class later in this chapter declare that its delegate must use a weak reference.

weak참조에 대한 자세한 내용은 Strong Reference Cycles BetweenClass Instances를 참고해주세요! 

> A class-only protocol is marked by its inheritance from AnyObject, as discussed in Class-Only Protocols.

잠시 뒤에 나오는 Class-Only Protocols 섹션에서 나올 내용을 미리 제공하자면, class 전용 protol은 AnyObject를 상속하는 것으로 표시하면 됩니다.

> Here’s a version of the Snakes and Ladders game originally introduced in Control Flow.

Protocol을 class 전용으로 표시하면 이번 챕터 뒤에 나오는 SnakesAndLadders class의 delegate처럼 weak참조로 선언할 수 있습니다.

> This version is adapted to use a Dice instance for its dice-rolls; to adopt the DiceGame protocol; and to notify a DiceGameDelegate about its progress:

다음은 원래 Control Flow에서 소개된 Snake and Ladders 게임 버전 입니다. 이 버전은 DiceGame protocol을 채택하고 DiceGameDelegate에게 진행상황을 알리기 위해 dice-roll에 Dice인스턴스를 사용하도록 설정 했습니다.

```swift
class SnakesAndLadders: DiceGame {
    let finalSquare = 25
    let dice = Dice(sides: 6, generator: LinearCongruentialGenerator())
    var square = 0
    var board: [Int]
    init() {
        board = Array(repeating: 0, count: finalSquare + 1)
        board[03] = +08; board[06] = +11; board[09] = +09; board[10] = +02
        board[14] = -10; board[19] = -11; board[22] = -02; board[24] = -08
    }
    weak var delegate: DiceGameDelegate?
    func play() {
        square = 0
        delegate?.gameDidStart(self)
        gameLoop: while square != finalSquare {
            let diceRoll = dice.roll()
            delegate?.game(self, didStartNewTurnWithDiceRoll: diceRoll)
            switch square + diceRoll {
            case finalSquare:
                break gameLoop
            case let newSquare where newSquare > finalSquare:
                continue gameLoop
            default:
                square += diceRoll
                square += board[square]
            }
        }
        delegate?.gameDidEnd(self)
    }
}
```
> For a description of the `Snakes and Ladders` gameplay, see Break.

`Snakes and Ladders`의 게임 설명을 보고 싶다면 Contorl Flow - Break를 참고 해주세요.

> This version of the game is wrapped up as a class called `SnakesAndLadders`, which adopts the `DiceGame` protocol.

이번 게임 버전은 `DiceGame` protocol을 채택한 `SnakesAndLadders`라는 class로 래핑 됩니다. 

> It provides a `gettable dice` property and a `play()` method in order to conform to the protocol.

Protocol을 준수하기 위해 `gattable dice` 프로퍼티와 `play()` 메서드를 제공 합니다.

> (The `dice` property is declared as `a constant property` because it doesn’t need to change after initialization, and the protocol only requires that it must be `gettable`.)

(`dice` 프로퍼티는 생성 후 변경할 필요가 없기 때문에 `let`으로 선언되며 protocol은 `gattable`만 요구하므로 문제가 없습니다.)

> The `Snakes and Ladders` game board setup takes place within the class’s `init()` initializer.

`Snakes and Ladders` 게임 보드 설정은 class의 `init()` 생성자에서 이뤄집니다.

> All game logic is moved into the protocol’s `play method`, which uses the protocol’s required `dice` property to provide its dice roll values.

모든 게임 논리는 Protocol의 필수 요소인 `dice` 프로퍼티를 사용해서 주사위 역활을 제공하는 protocol의 `play()` 메서드로 진행 됩니다.

> Note that the `delegate` property is defined as an optional `DiceGameDelegate`

`delegate` 프로퍼티는 옵셔널 `DiceGameDelegate` 타입으로 정의되어 있습니다.

> because a `delegate` isn’t required in order to play the game.

게임을 플레이하기 위해 `delegate`는 필요하지 않기 때문입니다.

> Because it’s of an optional type, the `delegate` property is automatically set to an initial value of `nil`

옵셔널 타입이기 때문에 `delegate` 프로퍼티의 초기값은 `nil`입니다.

> Thereafter, the game instantiator has the option to set the property to a suitable `delegate`.

그런 뒤 게임을 생성한 곳에서 적절한 `delegate`를 설정할 수 있습니다.

> Because the `DiceGameDelegate` protocol is class-only, you can declare the delegate to be `weak` to prevent reference cycles.

`DiceGameDelegate` protocol은 class 전용이므로 참조 주기를 방지하기 위해 `weak`으로 선언할 수 있는 것도 볼 수 있습니다.

> `DiceGameDelegate` provides three methods for tracking the progress of a game. 

`DiceGameDelegate`는 게임 진행상황을 추적하는 세 가지 메서드를 제공 합니다. 

> These three methods have been incorporated into the game logic within the `play()` method above, and are called when a new game starts, a new turn begins, or the game ends.

이러한 세 가지 메서드는 위의 `play()` 메서드 내에서 게임 논리에 통합되어 새로운 게임이 시작되거나 새 차례가 오거나 게임이 종료될 때까지 호출 됩니다.

> Because the `delegate` property is an optional `DiceGameDelegate`, the `play()` method uses optional chaining each time it calls a method on the `delegate`.

`delegate` 프로퍼티는 옵셔널 `DiceGameDelegate`이므로 `play()` 메서드는 `delegate`에서 메서드를 호출할 때마다 옵셔널 체이닝을 사용 합니다.

> If the `delegate` property is `nil`, these `delegate` calls fail gracefully and without error. If the delegate property is `non-nil`, the `delegate` methods are called, and are passed the `SnakesAndLadders `instance as a parameter.

`delegate` 프로퍼티가 `nil`이라면 이러한 호출은 정상적으로 실패하게 되고, `nil`이 아니라면 `delegate` 메서드가 호출되고 `SnakesAndLadders` 인스턴스가 매개변수로 전달 됩니다.

> This next example shows a class called `DiceGameTracker`, which adopts the `DiceGameDelegate protocol`:

다음 예는 `DiceGameDelegate protocol`을 채택한 `DiceGameTracker`라는 class를 정의한 코드 입니다.

```swift
class DiceGameTracker: DiceGameDelegate {
    var numberOfTurns = 0
    func gameDidStart(_ game: DiceGame) {
        numberOfTurns = 0
        if game is SnakesAndLadders {
            print("Started a new game of Snakes and Ladders")
        }
        print("The game is using a \(game.dice.sides)-sided dice")
    }
    func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int) {
        numberOfTurns += 1
        print("Rolled a \(diceRoll)")
    }
    func gameDidEnd(_ game: DiceGame) {
        print("The game lasted for \(numberOfTurns) turns")
    }
}
```

> DiceGameTracker implements all three methods required by DiceGameDelegate. 

`DiceGameTracker`는 `DiceGameDelegate`에 필요한 세 가지 메서드를 모두 구현했습니다.

> It uses these methods to keep track of the number of turns a game has taken.

이런 메서드를 사용해서 게임에서 수행한 차례의 횟수를 알아 냅니다.

>  It resets a `numberOfTurns` property to zero when the game starts, increments it each time a new turn begins, and prints out the total number of turns once the game has ended.

게임이 시작되면 `numberOfTurns` 프로퍼티를 0으로 재설정하고 새로운 턴이 시작될 때마다 값을 증가시키며, 게임이 끝나면 총 턴 수를 출력합니다.

> The implementation of `gameDidStart(_:)` shown above uses the `game` parameter to print some introductory information about the game that’s about to be played.

위 코드에 잇는 `gameDidStart(_:)`의 구현은 `game` 매개변수를 사용하여 플레이하려는 게임에 대한 입문(첫)소개정보를 출력합니다.??

> The `game` parameter has a type of DiceGame, not `SnakesAndLadders`, and so `gameDidStart(_:)` can access and use only methods and properties that are implemented as part of the `DiceGame` protocol.

`game` 매개변수는 `SnakesAndLadders`가 아닌 `DiceGame` 타입이므로 `gameDidStart(_:)`는 `DiceGame` 프로토콜의 일부로 구현된 메서드와 프로퍼티에만 접근하고 사용할 수 있습니다.

> However, the method is still able to use type casting to query the type of the underlying instance.

그러나 메서드는 여전히 타입 캐스팅을 사용하여 기본 인스턴스 형식을 쿼리 할 수도 있습니다.

> In this example, it checks whether game is actually an instance of `SnakesAndLadders` behind the scenes, and prints an appropriate message if so.

이 예제에서는 게임이 실제로 뒤에서 `SnakesAndLadders`의 인스턴스인지 확인하고, 그렇다면 적절한 메세지를 출력합니다.

> The `gameDidStart(_:)` method also accesses the `dice `property of the passed `game` parameter. 

`gameDidStart(_:)` 메서드는 전달된 `game` 매개변수의 `dice` 프로퍼티에도 접근합니다.

> Because `game` is known to conform to the DiceGame protocol,

`game`은 `DiceGame` protocol을 준수하므로 

> it’s guaranteed to have a `dice` property, and so the `gameDidStart(_:)` method is able to access and print the `dice’s` `sides` property, regardless of what kind of game is being played.

`dice` 프로퍼티가 반드시 존재하기 때문에 `gameDidStart(_:)` 메서드는 어떤 종류의 게임이 플레이 되는지 상관없이 `dice`의 `side`프로퍼티에 접근하여 출력할 수 있습니다.

> Here’s how `DiceGameTracker` looks in action:


`DiceGameTracker`가 작동하는 모습은 다음과 같습니다.

```swift
let tracker = DiceGameTracker()
let game = SnakesAndLadders()
game.delegate = tracker
game.play()
// Started a new game of Snakes and Ladders
// The game is using a 6-sided dice
// Rolled a 3
// Rolled a 5
// Rolled a 4
// Rolled a 5
// The game lasted for 4 turns
```