# >Handling Errors Using Do-Catch
- Do-catch를 사용한 오류 처리

>You use a do-catch statement to handle errors by running a block of code. 
- do-catch문을 사용하여 코드블록을 실행하여 오류를 처리합니다.

>If an error is thrown by the code in the do clause, it’s matched against the catch clauses to determine which one of them can handle the error.
- do 절의 코드에 의해 오류가 발생한 경우, 해당 오류는 catch절에서 일치하는 오류를 처리 할 수 있는 항목을 결정합니다.

>Here is the general form of a do-catch statement:
- do-catch문의 일반형식은 다음과 같습니다.
```swift
do {
    try expression
    statements
} catch pattern 1 {
    statements
} catch pattern 2 where condition {
    statements
} catch pattern 3, pattern 4 where condition {
    statements
} catch {
    statements
}
```
>You write a pattern after catch to indicate what errors that clause can handle.
- 해당 절이 처리할 수 있는 오류를 나타내는 패턴은 캐치문 뒤에 작성합니다.

>If a catch clause doesn’t have a pattern, the clause matches any error and binds the error to a local constant named error.
- 캐치절에 패턴이 없으면 catch절은 모든 오류와 일치하고 오류를 error라는 이름의 로컬 상수에 바인딩합니다.

>For more information about pattern matching, see Patterns.
- 패턴 매칭에 대한 자세한 내용은 패턴을 참조 하십시오.

>For example, the following code matches against all three cases of the VendingMachineError enumeration.
- 예를들어 다음 코드는 VendingMachineError열거형의 세가지 경우 모두에 대해 일치합니다.
```swift
var vendingMachine = VendingMachine()
vendingMachine.coinsDeposited = 8
do {
    try buyFavoriteSnack(person: "Alice", vendingMachine: vendingMachine)
    print("Success! Yum.")
} catch VendingMachineError.invalidSelection {
    print("Invalid Selection.")
} catch VendingMachineError.outOfStock {
    print("Out of Stock.")
} catch VendingMachineError.insufficientFunds(let coinsNeeded) {
    print("Insufficient funds. Please insert an additional \(coinsNeeded) coins.")
} catch {
    print("Unexpected error: \(error).")
}
// Prints "Insufficient funds. Please insert an additional 2 coins."
```
>In the above example, the buyFavoriteSnack(person:vendingMachine:) function is called in a try expression, because it can throw an error.
- 위의 예에서, buyFavoriteSnack(person:vendingMachine:)함수는 오류를 전파 시킬 수 있으므로 try표현식에서 호출됩니다.

>If an error is thrown, execution immediately transfers to the catch clauses, which decide whether to allow propagation to continue.
- 오류가 발생하면 catch문에서 즉시 오류의 전파를 계속할지 여부를 결정합니다.

>If no pattern is matched, the error gets caught by the final catch clause and is bound to a local error constant.
- 일치하는 패턴이 없으면 오류가 마지막 절에 의해 catch되고 로컬 상수 catch에 바인딩됩니다.

>If no error is thrown, the remaining statements in the do statement are executed.
- 에러가 발생하지 않으면 명령문의 나머지 명령문 do이 실행됩니다.
>The catch clauses don’t have to handle every possible error that the code in the do clause can throw.
- catch절이 do절의 코드가 발생시킬 수 있는 모든 오류를 처리할 필요는 없습니다.
>If none of the catch clauses handle the error, the error propagates to the surrounding scope.
- 어떤 catch절에서도 에러를 처리하지 않으면 에러는 다른 주변 범위로 전파됩니다.

>However, the propagated error must be handled by some surrounding scope.
- 그러나 전파된 에러는 일부 주변 범위에서 처리해야 합니다.
 
> In a nonthrowing function, an enclosing do-catch statement must handle the error.
- 던지지 않은 함수에서 바깥쪽 do-catch문은 오류를 처리해야 합니다.

>In a throwing function, either an enclosing do-catch statement or the caller must handle the error.
- 던지는 함수에서, do-catch문을 둘러싸거나 호출자가 오류를 처리해야합니다.

>If the error propagates to the top-level scope without being handled, you’ll get a runtime error.
- 오류가 처리되지 않고 최상위 범위로 전파되면 런타임 오류가 발생합니다.

>For example, the above example can be written so any error that isn’t a VendingMachineError is instead caught by the calling function:
- 예를 들어, 위의 예는 a VendingMachineError가 아닌 모든 오류가 대신 호출 함수에 의해 catch되도록 작성 할 수 있습니다.
```swift
func nourish(with item: String) throws {
    do {
        try vendingMachine.vend(itemNamed: item)
    } catch is VendingMachineError {
        print("Couldn't buy that from the vending machine.")
    }
}

do {
    try nourish(with: "Beet-Flavored Chips")
} catch {
    print("Unexpected non-vending-machine-related error: \(error)")
}
// Prints "Couldn't buy that from the vending machine."
```
>In the nourish(with:) function, if vend(itemNamed:) throws an error that’s one of the cases of the VendingMachineError enumeration, nourish(with:) handles the error by printing a message.
- nourish(with:)함수에서 vend(항목 이름:)가 자동판매기 오류 열거의 경우 중 하나인 오류를 발생시킨 경우 norse(with:)는 메시지를 인쇄하여 오류를 처리합니다.

>Otherwise, nourish(with:) propagates the error to its call site. 
- 그렇지 않으면 호출사이트에 오류를 전파합니다.

>The error is then caught by the general catch clause.
- 그런 다음 일반 catch절에서 오류를 포착합니다.

>Another way to catch several related errors is to list them after catch, separated by commas. For example:
- 여러 관련오류를 포착하는 또 다른 방법은, catch문 뒤에 쉼표로 구분하여 나열하는 것입니다.
```swift=
func eat(item: String) throws {
    do {
        try vendingMachine.vend(itemNamed: item)
    } catch VendingMachineError.invalidSelection, VendingMachineError.insufficientFunds, VendingMachineError.outOfStock {
        print("Invalid selection, out of stock, or not enough money.")
    }
}
```

The eat(item:) function lists the vending machine errors to catch, and its error text corresponds to the items in that list.
- eat(item:)함수는 포착할 자판기 오류를 자열하고 해당 오류 텍스트는 해당 목록의 항목에 해당합니다.
>If any of the three listed errors are thrown, this catch clause handles them by printing a message.
- 나열된 세가지 오류중 하나가 발생하면 되면  이 catch절은 메시지를 인쇄하여 처리합니다.

> Any other errors are propagated to the surrounding scope, including any vending-machine errors that might be added later.
- 나중에 추가될 수 있는 자동판매기 오류를 포함하여 다른 모든 오류는 주변 범위로 전파됩니다.

## Converting Errors to Optional Values
- 오류를 선택적 값으로 변환
>You use try? to handle an error by converting it to an optional value. If an error is thrown while evaluating the try? expression, the value of the expression is nil.
- try?오류를 선택적 값으로 변환하여 처리하는데 사용합니다.표현식을 범위로 전파 됩니다.

For example, in the following code x and y have the same value and behavior:
- 예를들어 다음 코드 x에서 y동일한 값과 동작을 가집니다.
```swift
func someThrowingFunction() throws -> Int {
    // ...
}

let x = try? someThrowingFunction()

let y: Int?
do {
    y = try someThrowingFunction()
} catch {
    y = nil
}
```
>If someThrowingFunction() throws an error, the value of x and y is nil. Otherwise, the value of x and y is the value that the function returned.
- someThrowingFunction()함수가 에러를 던지면 x와 y의 값은 nil이거나 그렇지 않으면 함수가 반환한 값입니다.

>Note that x and y are an optional of whatever type someThrowingFunction() returns.
- x와 y는 someThrowingFunction()함수가 어떤 타임으로 반환하든 옵셔널 값입니다.

>Here the function returns an integer, so x and y are optional integers.
- 여기서 함수는 정수를 반환하므로 x와y는 옵셔널 정수값입니다.

>Using try? lets you write concise error handling code when you want to handle all errors in the same way.
- try?를 사용하면 모든 오류를 동일한 방식으로 처리하려는 경우 간결한 오류 처리 코드를 작성할 수 있습니다.
 
> For example, the following code uses several approaches to fetch data, or returns nil if all of the approaches fail.
- 예를들어 다음 코드는 여러 접근 방식을 사용하여 데이터를 가져오거나 모든 접근 방식이 실패하면 nil을 반환합니다.
```swift
func fetchData() -> Data? {
    if let data = try? fetchDataFromDisk() { return data }
    if let data = try? fetchDataFromServer() { return data }
    return nil
}
```
> ## Disabling Error Propagation
- 오류 전파 비활성화

>Sometimes you know a throwing function or method won’t, in fact, throw an error at runtime.
- 가끔 함수나 메서드에서 실제로 런타임에 오류를 던지지 않는다는 것을 알고 있습니다.
>On those occasions, you can write try! before the expression to disable error propagation and wrap the call in a runtime assertion that no error will be thrown.
- 이러한 경우 try!표현식을 써서 에러 전파를 비활성화 하고 런타임 어설션으로 호출을 래핑 할 수 있습니다.

>If an error actually is thrown, you’ll get a runtime error.
- 실제로 오류가 발생한다면 런타임 오류가 발생합니다.

>For example, the following code uses a loadImage(atPath:) function, which loads the image resource at a given path or throws an error if the image can’t be loaded.
- 예를들어 다음 코드는 loadImage(atPath:)함수를 사용합니다. 이 함수는 지정된 경로에 이미지를 로드하고 이미지를 로드 할 수 없는 경우에는 오류를 발생시킵니다. 

>In this case, because the image is shipped with the application, no error will be thrown at runtime, so it’s appropriate to disable error propagation.
- 이 케이스에서 이미지가 애플리케이션과 함께 제공되기 때문에 런타임 오류가 발생하지않으므로 오류전파를 비활성화 하는 것이 적절합니다.
```swift
let photo = try! loadImage(atPath: "./Resources/John Appleseed.jpg")
```
> ## Specifying Cleanup Actions
- 정리작업 지정
>You use a defer statement to execute a set of statements just before code execution leaves the current block of code.
- 현재의 코드 블럭을 떠나기 직전에 지연 명령문을 사용하여 명령문 세트를 실행합니다.

>This statement lets you do any necessary cleanup that should be performed regardless of how execution leaves the current block of code—whether it leaves because an error was thrown or because of a statement such as return or break.
- 이 명령문을 사용하면 오류가 발생했거나 반환 또는 중단과 같은 명령으로 인해 실행이 종료된 현재 코드 블록의 탈퇴 방식에 관계없이 수행해야 하는 필요한 정리를 수행 할 수 있습니다.

>For example, you can use a defer statement to ensure that file descriptors are closed and manually allocated memory is freed.
- 예를 들어 defer명령문을 사용하여 파일 디스크립터가 닫히고 수동으로 할당된 메모리가 해제 되도록 할 수 있습니다.

>A defer statement defers execution until the current scope is exited. 
- defer명령문은 현재 범위가 종료될 때까지 실행을 연기합니다.
>This statement consists of the defer keyword and the statements to be executed later.
- 이 명령문은 defer키워드와 나중에 실행될 문장으로 구성됩니다.

>The deferred statements may not contain any code that would transfer control out of the statements, such as a break or a return statement, or by throwing an error.
- 지연된 명령문에는 중단 또는 반환문과 같은 명령문에서 제어권을 이전하거나 오류를 발생시키는 코드가 포함될 수 없습니다.
>Deferred actions are executed in the reverse of the order that they’re written in your source code.
- 지연된 작업은 소스코드에 작성된 순서의 역순으로 실행됩니다.
>That is, the code in the first defer statement executes last, the code in the second defer statement executes second to last, and so on.
- 즉, 첫 번째 defer문의 코드가 마지막으로 실행되고 defer문 내의 코드가 그 다음에 실행 되는 식입니다. 

> The last defer statement in source code order executes first.
- 소스코드의 마지막 defer문이 먼저 실행 됩니다.
```swift
func processFile(filename: String) throws {
    if exists(filename) {
        let file = open(filename)
        defer {
            close(file)
        }
        while let line = try file.readline() {
            // Work with the file.
        }
        // close(file) is called here, at the end of the scope.
    }
}
```
>The above example uses a defer statement to ensure that the open(_:) function has a corresponding call to close(_:).
- 위의 예에서는 defer문을 사용하여 open(_:)함수에 대한 close(_:)해당 호출이 있는지 확인합니다.
NOTE

You can use a defer statement even when no error handling code is involved.