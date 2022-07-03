## Escaping Closures

A closure is said to escape a function when the closure is passed as an argument to the function, but is called after the function returns

클로저는 함수에 인수로 전달될 때 함수를 이스케이프 한다고 말하지만 함수가 반환된 후에 호출 됩니다.

> When you declare a function that takes a closure as one of its parameters, you can write `@escaping` before the parameter’s type to indicate that the closure is allowed to escape.

클로저를 매개변수 중 하나로 사용하는 함수를 선언할 때 매개변수 유형 앞에 `@escaping`을 작성하여 클로저가 이스케이프할 수 있음을 나타낼 수 있습니다

> One way that a closure can escape is by being stored in a variable that’s defined outside the function.

클로저가 탈출할 수 있는 한 가지 방법은 함수 외부에 정의된 변수에 저장하는 것입니다.

> As an example, many functions that start an asynchronous operation take a closure argument as a completion handler. 

예를 들어 비동기 작업을 시작하는 많은 함수는 클로저 인수를 완료 처리기로 사용합니다.

> The function returns after it starts the operation, but the closure isn’t called until the operation is completed—the closure needs to escape, to be called later. For example:

함수는 작업을 시작한 후 반환하지만 작업이 완료될 떄까지 클로저는 호출되지 않습니다. 클로저는 나중에 호출하려면 이스케이프해야 합니다. 예를들어

```swift
var completionHandlers: [() -> Void] = []
func someFunctionWithEscapingClosure(completionHandler: @escaping () -> Void) {
    completionHandlers.append(completionHandler)
}
```

> The `someFunctionWithEscapingClosure(_:)` function takes a closure as its argument and adds it to an array that’s declared outside the function. 

`someFunctionWithEscapingClosure(_:)`함수는 클로저를 인수로 취하여 함수 외부에 선언된 배열에 추가 합니다.

> If you didn’t mark the parameter of this function with `@escaping`, you would get a compile-time error.

이 함수는 매개변수를 `@ecaping`으로 표시하지 않으면 컴파일 시간 오류가 발생합니다.

> An escaping closure that refers to `self` needs special consideration if `self` refers to an instance of a class. 

`self`를 참조하는 이스케이프 클로저는 `self`가 클래스의 인스턴스를 참조하는 경우 특별한 고려가 필요 합니다.

> Capturing `self` in an escaping closure makes it easy to accidentally create a strong reference cycle

이스케이프 클로저에서 `self`를 캡쳐하면 실수로 강력한 참조 주기를 쉽게 생성할 수 있습니다.

> For information about reference cycles, see Automatic Reference Counting.

참조 주기를 대한 자세한 내용은 ARC(자동 참조 계산)을 참조 하십시오.

> Normally, a closure captures variables implicitly by using them in the body of the closure, but in this case you need to be explicit.

일반적으로 클로저는 클로저 본문에서 변수를 사용하여 암시적으로 변수를 캡처하지만 이 경우에는 명시적이어야 합니다.

> If you want to capture `self`, write `self` explicitly when you use it, or include `self` in the closure’s capture list. 

`self`를 캡처하고 싶다면 `self`를 사용할 때 명시적으로 작성하거나 클로저의 캡처 목록에 `self`를 포함하십시오.

> Writing `self` explicitly lets you express your intent, and reminds you to confirm that there isn’t a reference cycle.

`self`를 명시적으로 작성하면 의도를 표현할 수 있고 참조 주기가 없음을 확인하도록 상기시켜줍니다.

> For example, in the code below, the closure passed to `someFunctionWithEscapingClosure(_:)` refers to `self` explicitly.

예를 들어 아래 코드에서 `someFunctionWithEscapingClosure(_:)`에 전달된 클로저는 명시적으로 `self`를 참조합니다.

> In contrast, the closure passed to someFunctionWithNonescapingClosure(_:) is a nonescaping closure, which means it can refer to self implicitly.

대조적으로 `someFunctionWithNonescapingClosure(_:)`에 전달된 클로저는 비이스케이프 클로저 입니다. 즉, 암시적으로 자체를 참조할 수 있습니다.

```swift
func someFunctionWithNonescapingClosure(closure: () -> Void) {
    closure()
}

class SomeClass {
    var x = 10
    func doSomething() {
        someFunctionWithEscapingClosure { self.x = 100 }
        someFunctionWithNonescapingClosure { x = 200 }
    }
}

let instance = SomeClass()
instance.doSomething()
print(instance.x)
// Prints "200"

completionHandlers.first?()
print(instance.x)
// Prints "100"
```

> Here’s a version of `doSomething()` that captures `self` by including it in the closure’s capture list, and then refers to `self` implicitly:

다음은 클로저의 캡처 목록에 포함하여 `self`를 캡처한 다음 암시적으로 `self`를 참조하는 `doSomething()`버전 입니다.

```swift
class SomeOtherClass {
    var x = 10
    func doSomething() {
        someFunctionWithEscapingClosure { [self] in x = 100 }
        someFunctionWithNonescapingClosure { x = 200 }
    }
}
```

> If `self` is an instance of a structure or an enumeration, you can always refer to `self` implicitly.

`self`가 구조체 또는 열거형의 인스턴스인 경우 항상 암시적으로 `self`를 참조할 수 있습니다.

> However, an escaping closure can’t capture a mutable reference to `self` when `self` is an instance of a structure or an enumeration. 

그러나 이스케이프 클로저는 `self`가 구조체나 열거형의 인스턴스인 경우 `self`에 대한 변경 가능한 참조를 캡처할 수 없습니다.

> Structures and enumerations don’t allow shared mutability, as discussed in Structures and Enumerations Are Value Types.

구조체 및 열거형은 값 유형에서 설명한 것처럼 구조체 및 열거형은 공유 변경성을 허용하지 않습니다.

```swift
struct SomeStruct {
    var x = 10
    mutating func doSomething() {
        someFunctionWithNonescapingClosure { x = 200 }  // Ok
        someFunctionWithEscapingClosure { x = 100 }     // Error
    }
}
```

> The call to the `someFunctionWithEscapingClosure` function in the example above is an error because it’s inside a `mutating` method, so `self` is mutable.

위 예제에서 `someFunctionWithEscapingClosure` 함수에 대한 호출은 `mutating` 메소드 내부에 있기 때문에 오류이므로 `self`가 변경 가능합니다.

> That violates the rule that escaping closures can’t capture a mutable reference to `self` for structures.

이는 이스케이프 클로저가 구조체의 변경 가능한 `self` 참조를 캡처할 수 없다고 규칙을 위반 합니다.
