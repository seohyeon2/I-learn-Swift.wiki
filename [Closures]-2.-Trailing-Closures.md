> # Trailing Closures
- 후행 클로저

>If you need to pass a closure expression to a function as the function’s final argument and the closure expression is long, it can be useful to write it as a trailing closure instead.
- 클로저 표현식을 함수의 최종인수로 함수에 전달해야 하고 클로저 표현식이 긴 경우에는 후행 클로저로 작성하는 것이 유용할 수 있습니다.
 
>You write a trailing closure after the function call’s parentheses, even though the trailing closure is still an argument to the function.
- 후행클로저가 여전히 함수에 대한 인수임에도 불구하고 함수를 호출하는 괄호 뒤에후행 클로저를 쓸 수 있습니다
 
> When you use the trailing closure syntax, you don’t write the argument label for the first closure as part of the function call.
- 후행클로저 구문을 사용할 때 함수 호출의 일부로 첫 번째 클로저에 대한 인수 레이블을 작성하지 않습니다. 
 
>A function call can include multiple trailing closures; however, the first few examples below use a single trailing closure.
- 함수의 호출에는 여러개의 후행 클로저가 포함될 수 있습니다. 그러나 아래의 처음 몇가지 예에서는 단일 후행클로저를 사용합니다.
```swift
func someFunctionThatTakesAClosure(closure: () -> Void) {
    // function body goes here
}

// Here's how you call this function without using a trailing closure:

someFunctionThatTakesAClosure(closure: {
    // closure's body goes here
})

// Here's how you call this function with a trailing closure instead:

someFunctionThatTakesAClosure() {
    // trailing closure's body goes here
}
```
>The string-sorting closure from the Closure Expression Syntax section above can be written outside of the sorted(by:) method’s parentheses as a trailing closure:
- 위의 클로저 표현식 구문섹션의 문자열 정렬 클로저는 sorted(by:)메서드의 괄호 외부에 후행 클로저로 작성할 수 있습니다.

```swift
reversedNames = names.sorted() { $0 > $1 }
```
>If a closure expression is provided as the function’s or method’s only argument and you provide that expression as a trailing closure, you don’t need to write a pair of parentheses () after the function or method’s name when you call the function:
- 클로저 표현식이 함수 또는 메서드의 유일한 인수로 제공되고 해당 표현식을 후행 클로저로 제공하면 함수를 호출할 때 함수 또는 메소드 이름 뒤에 한쌍의 괄호를 작성할 필요가 없습니다.
```swift
reversedNames = names.sorted { $0 > $1 }
```

>Trailing closures are most useful when the closure is sufficiently long that it isn’t possible to write it inline on a single line.
- 후행 클로저는 클로저가 너무 길어서 한줄에 인라인으로 작성할 수 없을 때 가장 유용합니다.

> As an example, Swift’s Array type has a map(_:) method, which takes a closure expression as its single argument.
- 예를 들어, 스위프트의 배열타입에는 map(_:)메서드가 단일 인수로 클로저 표현식을 사용합니다.

> The closure is called once for each item in the array, and returns an alternative mapped value (possibly of some other type) for that item.
- 클로저는 배열의 각 항목에 대해 한번 호출되고 해당 항목에 대해 대체 매핑된 값(다른 타입일 수 있음)을 반환합니다.
  
> You specify the nature of the mapping and the type of the returned value by writing code in the closure that you pass to map(_:).
- 매핑의 특성 및 반환된 값의 타입은 매핑에 전달하는 코드에 작성하여 지정할 수 있습니다.

>After applying the provided closure to each array element, the map(_:) method returns a new array containing all of the new mapped values, in the same order as their corresponding values in the original array.
- 제공된 클로저를 각 배열 요소에 적용한후, map(_:)메서드는 새롭게 매핑된 값을 모두 포함하는 새 배열을 원래 배열의 해당 값과 동일한 순서로 반환합니다.

>Here’s how you can use the map(_:) method with a trailing closure to convert an array of Int values into an array of String values.
- 여기 map(_")메서드를 후행클로저를 사용해서 정수값의 배열을 문자열값의 배열로 바꾸는 방법입니다.

>The array [16, 58, 510] is used to create the new array ["OneSix", "FiveEight", "FiveOneZero"]:
- `[16, 58, 510]`배열은 새로운 배열 `["OneSix", "FiveEight", "FiveOneZero"]`을 만들기 위해 사용됩니다.
```swift
let digitNames = [
    0: "Zero", 1: "One", 2: "Two",   3: "Three", 4: "Four",
    5: "Five", 6: "Six", 7: "Seven", 8: "Eight", 9: "Nine"
]

let numbers = [16, 58, 510]
```

>The code above creates a dictionary of mappings between the integer digits and English-language versions of their names.
- 위의 코드는 정수 숫자와 이름의 영어 버전 간의 매핑 딕셔너리를 만듭니다.
 
> It also defines an array of integers, ready to be converted into strings.
- 또한 문자열로 변환할 준비가 된 정수 배열을 정의 합니다.

>You can now use the numbers array to create an array of String values, by passing a closure expression to the array’s map(_:) method as a trailing closure:
- 이제 숫자배열을 사용하여 클로저 표현식을 후행 클로저로 전달하여 문자열 값 배열을 생성 할 수 있습니다. 
```swift
let strings = numbers.map { (number) -> String in
    var number = number
    var output = ""
    repeat {
        output = digitNames[number % 10]! + output
        number /= 10
    } while number > 0
    return output
}
// strings is inferred to be of type [String]
// its value is ["OneSix", "FiveEight", "FiveOneZero"]
```
>The map(_:) method calls the closure expression once for each item in the array. 
- 이 map(_:)메서드는 배열의 각 항목에 대해 클로저 식을 한번 호출 합니다.

>You don’t need to specify the type of the closure’s input parameter, number, because the type can be inferred from the values in the array to be mapped.
- 매핑할 배열의 값에서 타입을 유추할 수 있으므로 클로저의 입력 매개변수 number의 타입을 지정할 필요가 없습니다.

>In this example, the variable number is initialized with the value of the closure’s number parameter, so that the value can be modified within the closure body. (The parameters to functions and closures are always constants.) 
- 이 예에서 변수number는 클로저의 매개변수값으로 초기화 되므로 클로저 본문 내에서 값을 수정할 수 있습니다.(함수와 클로저에 대한 매개변수는 항상 상수 입니다.)

>The closure expression also specifies a return type of String, to indicate the type that will be stored in the mapped output array.
- 클로저의 표현식은 매핑된 반환 배열의 저장되는 타입을 나타내기 위해 반환 타입 String을 지정 합니다.

>The closure expression builds a string called output each time it’s called.
- 클로저 표현식이 호출되어 빌드 될 때마다 string값이 반환 되어 집니다.

> It calculates the last digit of number by using the remainder operator (number % 10), and uses this digit to look up an appropriate string in the digitNames dictionary.
- number배열의 나머지 연산자를(number % 10) 사용하여 마지막 자릿수를 계산하고 이 자릿수를 사용하여 사전에서 적절한 문자열을 찾습니다. 

> The closure can be used to create a string representation of any integer greater than zero.
- 클로저는 0보다 큰 정수의 문자열을 표현하는데 사용할 수 있습니다.

>NOTE
The call to the digitNames dictionary’s subscript is followed by an exclamation point (!), because dictionary subscripts return an optional value to indicate that the dictionary lookup can fail if the key doesn’t exist.
- 딕셔너리의 서브스크립트 호출에는 뒤에 느낌표(!)를 붙여줍니다. 딕셔너리의 서브스크립트는 키 값이 존재하지 않는 경우 사전조회가 실패할 수 있음을 나타내는 옵셔널 값을 반환하기 때문입니다.

>In the example above, it’s guaranteed that number % 10 will always be a valid subscript key for the digitNames dictionary, and so an exclamation point is used to force-unwrap the String value stored in the subscript’s optional return value.
- 위의 예에서 딕셔너리의 유효한 서브스크립트가 항상 보장되므로 느낌표는 서브스크립트의 선택적 반환 값에 저장된 값을 강제 언래핑 해주기 위해 사용됩니다.

>The string retrieved from the digitNames dictionary is added to the front of output, effectively building a string version of the number in reverse. (The expression number % 10 gives a value of 6 for 16, 8 for 58, and 0 for 510.)
- digitNames딕셔너리에서 검색된 문자열은 숫자의 순서와는 반대로 추가 되어 집니다.
(표현식이 나머지 값을 나타내기 때문)

>The number variable is then divided by 10. Because it’s an integer, it’s rounded down during the division, so 16 becomes 1, 58 becomes 5, and 510 becomes 51.
- 그런 다음 number변수를 10으로 나눕니다. 정수이기 때문에 나눗셈을 통해 자릿수가 내려가기 때문입니다. 16은 1, 58은 5 그리고 510은 51이 됩니다.

>The process is repeated until number is equal to 0, at which point the output string is returned by the closure, and is added to the output array by the map(_:) method.
- 프로세스는 number의 값이 0이 될때 까지 반복되며, 이때 문자열은 클로저에 의해 반환되고 map(_:)메서드에 의해 출력 배열에 추가됩니다.

>The use of trailing closure syntax in the example above neatly encapsulates the closure’s functionality immediately after the function that closure supports, without needing to wrap the entire closure within the map(_:) method’s outer parentheses.
- 위의 예에서 map(_:)후행 클로저 구문을 사용하면 메서드의 외부 괄호 안에 전체 클로저를 래핑할 필요없이 클로저가 지원하는 기능 바로 뒤에 클로저의 기능을 깔끔하게 캡슐화 할 수 있습니다.

>If a function takes multiple closures, you omit the argument label for the first trailing closure and you label the remaining trailing closures.
- 함수가 여러 클로저를 사용하는 경우 첫 번째 후행 클로저에 대한 인수 레이블을 생략하고 나머지 후행 클로저에 레이블을 지정합니다.

>For example, the function below loads a picture for a photo gallery:
- 예를들어 아래의 함수는 사진 갤러리용 사진을 로드합니다.
```swift
func loadPicture(from server: Server, completion: (Picture) -> Void, onFailure: () -> Void) {
    if let picture = download("photo.jpg", from: server) {
        completion(picture)
    } else {
        onFailure()
    }
}
```
>When you call this function to load a picture, you provide two closures. 
- 이 함수를 호출하여 그림을 로드할 때 두개의 클로저를 제공합니다.

>The first closure is a completion handler that displays a picture after a successful download.
- 첫 번째 클로저는 성공적인 다운로드 후 그림을 표시하는 컴플리션 핸들러 입니다.
 
> The second closure is an error handler that displays an error to the user.
- 두 번째 클로저는 사용자에게 오류를 표시하는 에러 핸들러입니다.
```swift
loadPicture(from: someServer) { picture in
    someView.currentPicture = picture
} onFailure: {
    print("Couldn't download the next picture.")
}
```
>In this example, the loadPicture(from:completion:onFailure:) function dispatches its network task into the background, and calls one of the two completion handlers when the network task finishes.
- 이 예제에서 loadPicture(from:completion:onFailure:) 함수는 네트워크 작업을 백그라운드로 디스패치 하고 네트워크 작업이 완료되면 두개의 컴플리션 핸들러 중 하나를 호출합니다.

>Writing the function this way lets you cleanly separate the code that’s responsible for handling a network failure from the code that updates the user interface after a successful download, instead of using just one closure that handles both circumstances.
- 이 방법으로 함수를 작성하면 두 상황을 모두 처리하는 하나의 클로저를 사용하는 대신 성공적인 다운로드 후 사용자 인터페이스를 업데이트 하는 코드에서 네트워크 오류 처리를 담당하는 코드를 명확하게 분리할 수 있습니다.

>NOTE
Completion handlers can become hard to read, especially when you have to nest multiple handlers. An alternate approach is to use asynchronous code, as described in Concurrency.
- 여러개의 핸들러를 중첩해야하는 경우 컴플리션 핸들러를 읽기 어려울 수 있습니다. 다른 접근 방식은 동시성에 설명된 대로 비동기 코드를 사용하는 것 입니다.