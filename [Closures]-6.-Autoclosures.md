## Autoclosures

> An autoclosure is a closure that’s automatically created to wrap an expression that’s being passed as an argument to a function. 

자동 클로저는 함수에 인수로 전달되는 표현식을 래핑하기 위해 자동으로 생성되는 클로저 입니다.

> It doesn’t take any arguments, and when it’s called, it returns the value of the expression that’s wrapped inside of it.

인수를 사용하지 않으며 호출될 떄 내부에 래핑된 표현식의 값을 반환 합니다.

> It doesn’t take any arguments, and when it’s called, it returns the value of the expression that’s wrapped inside of it.

이러한 구문상의 편리함을 통해 명시적 클로저 대신 일반 표현식을 작성하여 함수의 매개변수 주위에 중괄호를 생략할 수 있습니다.

> It’s common to call functions that take autoclosures, but it’s not common to implement that kind of function.

자동 클로저를 사용하는 함수를 호출하는 것은 일반적이지만 그런 종류의 함수를 구현하는 것은 일반적이지 않습니다.

> For example, the assert(condition:message:file:line:) function takes an autoclosure for its condition and message parameters;

예를 들어 `assert(condition:message:file:line:)` 함수는 조건 및 메시지 매개변수에 대해 자동 클로저를 사용 합니다.

> its condition parameter is evaluated only in debug builds and its message parameter is evaluated only if condition is `false`.
 
 조건 매개변수는 디버그 빌드에서만 평가되고 메시지 매개변수는 조건이 `false`인 경우에만 평가 됩니다.
 
> An autoclosure lets you delay evaluation, because the code inside isn’t run until you call the closure

자동 클로저를 사용하면 클로저를 호출할 떄까지 내부코드가 실행되지 않기 떄문에 평가를 지연할 수 있습니다.

> Delaying evaluation is useful for code that has side effects or is computationally expensive, because it lets you control when that code is evaluated.

평가 지연은 부작용이 있거나 계산 비용이 많이 드는 코드에 유용합니다. 그 이유는 해당 코드가 평가되는 시기를 제어할 수 있기 때문 입니다.

> The code below shows how a closure delays evaluation.

아래 코드는 클로저가 평가를 지연시키는 방법을 보여 줍니다.

```swift
var customersInLine = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
print(customersInLine.count)
// Prints "5"

let customerProvider = { customersInLine.remove(at: 0) }
print(customersInLine.count)
// Prints "5"

print("Now serving \(customerProvider())!")
// Prints "Now serving Chris!"
print(customersInLine.count)
// Prints "4"
```
> Even though the first element of the customersInLine array is removed by the code inside the closure, the array element isn’t removed until the closure is actually called. 

`CustomersInLine` 배열의 첫 번째 요소가 클로저 내부의 코드에 의해 제거되더라도 클로저가 실제로 호출될 때까지 배열 요소는 제거 되지 않습니다.

> If the closure is never called, the expression inside the closure is never evaluated, which means the array element is never removed. 

클로저가 호출되지 않으면 클로저 내부의 표현식의 평가되지 않습니다. 즉, 배열 요소가 제거 되지 않습니다.

> Note that the type of `customerProvider` isn’t String but `() ->` String—a function with no parameters that returns a string.

`customerProvider`의 유형은 문자열이 아니라 `() ->` 문자열(문자열을 반환하는 매개변수가 없는 함수) 입니다.

> You get the same behavior of delayed evaluation when you pass a closure as an argument to a function.

클로저를 함수에 대한 인수로 전달할 떄 지연된 평가와 동일한 동작을 얻습니다.

```swift
// customersInLine is ["Alex", "Ewa", "Barry", "Daniella"]
func serve(customer customerProvider: () -> String) {
    print("Now serving \(customerProvider())!")
}
serve(customer: { customersInLine.remove(at: 0) } )
// Prints "Now serving Alex!"
```

> The serve(customer:) function in the listing above takes an explicit closure that returns a customer’s name. 

위 목록의 `serve(customer:)` 함수는 고객의 이름을 반환하는 명시적 클로저를 취합니다.

> The version of `serve(customer:)` below performs the same operation but, instead of taking an explicit closure, it takes an autoclosure by marking its parameter’s type with the `@autoclosure` attribute. 

아래의 `serve(customer:)`버전은 동일한 작업을 수행하지만 명시적인 클로저 대신 `@autoclosure` 속성으로 매개변수의 유형을 표시하여 자동 클로저를 사용합니다.

> Now you can call the function as if it took a `String` argument instead of a closure.

이제 마치 클로 대신 `String` 인수를 취한 것처럼 함수를 호출할 수 있습니다.

> The argument is automatically converted to a closure, because the customerProvider parameter’s type is marked with the @autoclosure attribute.

`customerProvider` 매개변수의 유형이 `@autoclosure` 속성으로 표시되기 때문에 인수는 자동으로 클로저로 변환 됩니다.

```swift
// customersInLine is ["Ewa", "Barry", "Daniella"]
func serve(customer customerProvider: @autoclosure () -> String) {
    print("Now serving \(customerProvider())!")
}
serve(customer: customersInLine.remove(at: 0))
// Prints "Now serving Ewa!"
```

> 💡NOTE
Overusing autoclosures can make your code hard to understand. The context and function name should make it clear that evaluation is being deferred.

노트
자동 클로저를 과도하게 사용하면 코드를 이해하기 어렵게 만들 수 있습니다. 컨텍스트와 함수 이름은 평가가 지연되고 있음을 분명히 해야 합니다.

> If you want an autoclosure that’s allowed to escape, use both the `@autoclosure` and `@escaping` attributes. 

이스케이프가 허용되는 자동 클로저를 원하면 `@autoclosure`와 `@escaping` 프로퍼티를 모두 사용 하세요.

> The `@escaping` attribute is described above in Escaping Closures.

`@escaping` 프로퍼티은 위의 이스케이프 클로저에 설명 되어 있습니다.

```swift
// customersInLine is ["Barry", "Daniella"]
var customerProviders: [() -> String] = []
func collectCustomerProviders(_ customerProvider: @autoclosure @escaping () -> String) {
    customerProviders.append(customerProvider)
}
collectCustomerProviders(customersInLine.remove(at: 0))
collectCustomerProviders(customersInLine.remove(at: 0))

print("Collected \(customerProviders.count) closures.")
// Prints "Collected 2 closures."
for customerProvider in customerProviders {
    print("Now serving \(customerProvider())!")
}
// Prints "Now serving Barry!"
// Prints "Now serving Daniella!"
```

위의 코드에서 `customerProivider` 인수로 전달된 클로저를 호출하는 대신 `collectCoustomerProviders(_:)` 함수는 클로저를 `customerProviders` 배열에 추가 합니다.

> The array is declared outside the scope of the function, which means the closures in the array can be executed after the function returns.

배열은 함수 범위 외부에서 선언 됩니다. 즉, 배열의 클로저는 함수가 반환된 후에 실행할 수 있습니다.

> As a result, the value of the customerProvider argument must be allowed to escape the function’s scope.

결과적으로 `customerProvider` 인수의 값은 함수의 범위를 벗어나도록 허용되어야 합니다.