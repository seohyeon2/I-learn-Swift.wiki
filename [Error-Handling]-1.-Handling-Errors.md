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