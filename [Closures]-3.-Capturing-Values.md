## Capturing Values
- 캡쳐링 벨류

>A closure can capture constants and variables from the surrounding context in which it’s defined.
- 클로저는 클로저가 정의된 주변 컨텍스트에서 상수와 변수를 캡처 할 수 있습니다.
 
> The closure can then refer to and modify the values of those constants and variables from within its body, even if the original scope that defined the constants and variables no longer exists.
- 그러면 클로저는 상수와 변수를 정의한 원래 범위가 더 이상 존재하지 않는 경우에도 본문 내에서 해당 상수 및 변수의 값을 참조하고 수정할 수 있습니다.

>In Swift, the simplest form of a closure that can capture values is a nested function, written within the body of another function.
- 스위프트에서 값을 캡처할 수 있는 가장 간단한 형태의 클로저는 다른 함수의 본문 내에 작성된 중첩 함수 입니다.
 
> A nested function can capture any of its outer function’s arguments and can also capture any constants and variables defined within the outer function.
- 중첩 함수는 외부 함수의 모든 인수를 캡처할 수 있으며 외부 함수 내에 정의된 상수 및 변수도 캡처할 수 있습니다.

>Here’s an example of a function called makeIncrementer, which contains a nested function called incrementer.
- 이 예제에서는 makeIncrementer함수를 정의 합니다. 이 함수는 내부에서 incrementer함수를 호출하는 중첩함수 입니다.
 
> The nested incrementer() function captures two values, runningTotal and amount, from its surrounding context.
- 중첩된 incrementer함수는 주변 컨텍스트에서 두개의 값 (runningTotal과 amount)을 캡처합니다.

> After capturing these values, incrementer is returned by makeIncrementer as a closure that increments runningTotal by amount each time it’s called.
- 이 값을 캡처한 후 incrementer는 makeIncrementer함수의 클로저에 의해 호출 될 때마다 runningTotal의 값이 증가되어져서 반환되어 집니다.

```swift
func makeIncrementer(forIncrement amount: Int) -> () -> Int {
    var runningTotal = 0
    func incrementer() -> Int {
        runningTotal += amount
        return runningTotal
    }
    return incrementer
}
```
>The return type of makeIncrementer is () -> Int. 
- makeIncrementer함수의 반환되는 타입은 () -> Int입니다.

>This means that it returns a function, rather than a simple value.
- 이것은 단순한 값이 아닌 함수를 반환한다는 것을 의미 합니다.
 
> The function it returns has no parameters, and returns an Int value each time it’s called.
- 반환하는 함수에는 매개변수가 없으며 호출될 때마다 값을 반환합니다. 
  
> To learn how functions can return other functions, see Function Types as Return Types.
- 함수가 다른함수를 반환하는 방법을 배우려면 "Function Types as Return Types"를 참조 하십시오

>The makeIncrementer(forIncrement:) function defines an integer variable called runningTotal, to store the current running total of the incrementer that will be returned.
- makeIncrementer(forIncrement:)함수는 반환될 증가분의 현재 누계를 저장하기 위해 runningTotal을 호출하도록 정의 하고 있습니다. 
 
> This variable is initialized with a value of 0.
- 이 변수는 0으로 초기화 됩니다.

>The makeIncrementer(forIncrement:) function has a single Int parameter with an argument label of forIncrement, and a parameter name of amount.
-  makeIncrementer(forIncrement:)함수는 forIncrement라는 아규먼트레이블을 갖고 amount라는 파라미터를 갖는 단일 매개변수가 있습니다.
 
> The argument value passed to this parameter specifies how much runningTotal should be incremented by each time the returned incrementer function is called.
- 이 매개변수에 전달된 아규먼트 레이블 값은 반환된 invrementer함수가 호출될 때마다 증가되어야 하는 양을 지정합니다.

> The makeIncrementer function defines a nested function called incrementer, which performs the actual incrementing.
- makeIncrementer함수는 실제 증가를 수행하라는 중첩함수를 정의 합니다.

> This function simply adds amount to runningTotal, and returns the result.
- 이 함수는 단순히 runningTotal에 값을 추가하고 결과를 반환합니다.

>When considered in isolation, the nested incrementer() function might seem unusual:
- 개별적으로 고려할 때 중첩된 incrementer()함수는 정상적이지 않다고 보일 수 있습니다.
```swift
func incrementer() -> Int {
    runningTotal += amount
    return runningTotal
}
````

>The incrementer() function doesn’t have any parameters, and yet it refers to runningTotal and amount from within its function body.
- incrementer()함수는 매개변수가 없지만 함수 본문 내에서 runnigTotal을 참조합니다.
 
> It does this by capturing a reference to runningTotal and amount from the surrounding function and using them within its own function body.
- 이것은 주변 함수에서 Total과 amount를 실행하는데에 대한 참조를 캡쳐하여 자체 기능을 본문 내에서 사용하여 이 작업을 수행할 수 있게 합니다.

> Capturing by reference ensures that runningTotal and amount don’t disappear when the call to makeIncrementer ends, and also ensures that runningTotal is available the next time the incrementer function is called.
- 참조를 통해 캡처하면 makeIncrementer함수 호출이 종료 될때 까지 runningTotal 과 amount가 사라지지 않음을 보장하고 다음에 incrementer함수가 호출될 때 사용할 수 있도록 합니다.

>NOTE
As an optimization, Swift may instead capture and store a copy of a value if that value isn’t mutated by a closure, and if the value isn’t mutated after the closure is created.
- 최적화를 위해 Swift는 값이 클로저에 의해 변경되지 않은 경우와 클로저가 생성된 후 값이 변경되지 않은 경우 값의 복사본을 캡처하고 저장할 수 있습니다.

>Swift also handles all memory management involved in disposing of variables when they’re no longer needed.
- 또한 스위프트는 더이상 필요하지 않을 때 변수를 처리하는 것과 관련된 모든 메모리 관리를 처리합니다.

>Here’s an example of makeIncrementer in action:
- 다음은 makeInvrementer 실행의 예입니다.
```swift
let incrementByTen = makeIncrementer(forIncrement: 10)
```
>This example sets a constant called incrementByTen to refer to an incrementer function that adds 10 to its runningTotal variable each time it’s called. Calling the function multiple times shows this behavior in action:
- 이 얘제는 호출 될 때마다 invrementByTen함수를 참조하runningTotal변수를 10씩 증가시키는 상수를 설정합니다. 함수를 여러번 호출하면 이 동작이 실제로 실행되는 것을 볼 수 있습니다.

```swift
incrementByTen()
// returns a value of 10
incrementByTen()
// returns a value of 20
incrementByTen()
// returns a value of 30
```
>If you create a second incrementer, it will have its own stored reference to a new, separate runningTotal variable:
- 두번째 invrementer를 생성하면 별도의 새로운 runningTotal변수에 대한 자체 저장 참조가 있습니다.
```swift
let incrementBySeven = makeIncrementer(forIncrement: 7)
incrementBySeven()
// returns a value of 7
```
>Calling the original incrementer (incrementByTen) again continues to increment its own runningTotal variable, and doesn’t affect the variable captured by incrementBySeven:
- 원래의 incrementer(incrementByTen)을 다시 호출하면 자체 runningTotal변수가 증가하여 incrementBySeven 캡처한 변수에는 영향을 주지 않습니다.
```swift
incrementByTen()
// returns a value of 40
```
>NOTE
>If you assign a closure to a property of a class instance, and the closure captures that instance by referring to the instance or its members, you will create a strong reference cycle between the closure and the instance. 
- 클래스 인스턴스의 타입에 클로저를 할당하고 클로저가 인스턴스 또는 해당 멤버를 참조하여 해당 인스턴스를 캡처하는 경우 클로저와 인스턴스 사이에 강한 참조 사이클주기를 생성합니다. 

>Swift uses capture lists to break these strong reference cycles. For more information, see Strong Reference Cycles for Closures.
- 스위프트는 이러한 강한 참조 사이클을 깨기 위해 캡처리스트를 사용합니다. 자세한 내용은 Strong Reference Cycles for Closures.을 참조하세요.
