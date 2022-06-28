# Closures

>Closures are self-contained blocks of functionality that can be passed around and used in your code.

클로저는 코드에서 전달되고 사용될 수 있는 자체 포함 기능 블록입니다.

>Closures in Swift are similar to blocks in C and Objective-C and to lambdas in other programming languages.

Swift의 클로저는 C와 Objective-C의 블럭과 다른 프로그래밍 언어의 람다(익명함수)와 유사합니다.

>Closures can capture and store references to any constants and variables from the context in which they’re defined. 

클로저는 정의된 문맥({ })에서 모든 상수와 변수에 대한 참조를 캡처하고 저장할 수 있습니다.

>This is known as `closing over` those constants and variables. 

이러한 상수와 변수를 `closing over` 라고 합니다. 

>Swift handles all of the memory management of capturing for you.

Swift는 캡처의 모든 메모리 관리를 처리합니다.

> NOTE
> Don’t worry if you aren’t familiar with the concept of capturing. 
> It’s explained in detail below in [Capturing Values]. 

캡처에 대한 개념이 생소하더라도 걱정하지 마십시오.
아래 [Capturing Values] 에서 자세히 다루도록 하겠습니다.
(값 캡처 : 원본 값이 사라져도 클로져의 body안에서 그 값을 활용할 수 있는  것.)

> Global and nested functions, as introduced in [Functions], are actually special cases of closures. 

[함수 (Functions)] 에서 소개한 전역과 중첩 함수는, 클로저의 특별한 케이스 입니다. 

<br>

> Closures take one of three forms:

클로저는 3가지 형태 중 하나를 취합니다:

> - Global functions are closures that have a name and don’t capture any values.

-전역 함수는 이름을 가지고 어떠한 값도 캡처하지 않는 클로저입니다.

```swift
func doSomething() {
    print("Somaker")
}
```

> - Nested functions are closures that have a name and can capture values from their enclosing function.

-중첩 함수는 이름을 가지고 둘러싼 함수로 부터 값을 캡처할 수 있는 클로저입니다.
(중첩 함수 : 다른 함수 안의 body에서 동작하는 함수)

```swift
func makeIncrementer(forIncrement amount: Int) -> () -> Int {
    var runningTotal = 0
    
    // 아래 함수가 중첩 함수!
    func incrementer() -> Int {
        // incrementer 함수는 매개변수, 프로퍼티로 runningTotal, amount를 갖고 있지 않음.
        // 그러나 값 캡처가 되었기 때문에 에러 없이 잘 돌아감!
        runningTotal += amount
        return runningTotal
    }
    return incrementer
}
```

> - Closure expressions are unnamed closures written in a lightweight syntax that can capture values from their surrounding context.

-클로저 표현식은 주변 문맥에서 값을 캡처할 수 있는 경량 구문으로 작성된 이름이 없는 클로저입니다.

```swift
let names = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in
    return s1 > s2
})
```

<br>

>Swift’s closure expressions have a clean, clear style, with optimizations that encourage brief, clutter-free syntax in common scenarios. 

Swift의 클로저 표현식은 일반 시나리오에서 간단하고, 깔끔한 구문을 장려하는 최적화를 통해 깔끔하고 명확한 스타일을 가지고 있습니다. 

>These optimizations include:

이러한 최적화에는 다음이 포함됩니다:

> - Inferring parameter and return value types from context

1. 문맥에서 파라미터와 반환값 타입 유추 

```swift
// func sorted(by areInIncreasingOrder: (Self.Element, Self.Element) throws -> Bool) rethrows -> [Self.Element]

// sorted(by:)의 by에서, 2개의 매개변수를 받고 있고, 반환 값은 Bool 이다.
// 또한 sorted 메서드를 호출한 배열 요소 값이 string인 것을 알 수 있다.
// 이 문맥에 따라 파라미터 값(String)과 반환값(Bool)을 없앨 수 있다.
// 반환 화살표 (->)와 파라미터의 이름을 둘러싼 소괄호도 생략할 수 있다.
// but!! 인자 값과 반환 타입을 생략할 수 있지만, 가독성과 코드의 모호성을 피하기 위해 타입을 명시할 수도 있음.

// 축약 전
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in
    return s1 > s2
})

// 축약 후
reversedNames = names.sorted(by: { (s1,s2) in
    return s1 > s2
})
```

> - Implicit returns from single-expression closures

2. 단일 표현식 클로저의 암시적 반환

```swift
// [함수] 아티클에서 단일 코드로 되어 있고 반환값이 명확하면 암시적으로 값을 반환해준다고 했다.
// 단일 표현 클로저에서도 return을 생략해도 됨.

// 축약 전
reversedNames = names.sorted(by: { (s1,s2) in
    return s1 > s2
})

// 축약 후
reversedNames = names.sorted(by: { (s1,s2) in
    s1 > s2
})
```

> - Shorthand argument names

3. 약식(축약) 인자 이름

```swift
// swift에서는 축약 인자를 제공해줌.
// 축약 인자 사용할 경우, 인자 명과 in 키워드를 삭제할 수 있음. 
// 축약 인자 사용할 경우, 인자 수와 타입은 함수 타입에서 유추됨.

// 축약 전
reversedNames = names.sorted(by: { (s1,s2) in
    s1 > s2
})

// 축약 후
reversedNames = names.sorted(by: { $0 > $1 })
```

> - Trailing closure syntax

4. 후행 클로저 구문

```swift
// 만약 함수의 마지막 인자로 클로저를 넣고 그 클로저가 길다면 후위 클로저를 사용할 수 있음

// 축약 전
reversedNames = names.sorted(by: { $0 > $1 })

// 축약 후
reversedNames = names.sorted() { $0 > $1 }
```

## Closure Expressions
>Nested functions, as introduced in Nested Functions, are a convenient means of naming and defining self-contained blocks of code as part of a larger function. 

[Nested Functions]에서 소개된 중첩 함수는 더 큰 함수에 부분으로 자체 포함된 코드 블럭의 이름을 지정하고 정의하기 편리한 수단입니다. 

>However, it’s sometimes useful to write shorter versions of function-like constructs without a full declaration and name.

그러나, 완전한 선언과 이름없이 함수와 유사한 구조의 짧은 버전을 작성하는 것이 때때로 유용합니다. 

>This is particularly true when you work with functions or methods that take functions as one or more of their arguments.

함수를 하나 이상의 인자로 사용하는 함수 또는 메서드로 작업할 때 특히 그렇습니다.

>Closure expressions are a way to write inline closures in a brief, focused syntax. 

클로저 표현식은 간단하고 집중적인 구문으로 인라인 클로저로 작성하는 방법입니다. 

>Closure expressions provide several syntax optimizations for writing closures in a shortened form without loss of clarity or intent. 

클로저 표현식은 명확성이나 의도를 잃지 않고 짧은 형태로 클로저를 작성 하기위한 몇가지 구문 최적화를 제공합니다.

>The closure expression examples below illustrate these optimizations by refining a single example of the sorted(by:) method over several iterations, 
>each of which expresses the same functionality in a more succinct way.

클로저 표현식은 명확성이나 의도를 잃지 않고 짧은 형태로 클로저를 작성 하기 위한 몇가지 구문 최적화를 제공합니다,
각 예제는 동일한 기능을 보다 간결한 방식으로 표현합니다.

### The Sorted Method

>Swift’s standard library provides a method called sorted(by:), which sorts an array of values of a known type, based on the output of a sorting closure that you provide. 

Swift의 표준 라이브러리는 사용자가 제공하는 정렬 클로저의 출력을 기반으로 알려진 타입의 값 배열을 정렬하는 sorted(by:) 라는 메서드를 제공합니다. 

>Once it completes the sorting process, the sorted(by:) method returns a new array of the same type and size as the old one, with its elements in the correct sorted order. 

정렬 프로세스가 완료되면 sorted(by:) 메서드는 원본 배열과 같은 타입과 같은 크기의 올바르게 정렬된 요소의 새로운 배열로 반환합니다.

>The original array isn’t modified by the sorted(by:) method.

기존 배열은 sorted(by:) 메서드로 수정되지 않습니다.

>The closure expression examples below use the sorted(by:) method to sort an array of String values in reverse alphabetical order. 

아래 예제의 클로저 표현식은 알파벳 역순으로 String 값의 배열을 정렬하기 위해 sorted(by:) 메서드를 사용합니다. 

>Here’s the initial array to be sorted:

다음은 정렬하기 위한 초기화 배열입니다:

```swift
let names = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
```

>The sorted(by:) method accepts a closure that takes two arguments of the same type as the array’s contents, and returns a Bool value to say whether the first value should appear before or after the second value once the values are sorted. 

sorted(by:) 메서드는 배열 내용과 동일한 타입의 두 인자를 사용하는 클로저를 허용하고 값이 정렬된 후 첫번째 값이 두번째 값의 앞 또는 뒤에 표시되어야 하는지 여부를 나타내는 Bool 값을 반환합니다.

>The sorting closure needs to return true if the first value should appear before the second value, and false otherwise.

정렬 클로저는 첫번째 값이 두번째 값 앞에 나타나야 하는 경우 true 를 반환하고 그렇지 않으면 false 를 반환해야 합니다.

>This example is sorting an array of String values, and so the sorting closure needs to be a function of type (String, String) -> Bool.

이 예제는 String 값의 배열을 정렬하고 정렬 클로저는 (String, String) -> Bool 타입의 함수를 필요로 합니다.

>One way to provide the sorting closure is to write a normal function of the correct type, and to pass it in as an argument to the sorted(by:) method:

정렬 클로저를 제공하는 한가지 방법은 올바른 타입의 일반 함수를 작성하고 sorted(by:) 메서드에 인자로 전달하는 것입니다:


```swift
func backward(_ s1: String, _ s2: String) -> Bool {
    return s1 > s2
}
var reversedNames = names.sorted(by: backward)
// reversedNames is equal to ["Ewa", "Daniella", "Chris", "Barry", "Alex"]
```

>If the first string (s1) is greater than the second string (s2), the backward(_:_:) function will return true, indicating that s1 should appear before s2 in the sorted array. 

첫번째 문자열 (s1)이 두번째 문자열 (s2)보다 크다면 backward(_:_:) 함수는 true 를 반환하고 이것은 정렬된 배열에 s1 은 s2 전에 나타납니다.

>For characters in strings, “greater than” means “appears later in the alphabet than”. 

문자열의 문자가 "더 크다"는 "알파벳 순으로 더 뒤에 나타난다"는 의미입니다.

>This means that the letter "B" is “greater than” the letter "A", and the string "Tom" is greater than the string "Tim". 

이것은 문자 B 는 문자 A 보다 "더 크다"이고 문자열 "Tom" 은 문자열 "Tim" 보다 더 큽니다. 

>This gives a reverse alphabetical sort, with "Barry" being placed before "Alex", and so on.

알파벳 역순으로 정렬될 때 "Barry" 는 "Alex" 보다 앞에 위치합니다.

>However, this is a rather long-winded way to write what is essentially a single-expression function (a > b). 

그러나 이것은 본질적으로 단일 표현식 함수 (a > b)를 작성하는 다소 긴 방식입니다.

>In this example, it would be preferable to write the sorting closure inline, using closure expression syntax.

이 예제에서는 클로저 표현식 구문을 사용하여 정렬 클로저를 인라인으로 작성하는 것이 좋습니다.

### Closure Expression Syntax

> Closure expression syntax has the following general form:

클로저 표현구는 아래와 같이 일반적인 형태를 가지고 있습니다:

```swift
{ (parameters) -> return type in
    statements
}
```

> The parameters in closure expression syntax can be in-out parameters, but they can’t have a default value. 

클로저 표현구의 파라미터 는 in-out 파라미터 일 수 있지만 기본값을 가질 수 없습니다.

> Variadic parameters can be used if you name the variadic parameter. 

가변 파라미터의 이름을 지정하면 가변 파라미터를 사용할 수 있습니다.

> Tuples can also be used as parameter types and return types.

튜플은 파라미터 타입과 반환 타입으로 사용될 수도 있습니다.

> The example below shows a closure expression version of the backward(_:_:) function from above:

아래 예제는 위에서 backward(_:_:) 함수의 클로저 표현 버전입니다:

```swift
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in
    return s1 > s2
})
```

>Note that the declaration of parameters and return type for this inline closure is identical to the declaration from the backward(_:_:) function. 

이 인라인 클로저를 위한 파라미터와 반환 타입의 선언은 backward(_:_:) 함수에서 선언한 것과 동일합니다. 

>In both cases, it’s written as (s1: String, s2: String) -> Bool. 

두 경우 모두 (s1: String, s2: String) -> Bool 로 작성합니다.

>However, for the inline closure expression, the parameters and return type are written inside the curly braces, not outside of them.

그러나 인라인 클로저 표현식을 위한 파라미터와 반환 타입은 중괄호 바깥이 아닌 안에 작성합니다.

>The start of the closure’s body is introduced by the in keyword. 

클로저의 바디의 시작은 in 키워드로 시작합니다

>This keyword indicates that the definition of the closure’s parameters and return type has finished, and the body of the closure is about to begin.

이 키워드는 클로저의 파라미터와 리턴 타입 정의가 끝남을 나타내며 클로저의 바디가 시작함을 나타냅니다.

>Because the body of the closure is so short, it can even be written on a single line:

클로저의 바디가 너무 짧기 때문에 한줄로 작성할 수 있습니다:

```swift
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in return s1 > s2 } )
```

> This illustrates that the overall call to the sorted(by:) method has remained the same. 

이것은 sorted(by:) 메서드에 대한 전체 호출이 동일하게 유지되었음을 보여줍니다.

> A pair of parentheses still wrap the entire argument for the method. 

소괄호는 여전히 메서드의 전체 인자를 둘러싸고 있습니다. 

> However, that argument is now an inline closure.
그러나 인자는 이제 인라인 클로저입니다.

### Inferring Type From Context

>Because the sorting closure is passed as an argument to a method, Swift can infer the types of its parameters and the type of the value it returns. 

정렬 클로저는 메서드에 인자로 전달되기 때문에 Swift는 파라미터 타입과 반환되는 값의 타입을 유추할 수 있습니다.

>The sorted(by:) method is being called on an array of strings, so its argument must be a function of type (String, String) -> Bool. 

sorted(by:) 메서드는 문자열 배열에서 호출되므로 인자는 (String, String) -> Bool 타입의 함수이어야 합니다.

>This means that the (String, String) and Bool types don’t need to be written as part of the closure expression’s definition. 

이는 (String, String) 과 Bool 타입을 클로저 표현식 정의에 일부러 작성할 필요가 없음을 의미합니다.

>Because all of the types can be inferred, the return arrow (->) and the parentheses around the names of the parameters can also be omitted:

모든 타입은 유추할 수 있기 때문에 반환 화살표 (->)와 파라미터의 이름을 둘러싼 소괄호를 생략할 수 있습니다:

```swift
reversedNames = names.sorted(by: { s1, s2 in return s1 > s2 } )
```

>It’s always possible to infer the parameter types and return type when passing a closure to a function or method as an inline closure expression. 

함수나 메서드에 클로저를 인라인 클로저 표현식으로 전달할 때 항상 파라미터 타입과 반환 타입을 유추할 수 있습니다.

>As a result, you never need to write an inline closure in its fullest form when the closure is used as a function or method argument.

결과적으로 클로저가 함수 또는 메서드 인자로 사용될 때 완전한 형태로 인라인 클로저를 작성할 필요가 없습니다.

>Nonetheless, you can still make the types explicit if you wish, and doing so is encouraged if it avoids ambiguity for readers of your code. 

그럼에도 불구하고 원하는 경우 타입을 명시적으로 만들 수 있으며 코드를 읽는 자가 모호성을 피할 수 있다면 그렇게 하는 것이 좋습니다.

>In the case of the sorted(by:) method, the purpose of the closure is clear from the fact that sorting is taking place, and it’s safe for a reader to assume that the closure is likely to be working with String values, because it’s assisting with the sorting of an array of strings.

sorted(by:) 메서드의 경우 정렬이 발생한다는 사실에서 클로저의 목적이 명확하며 문자열 배열의 정렬을 지원하기 때문에 코드를 읽는 사람이 클로저가 String 값으로 작동할 가능성이 있다고 가정하는 것이 안전합니다.

### Implicit Returns from Single-Expression Closures

>Single-expression closures can implicitly return the result of their single expression by omitting the return keyword from their declaration, as in this version of the previous example:

단일 표현 클로저 (Single-expression closures)는 이전 예제에서 return 키워드를 생략하여 단일 표현식으로 암시적으로 값을 반환할 수 있습니다:

```swift
reversedNames = names.sorted(by: { s1, s2 in s1 > s2 } )
```

>Here, the function type of the sorted(by:) method’s argument makes it clear that a Bool value must be returned by the closure. 

여기서 sorted(by:) 메서드의 인자의 함수 타입은 클로저에서 Bool 값이 반환되어야 하기 때문에 명확합니다

>Because the closure’s body contains a single expression (s1 > s2) that returns a Bool value, there’s no ambiguity, and the return keyword can be omitted.

클로저의 바디에 Bool 값을 반환하는 단일 표현식 (s1 > s2)가 포함되므로 모호하지 않고 return 키워드를 생략할 수 있습니다.

### Shorthand Argument Names
> Swift automatically provides shorthand argument names to inline closures, which can be used to refer to the values of the closure’s arguments by the names $0, $1, $2, and so on.

Swift는 인라인 클로저에 $0, $1, $2 등 클로저의 인자값으로 참조하는데 사용할 수 있는 자동적으로 짧은 인자 이름 (shorthand argument names)을 제공합니다.

>If you use these shorthand argument names within your closure expression, you can omit the closure’s argument list from its definition. 

클로저 표현식에 이런 짧은 인자 이름을 사용한다면 선언에 클로저의 인자 목록을 생략할 수 있고 짧은 인자 이름의 수와 타입은 함수 타입에서 유추됩니다.

>The type of the shorthand argument names is inferred from the expected function type, and the highest numbered shorthand argument you use determines the number of arguments that the closure takes. 

클로저 표현식에 이런 짧은 인자 이름을 사용한다면 선언에 클로저의 인자 목록을 생략할 수 있고 짧은 인자 이름의 수와 타입은 함수 타입에서 유추됩니다.

>The in keyword can also be omitted, because the closure expression is made up entirely of its body:

클로저 표현식이 전체 바디로 구성되기 때문에 in 키워드를 생략할 수도 있습니다:

```swift
reversedNames = names.sorted(by: { $0 > $1 } )
```

>Here, $0 and $1 refer to the closure’s first and second String arguments. 

여기서 $0 와 $1 은 클로저의 첫번째와 두번째 String 인자를 참조합니다.

>Because $1 is the shorthand argument with highest number, the closure is understood to take two arguments. 

$1 이 짧은 인자에서 가장 높은 숫자이므로 클로저는 2개의 인자가 있다고 이해합니다.

>Because the sorted(by:) function here expects a closure whose arguments are both strings, the shorthand arguments $0 and $1 are both of type String.

여기서 sorted(by:) 함수는 인자가 모두 문자열인 클로저로 기대하므로 짧은 인자 $0 과 $1 은 모두 타입 String 입니다.

### Operator Methods
> There’s actually an even shorter way to write the closure expression above. 

실제로 위의 클로저 표현식을 더 짧게 작성하는 방법이 있습니다. 

> Swift’s String type defines its string-specific implementation of the greater-than operator (>) as a method that has two parameters of type String, and returns a value of type Bool. 

Swift의 String 타입은 보다 큰 연산자 (>)의 문자열 별 구현을 String 타입의 파라미터 2개가 있는 메서드로 정의하고 Bool 타입의 값을 반환합니다.

> This exactly matches the method type needed by the sorted(by:) method. 

이것은 sorted(by:) 메서드에 필요한 메서드 타입과 정확하게 일치합니다.

> Therefore, you can simply pass in the greater-than operator, and Swift will infer that you want to use its string-specific implementation:

따라서 간단하게 보다 큰 연산자를 전달할 수 있고 Swift는 문자열 특정 구현을 사용하기 원한다고 유추합니다:

```swift
reversedNames = names.sorted(by: >)
```

> For more about operator methods, see [Operator Methods].

자세한 내용은 [Operator Methods] 를 참고 바랍니다.