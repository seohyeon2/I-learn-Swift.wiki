# Deinitialization

> A `deinitializer` is called immediately before a class instance is deallocated.

`Deinitializer`는 클래스 인스턴스가 할당 해제되기 직전에 호출됩니다.

> You write deinitializers with the `deinit` keyword, similar to how initializers are written with the `init` keyword. 

초기화 프로그램이 `init` 키워드로 작성되는 방식과 유사하게 `deinit` 키워드로 초기화 해제 프로그램을 작성 합니다. 

> `Deinitializers` are only available on class types.

`Deinitializers`는 클래스 유형에서만 사용할 수 있습니다

## How Deinitialization Works

> `Swift` automatically deallocates your instances when they’re no longer needed, to free up resources

`Swift`는 더 이상 필요하지 않을 때 인스턴스를 자동으로 할당 해제하여 리소스를 확보 합니다

> `Swift` handles the memory management of instances through automatic reference counting `(ARC)`, as described in Automatic Reference Counting. 

`Swift`는 자동 참조 계산에 설명된 대로 자동 참조 계산 `(ARC)`을 통해 인스턴스의 메모리 관리를 처리 합니다.

> Typically you don’t need to perform manual cleanup when your instances are deallocated

일반적으로 인스턴스가 할당 해제될 때 수동 정리를 수행할 필요가 없습니다.

>  However, when you are working with your own resources, you might need to perform some additional cleanup yourself.

그러나 자체 리소스로 작업하는 경우 몇 가지 추가 정리를 직접 수행해야 할 수도 있습니다.

> For example, if you create a custom class to open a file and write some data to it, you might need to close the file before the class instance is deallocated.

예를 들어 파일을 열고 일부 데이터를 쓰기 위해 사용자 정의 클래스를 생성하는 경우 클래스 인스턴스가 할당 해제되기 전에 파일을 닫아야 할 수 있습니다.

> Class definitions can have at most one deinitializer per class. 

클래스 정의는 클래스당 최대 하나의 디이니셜라이저를 가질 수 있습니다. 

> The deinitializer doesn’t take any parameters and is written without parentheses:

디이니셜라이저는 매개변수를 사용하지 않으며 괄호 없이 작성됩니다.

```swift
deinit {
    // perform the deinitialization
}
```

> Deinitializers are called automatically, just before instance deallocation takes place. 

초기화 해제는 인스턴스 할당 해제가 일어나기 직전에 자동으로 호출 됩니다. 

> You aren’t allowed to call a deinitializer yourself. 

직접 초기화 해제를 호출할 수 없습니다.

> Superclass deinitializers are inherited by their subclasses, and the superclass deinitializer is called automatically at the end of a subclass deinitializer implementation.

슈퍼클래스 디이니셜라이저는 서브클래스에 의해 상속되며 슈퍼클래스 디이니셜라이저는 서브클래스 디이니셜라이저 구현의 끝에서 자동으로 호출 됩니다.

> Superclass deinitializers are always called, even if a subclass doesn’t provide its own deinitializer.

서브클래스가 자체적인 초기화를 제공하지 않더라도 슈퍼클래스의 초기화 해제자는 항상 호출됩니다.

> Because an instance isn’t deallocated until after its deinitializer is called, 
a deinitializer can access all properties of the instance it’s called on and can modify its behavior based on those properties(such as looking up the name of a file that needs to be closed). 

인스턴스는 초기화 해제가 호출될 떄까지 할당이 해제되지 않기 때문에, `deinitializer`는 호출된 인스턴스의 모든 속성에 액세스할 수 있으며 해당 프로퍼티는 기반으로 동작을 수정할 수 있습니다.(예를 들어 닫아야 하는 파일의 이름을 찾는 것과 같은).


## Deinitializers in Action

> Here’s an example of a deinitializer in action. 
다음 예제는 작동 중인 초기화 해제의 예 입니다.

> This example defines two new types, `Bank` and `Player`, for a simple game.

이 예제에서는 간단한 게임에 대해 `Bank`와 `Player`라는 두 가지 새로운 유형을 정의 합니다

> The `Bank` class manages a made-up currency, which can never have more than `10,000` coins in circulation. 

`Bank`클래스는 `10,000`개 이상의 코인이 유통될 수 없는 구성 통화를 관리 합니다

> There can only ever be one `Bank` in the game, and so the `Bank` is implemented as a class with type properties and methods to store and manage its current state:

게임에는 `Bank`가 하나만 있을 수 있으므로 `Bank`는 현재 상태를 저장하고 관리하기 위한 유형 속성과 메서드가 있는 클래스로 구현 됩니다.

```swift
class Bank {
    static var coinsInBank = 10_000
    static func distribute(coins numberOfCoinsRequested: Int) -> Int {
        let numberOfCoinsToVend = min(numberOfCoinsRequested, coinsInBank)
        coinsInBank -= numberOfCoinsToVend
        return numberOfCoinsToVend
    }
    static func receive(coins: Int) {
        coinsInBank += coins
    }
}
```

> Bank keeps track of the current number of coins it holds with its `CoinsInBank` property.

은행은 `CoinInBank` 프로퍼티를 사용하여 보유하고 있는 현재 코인 수를 추적 합니다.

> It also offers two methods—`distribute(coins:)` and `receive(coins:)`—to handle the distribution and collection of coins.

또한 코인의 배포 및 수집을 처리하기 위해 `distribute(coins:)` 및 `receive(coins:)`의 두 가지 방법을 제공 합니다.

> The `distribute(coins:)` method checks that there are enough coins in the bank before distributing them. 

`distribution(coins:)` 메소드는 분배하기 전에 은행에 충분한 코인이 있는 확인 합니다

> If there aren’t enough coins, `Bank` returns a smaller number than the number that was requested (and returns `zero` if no coins are left in the bank).

코인이 충분하지 않은 경우 `Bank`는 요청된 수보다 작은 수를 반환 합니다.(은행에 코인이 남아 있지 않으면 `0`을 반환

> It returns an integer value to indicate the actual number of coins that were provided.

제공된 실제 코인 수를 나타내는 정수 값을 반환 합니다.

> The `receive(coins:)` method simply adds the received number of coins back into the bank’s coin store.

`receive(coins:)` 메소드는 단순히 수신된 코인 수를 은행의 코인 저장소에 다시 추가 합니다

> The `Player` class describes a player in the game

`Player`클래스는 게임의 플레이어를 설명 합니다

> Each player has a certain number of coins stored in their purse at any time. 

각 플레이어는 언제든지 지갑에 일정 수의 동전을 보관하고 있습니다.

> This is represented by the player’s coinsInPurse property:

이것은 플레이어의 `coinInPurse` 프로퍼티로 표시 됩니다.

```swift
class Player {
    var coinsInPurse: Int
    init(coins: Int) {
        coinsInPurse = Bank.distribute(coins: coins)
    }
    func win(coins: Int) {
        coinsInPurse += Bank.distribute(coins: coins)
    }
    deinit {
        Bank.receive(coins: coinsInPurse)
    }
}
```

> Each Player instance is initialized with a starting allowance of a specified number of coins from the bank during initialization, although a Player instance may receive fewer than that number if not enough coins are available.

각 `Player`인스턴스는 초기화 중에 은행에서 저장된 수의 코인 시작 허용량으로 초기화되지만 사용 가능한 코인이 충분하지 않은 경우 `Player`인스턴스는 해당 수보다 적게 받을 수 있습니다.

```swift
var playerOne: Player? = Player(coins: 100)
print("A new player has joined the game with \(playerOne!.coinsInPurse) coins")
// Prints "A new player has joined the game with 100 coins"
print("There are now \(Bank.coinsInBank) coins left in the bank")
// Prints "There are now 9900 coins left in the bank"
```

> A new Player instance is created, with a request for 100 coins if they’re available.

사용 가능한 경우 `100`개의 코인을 요청하는 새 `Player`인스턴스가 생성 됩니다.

> This Player instance is stored in an optional Player variable called playerOne

이 `Player` 인스턴스는 `PlayerOne`이라는 옵셔널 `Player` 변수에 저장 됩니다.

> An optional variable is used here, because players can leave the game at any point. 

플레이어는 언제든지 게임을 떠날 수 있으므로 옵셔널 변수가 여기에 사용 됩니다.

> The optional lets you track whether there’s currently a player in the game.

옵셔널 상수를 사용하면 현재 게임에 플레이어가 있는 여부를 추적할 수 있습니다.

> Because `playerOne` is an optional, it’s qualified with an exclamation point `(!)` when its `coinsInPurse` property is accessed to print its default number of coins, and whenever its `win(coins:)` method is called:

`playerOne`은 옵셔널 상수이기 때문에 기본 동전 수를 인쇄하기 위해 `coinInPurse` 프로퍼티에 액세스할 때와 `win(coins:)`메서드가 호출될 때마다 느낌표`(!)`가 표시 됩니다.

```swift
playerOne!.win(coins: 2000)
print("PlayerOne won 2000 coins & now has \(playerOne!.coinsInPurse) coins")
// Prints "PlayerOne won 2000 coins & now has 2100 coins"
print("The bank now only has \(Bank.coinsInBank) coins left")
// Prints "The bank now only has 7900 coins left"
```

> Here, the player has won 2,000 coins. The player’s purse now contains 2,100 coins, and the bank has only 7,900 coins left.

여기에는 플레이어 `2,000`코인을 획득했습니다.

플레이어의 지갑에는 이제 `2,100`개의 동전이 있고 은행에 `7,900`개의 동전만 남아있습니다

```swift
playerOne = nil
print("PlayerOne has left the game")
// Prints "PlayerOne has left the game"
print("The bank now has \(Bank.coinsInBank) coins")
// Prints "The bank now has 10000 coins"
```
> The player has now left the game. 

플레이어는 이제 게임을 떠났습니다.

> This is indicated by setting the optional `playerOne` variable to `nil`, meaning “no Player instance.” 

이는 선택적 `playerOne` 변수를 "플레이어 인스턴스 없음"을 의미하는 `nil`로 설정하여 표시 됩니다.

> At the point that this happens, the `playerOne` variable’s reference to the `Player` instance is broken

이 시점에서 `Player`인스턴스에 대한 `playerOne`변수의 참조가 깨집니다.

> No other properties or variables are still referring to the `Player` instance, and so it’s deallocated in order to free up its memory

다른 프로퍼티나 변수는 여전히 `Player` 인스턴스를 참조하지 않으므로 메모리를 확보하기 위해 할당이 해제 됩니다.

> Just before this happens, its deinitializer is called automatically, and its coins are returned to the bank.

이러한 일이 발생하기 직전에 해당 초기화 해제 프로그램이 자동으로 호출되고 해당 코인이 은행으로 반환 됩니다.

