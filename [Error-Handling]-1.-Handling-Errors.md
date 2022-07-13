# Error Handling

> Error handling is the process of responding to and recovering from error conditions in your program.

오류 처리는 프로그램의 오류 조건에 응답하고 복구하는 프로세스 입니다. `Swift`는 런타임에 복구 가능한 오류를 throw, catch, 전파 및 조작하기 위한 최고 수준의 지원을 제공합니다.

> Some operations aren’t guaranteed to always complete execution or produce a useful output.

일부 작업은 항상 실행을 완료하거나 유용한 출력을 생성한다고 보장되지 않습니다.

> Optionals are used to represent the absence of a value, but when an operation fails, it’s often useful to understand what caused the failure, so that your code can respond accordingly.

옵셔널은 값이 없음을 나타내는 데 사용되지만 작업이 실패할 때 코드가 그에 따라 응답할 수 있도록 실패 원인을 이해하는 것이 종종 유용 합니다.

> As an example, consider the task of reading and processing data from a file on disk.

예를 들어 디스크의 파일에서 데이터를 읽고 처리하는 작업을 고려하십시오.

> There are a number of ways this task can fail, including the file not existing at the specified path, the file not having read permissions, or the file not being encoded in a compatible format

지정된 경로에 파일이 없거나, 파일에 읽기 권한이 없거나, 파일이 호환되는 형식으로 인코딩되지 않는 등 여러가지 방법으로 이 작업이 실패할 수 있습니다.

> Distinguishing among these different situations allows a program to resolve some errors and to communicate to the user any errors it can’t resolve.

이러한 다양한 상황을 구별하면 프로그램이 일부 오류를 해결하고 해결할 수 없는 오류를 사용자에게 전달할 수 있습니다.

> NOTE
> Error handling in Swift interoperates with error handling patterns that use the NSError class in Cocoa and Objective-C. For more information about this class, see Handling Cocoa Errors in Swift.

> 노트
> `Swift`의 오류 처리는 `Cocoa` 및 `Objective-C`의 `NSError` 클래스를 사용하는 오류 처리 패턴과 상호 운용 됩니다. 이 클래스에 대한 자세한 내용은 `Swift`에서 코코아 오류 처리를 참조하세요.

## Representing and Throwing Errors

> In Swift, errors are represented by values of types that conform to the Error protocol. This empty protocol indicates that a type can be used for error handling.

`Swift`에서 오류는 오류 프로토콜을 준수하는 유형의 값으로 표시 됩니다. 이 빈 프로토콜은 유형을 오류 처리에 사용할 수 있음을 나타냅니다.

> Swift enumerations are particularly well suited to modeling a group of related error conditions, with associated values allowing for additional information about the nature of an error to be communicated

`Swift` 열거형은 관련 오류 조건 그룹을 모델링하는 데 특히 적합하며, 관련 값을 통해 오류의 특성에 대한 추가 정보를 전달할 수 있습니다.

> For example, here’s how you might represent the error conditions of operating a vending machine inside a game:

예를 들어 게임 내에서 자판기를 작동하는 오류 조건을 나타내는 방법은 다음과 같습니다.

```swift
enum VendingMachineError: Error {
    case invalidSelection
    case insufficientFunds(coinsNeeded: Int)
    case outOfStock
}
```

> Throwing an error lets you indicate that something unexpected happened and the normal flow of execution can’t continue.

오류를 던지면 예기치 않은 일이 발생하여 정상적인 실행 흐름을 계속할 수 없음을 나타낼 수 있습니다.

> You use a `throw` statement to throw an error. For example, the following code throws an error to indicate that `five` additional coins are needed by the vending machine:

오류를 발생시키기 위해 `thorow`문을 사용 합니다. 예를 들어 다음 코드는 자판기에 `5`개의 추가 동전이 필요함을 나타내는 오류를 발생 시킵니다.

```swift
throw VendingMachineError.insufficientFunds(coinsNeeded: 5)
```

## Handling Errors

> When an error is thrown, some surrounding piece of code must be responsible for handling the error—for example, by correcting the problem, trying an alternative approach, or informing the user of the failure.

오류가 발생하면 주변의 일부 코드가 오류 처리를 책임져야 합니다. 예를 들어 문제를 수정하거나 다른 접근 방식을 시도하거나 사용자에게 오류를 알리는 등의 작업을 수행해야 합니다.

> There are four ways to handle errors in `Swift`.

`Swift`에서 오류를 처리하는 네 가지 방법이 있습니다.

> You can propagate the error from a function to the code that calls that function, handle the error using a do-catch statement, handle the error as an optional value, or assert that the error will not occur.

함수에서 해당 함수를 호출하는 코드로 오류를 전파하거나, `do-catch`문을 사용하여 오류를 처리하거나, 오류를 선택적 값으로 처리하거나, 오류가 발생하지 않을 것이라고 주장할 수 있습니다.

> Each approach is described in a section below.

각 접근 방식은 아래 섹션에 설명되어 있습니다.

> When a function throws an error, it changes the flow of your program, so it’s important that you can quickly identify places in your code that can throw errors. 

함수에서 오류가 발생하면 프로그램의 흐름이 변경되므로 코드에서 오류를 발생시킬 수 있는 위치를 빠르게 식별할 수 있는 것이 중요 합니다.

> To identify these places in your code, write the try keyword—or the try? or try! variation—before a piece of code that calls a function, method, or initializer that can throw an error. These keywords are described in the sections below.

코드에서 이러한 위치를 식별하려면 `try` 키워드를 작성하거나 `try?` 또는 시도`!` 변형-오류를 발생시킬 수 있는 함수, 메서드 또는 이니셜라이저를 호출하는 코드 조각 앞. 이러한 키워드는 아래 섹션에 설명되어 있습니다.

> NOTE
> Error handling in Swift resembles exception handling in other languages, with the use of the `try`, `catch` and `throw` keywords. Unlike exception handling in many languages—including `Objective-C`—error handling in `Swift` doesn’t involve unwinding the call stack, a process that can be computationally expensive. As such, the performance characteristics of a `throw` statement are comparable to those of a `return` statement.

`Swift`의 오류 처리는 `try, catch` 및 `throw` 키워드를 사용하는 다른 언어의 예외 처리와 유사합니다. `Objective-C`를 포함한 많은 언어의 예외 처리와 달리 `Swift`의 오류 처리에는 계산 비용이 많이 들 수 있는 프로세스 호출 스택 해제가 포함되지 않습니다. 따라서 `throw` 문의 성능 특성은 `return`문의 성능 특성과 비슷합니다.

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