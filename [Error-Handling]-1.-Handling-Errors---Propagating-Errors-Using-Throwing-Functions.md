### Propagating Errors Using Throwing Functions

> To indicate that a function, method, or initializer can throw an error, you write the throws keyword in the function’s declaration after its parameters.

함수, 메서드 또는 초기화 프로그램에서 오류가 발생할 수 있음을 나타내려면 함수 선언에서 매개변수 뒤에 `throw` 키워드를 작성합니다. 

> A function marked with `throws` is called a `throwing` function. 

`throws`로 표시된 함수를 `throwing` 함수라고 합니다.

> If the function specifies a return type, you write the `throws` keyword before the return arrow `(->)`.

```swift
func canThrowErrors() throws -> String

func cannotThrowErrors() -> String
```

A throwing function propagates errors that are thrown inside of it to the scope from which it’s called.

`throwing` 함수는 내부에서 `throw`된 오류를 호출된 범위로 전파합니다.

> NOTE
> Only `throwing` functions can propagate errors. Any errors thrown inside a nonthrowing function must be handled inside the function.

> NOTE
> `throw`하는 함수만 오류를 전파할 수 있습니다. 던지지 않는 함수 내에서 발생한 모든 오류는 함수 내에서 처리되어야 합니다.

> In the example below, the `VendingMachine` class has a `vend(itemNamed:)` method that throws an appropriate `VendingMachineError` if the requested item isn’t available, is out of stock, or has a cost that exceeds the current deposited amount:

아래 예제에서 `VendingMachine` 클래스에서 요청된 항목을 사용할 수 없거나, 재고가 없거나, 현재 예치된 금액을 초과하는 비용이 있는 경우 적절한 `VendingMachineError`를 발생시키는 `vend(itemNamed:)`메서드가 있습니다.

```swift
struct Item {
    var price: Int
    var count: Int
}

class VendingMachine {
    var inventory = [
        "Candy Bar": Item(price: 12, count: 7),
        "Chips": Item(price: 10, count: 4),
        "Pretzels": Item(price: 7, count: 11)
    ]
    var coinsDeposited = 0

    func vend(itemNamed name: String) throws {
        guard let item = inventory[name] else {
            throw VendingMachineError.invalidSelection
        }

        guard item.count > 0 else {
            throw VendingMachineError.outOfStock
        }

        guard item.price <= coinsDeposited else {
            throw VendingMachineError.insufficientFunds(coinsNeeded: item.price - coinsDeposited)
        }

        coinsDeposited -= item.price

        var newItem = item
        newItem.count -= 1
        inventory[name] = newItem

        print("Dispensing \(name)")
    }
}
```

> The implementation of the `vend(itemNamed:)` method uses guard statements to exit the method early and throw appropriate errors if any of the requirements for purchasing a snack aren’t met.

`vend(itemNamed:)` 메서드의 구현은 가드 문을 사용하여 메서드를 일찍 종료하고 스낵 구매에 대한 요구 사항이 충족되지 않는 경우 적절한 오류를 발생 시킵니다.

>  Because a `throw` statement immediately transfers program control, an item will be vended only if all of these requirements are met.

`throw` 문은 즉시 프로그램 제어를 전송하므로 이러한 모든 요구 사항이 충되는 경우에만 항목이 판매 됩니다.

> Because the `vend(itemNamed:)` method propagates any errors it throws, any code that calls this method must either handle the errors—using a `do-catch` statement, `try?`, or `try!`—or continue to propagate them

`vend(itemNamed:)` 메서드는 발생하는 모든 오류를 전파하기 때문에 이 메서드를 호출하는 모든 코드는 `do-catch`문, `try?` 또는 `try!`를 사용하여 오류를 처리하거나 계속 전파해야 합니다.

> For example, the `buyFavoriteSnack(person:vendingMachine:)` in the example below is also a throwing function, 

예를 들어 아래 예제의 `buyFavoriteSnack(person:vendingMachine:)` 도 던지는 함수입니다.

> and any errors that the `vend(itemNamed:)` method throws will propagate up to the point where the `buyFavoriteSnack(person:vendingMachine:)` function is called.

> `vend(itemNamed)` 메서드에서 발생하는 모든 오류는 `buyFavoriteSnack(person:vendingMachine:)` 함수가 호출되는 지점까지 전파 됩니다.

```swift
let favoriteSnacks = [
    "Alice": "Chips",
    "Bob": "Licorice",
    "Eve": "Pretzels",
]
func buyFavoriteSnack(person: String, vendingMachine: VendingMachine) throws {
    let snackName = favoriteSnacks[person] ?? "Candy Bar"
    try vendingMachine.vend(itemNamed: snackName)
}
```

> In this example, `the buyFavoriteSnack(person: vendingMachine:)` function looks up a given person’s favorite snack and tries to buy it for them by calling the `vend(itemNamed:)` method. 

이 예제에서 `buyFavoriteSnack(person: vendingMachine:)` 함수는 주어진 사람이 가장 좋아하는 간식을 찾고 `vend(itemNamed:)` 메서드를 호출하여 구매를 시도 합니다.

> Because the `vend(itemNamed:)` method can throw an error, it’s called with the `try` keyword in front of it.

`vend(itemNamed:)` 메서드는 오류를 발생시킬 수 있으므로 앞에 `try` 키워드를 사용하여 호출 합니다.

> `Throwing initializers` can propagate errors in the same way as `throwing` functions.

`throwing initalizer`는 `throwing` 함수와 같은 방식으로 오류를 전파할 수 있습니다.

> For example, the initializer for the `PurchasedSnack` structure in the listing below calls a `throwing` function as part of the initialization process, and it handles any errors that it encounters by propagating them to its caller.

예를 들어, 아래 목록의 `PurchasedSnack` 구조체에 대한 이니셜라이저는 초기화 프로세스의 일부로 `throwing` 함수를 호출하고 발생하는 오류를 호출자에게 전파하여 처리 합니다.

```swift
struct PurchasedSnack {
    let name: String
    init(name: String, vendingMachine: VendingMachine) throws {
        try vendingMachine.vend(itemNamed: name)
        self.name = name
    }
}
```