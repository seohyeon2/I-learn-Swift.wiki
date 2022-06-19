## Customizing Initialization(Initialization 사용자정의)

> You can customize the initialization process with input parameters and optional property types, or by assigning constant properties during initialization, as described in the following sections.

다음 섹션에 설명된 대로 입력 매개변수 및 선택적 속성 유형을 사용하거나 초기화 중 상수 속성에 할당하여 초기화 프로세스를 사용자 지정할 수 있습니다.

### Initialization Parameters(초기화 매개변수)

> You can provide initialization parameters as part of an initializer’s definition, to define the types and names of values that customize the initialization process. 

초기화 매개변수를 초기화 정의의 일부로 제공하여 초기화 프로세스를 사용자 지정하는 값의 유형과 이름을 정의할 수 있습니다.

> Initialization parameters have the same capabilities and syntax as function and method parameters.

초기화 매개변수는 기능 및 메소드 매개변수와 동일한 기능 및 구문을 갖습니다.

> The following example defines a structure called Celsius, which stores temperatures expressed in degrees Celsius.

다음 예제는 섭씨 온도로 표시된 온도를 저장하는 섭씨 라는 구조를 정의 합니다.

> The Celsius structure implements two custom initializers called `init(fromFahrenheit:)` and `init(fromKelvin:)`, which initialize a new instance of the structure with a value from a different temperature scale:

> The Celsius structure implements two custom initializers called init(fromFahrenheit:) and init(fromKelvin:)

섭씨 구조체는 `init(fromFahrenheit:)` 및 `init(fromKelvin:)`이라는 두 개의 사용자 정의 이니셜라이저를 구현 합니다.

> which initialize a new instance of the structure with a value from a different temperature scale:

이 이니셜라이저는 다른 온도 척도의 값으로 구조체의 새 인스턴스를 초기화합니다.

```swift
struct Celsius {
    var temperatureInCelsius: Double
    init(fromFahrenheit fahrenheit: Double) {
        temperatureInCelsius = (fahrenheit - 32.0) / 1.8
    }
    init(fromKelvin kelvin: Double) {
        temperatureInCelsius = kelvin - 273.15
    }
}
let boilingPointOfWater = Celsius(fromFahrenheit: 212.0)
// boilingPointOfWater.temperatureInCelsius is 100.0
let freezingPointOfWater = Celsius(fromKelvin: 273.15)
// freezingPointOfWater.temperatureInCelsius is 0.0
```

> The first initializer has a single initialization parameter with an argument label of` fromFahrenheit` and a parameter name of fahrenheit. 

첫 번째 이니셜라이저는 `fromFahrenheit`의 인수 레이블과 화씨의 매개변수 이름을 가진 단일 초기화 매개변수를 갖습니다.

> The second initializer has a single initialization parameter with an argument label of `fromKelvin` and a parameter name of `kelvin`.

두 번째 이니셜라이저는 `fromKelvin`의 인수 레이블과 `kelvin`의 매개변수 이름을 가진 단일 초기화 매개변수를 갖습니다.

> Both initializers convert their single argument into the corresponding Celsius value and store this value in a property called `temperatureInCelsius`.

두 이니셜라이저는 단일 인수를 해당하는 섭씨 값으로 반환하고 이 값을 `temperatureInCelsius`라는 속성에 저장 합니다.

### Parameter Names and Argument Labels(매개변수 이름 및 인수 레이블)

> As with function and method parameters, initialization parameters can have both a parameter name for use within the initializer’s body and an argument label for use when calling the initializer.

함수 및 메서드 매개변수와 마찬가지로 초기화 매개변수는 초기화 본체 내에서 사용할 매개변수 이름과 초기화 호출 시 사용할 인수 레이블을 모두 가질 수 있습니다.

> However, initializers don’t have an identifying function name before their parentheses in the way that functions and methods do. 

그러나 이니셜라이저는 함수와 메서드처럼 괄호 앞에 식별 함수 이름이 없습니다.

> Therefore, the names and types of an initializer’s parameters play a particularly important role in identifying which initializer should be called.

따라서 이니셜라이저 매개변수의 이름과 유형은 호출해야 하는 이니셜라이저를 식별하는데 특히 중요한 역활을 합니다

> Because of this, `Swift` provides an automatic argument label for every parameter in an initializer if you don’t provide one.

이 때문에 `Swift`는 초기화를 제공하지 않는 경우 초기화의 모든 매개변수에 대해 자동 인수 레이블을 제공 합니다.

> The following example defines a structure called `Color`, with three constant properties called red, green, and blue.

다음 예제에서는 빨강, 녹생 및 파랑이라는 세 가지 상수 속성이 있는 `Color`라는 구조를 정의 합니다.

> These properties store a value between `0.0` and `1.0` to indicate the amount of red, green, and blue in the color.

이러한 속성은 `0.0`에서 `1.0` 사이의 값을 저장하여 색상의 빨강, 녹색 및 파랑의 양을 나타냅니다.

> `Color` provides an initializer with three appropriately named parameters of type `Double` for its red, green, and blue components. 

`Color`는 빨강, 녹색 및 파랑 구성 요소에 대해 `Double` 유형의 적절하게 명명된 매개 변수 세 개를 이니셜라이저 제공 합니다.

> `Color` also provides a second initializer with a single white parameter, which is used to provide the same value for all three color components.

`Color`는 또한 세 가지 색상 구성 요소 모두에 동일한 값을 제공하는 데 사용되는 단일 흰색 매개변수가 있는 두번째 이니셜라이저를 제공 합니다.

```swit
struct Color {
    let red, green, blue: Double
    init(red: Double, green: Double, blue: Double) {
        self.red   = red
        self.green = green
        self.blue  = blue
    }
    init(white: Double) {
        red   = white
        green = white
        blue  = white
    }
}
```
> Both initializers can be used to create a new `Color` instance, by providing named values for each initializer parameter:

두 초기화 모두 각 초기화 매개변수에 대해 명명된 값을 제공하여 새 `Color` 인스턴스를 생성하는 데 사용할 수 있습니다.

```swift
let magenta = Color(red: 1.0, green: 0.0, blue: 1.0)
let halfGray = Color(white: 0.5)
```

> Note that it isn’t possible to call these initializers without using argument labels.

인수 레이블을 사용하지 않고 이러한 이니셜라이저를 호출하는 불가능 합니다.

> Argument labels must always be used in an initializer if they’re defined, and omitting them is a compile-time error:

인수 레이블은 정의된 경우 항상 이니셜라이저에서 사용해야 하며 생략하면 컴파일 타임 오류가 발생 합니다.

```swift
let veryGreen = Color(0.0, 1.0, 0.0)
// this reports a compile-time error - argument labels are required
```

### Initializer Parameters Without Argument Labels(인수 레이블이 없는 초기화 매개변수)

> If you don’t want to use an argument label for an initializer parameter, write an underscore `(_)` instead of an explicit argument label for that parameter to override the default behavior.

이니셜라이저 매개변수에 이니셜라이저 파라미터 레이블을 사용하지 않으려면 해당 매개변수에 대한 명시적 주제레이블 대신 밑줄`(_)`을 작성하여 기본 동작을 재정의 하세요.

> Here’s an expanded version of the Celsius example from Initialization Parameters above, with an additional initializer to create a new Celsius instance from a `Double` value that’s already in the Celsius scale:

다음은 위의 초기화 매개변수에 있는 섭씨 예제의 확장된 버전으로, 이미 섭씨 눈금에 있는 `Double`값에서 새섭씨 인스턴스를 생성하는 추가 이니셜라이저가 있습니다.

```swift
struct Celsius {
    var temperatureInCelsius: Double
    init(fromFahrenheit fahrenheit: Double) {
        temperatureInCelsius = (fahrenheit - 32.0) / 1.8
    }
    init(fromKelvin kelvin: Double) {
        temperatureInCelsius = kelvin - 273.15
    }
    init(_ celsius: Double) {
        temperatureInCelsius = celsius
    }
}
let bodyTemperature = Celsius(37.0)
// bodyTemperature.temperatureInCelsius is 37.0
```

> The initializer call Celsius`(37.0)` is clear in its intent without the need for an argument label. It’s therefore appropriate to write this initializer as `init(_ celsius: Double)` so that it can be called by providing an unnamed `Double` value.

이니셜라이저 호출 섭씨`(37.0)`는 인수 레이블 없이도 의도가 명확합니다. 

따라서 이니셜라이저 `init(_ celsius: Double)`로 작성하여 명명되지 않은 `Double`값을 제공하여 호출할 수 있도록 하는 것이 적절 합니다.

### Optional Property Types(선택적 속성 유형)

> If your custom type has a stored property that’s logically allowed to have “no value”—perhaps because its value can’t be set during initialization, or because it’s allowed to have “no value” at some later point—declare the property with an optional type.

사용자 정의 유형에 "값 없음"이 논리적으로 허용되는 저장 속성이 있는 경우(아마도 초기화 중에 값을 설정할 수 없거나 나중에 어느 시정에서 "값 있음"이 허용되기 때문에 선택적 유형이라고 합니다.

> Properties of optional type are automatically initialized with a value of `nil`, indicating that the property is deliberately intended to have “no value yet” during initialization.

선택적 유형의 속성은 `nil` 값으로 자동으로 초기화되며, 이는 초기화 중에 속성이 의도적으로 "아직 값이 없음"으로 의도 되었음을 나타냅니다.

> The following example defines a class called SurveyQuestion, with an optional String property called response:

다음 예제에서는 `response`이라는 선택적 `String` 속성을 사용하여 `SuveryQuestion`이라는 클래스를 정의 합니다.

```swift
class SurveyQuestion {
    var text: String
    var response: String?
    init(text: String) {
        self.text = text
    }
    func ask() {
        print(text)
    }
}
let cheeseQuestion = SurveyQuestion(text: "Do you like cheese?")
cheeseQuestion.ask()
// Prints "Do you like cheese?"
cheeseQuestion.response = "Yes, I do like cheese."
```

> The response to a survey question can’t be known until it’s asked, and so the response property is declared with a type of `String?`, or `“optional String”`. It’s automatically assigned a default value of `nil`,

설문조사 질문에 대한 응답은 질문을 받을 때까지 알 수 없으므로 응답 속성은 `String?` 또는 `Optional String` 유형으로 선언 됩니다. 기본값 `nil`이 자동으로 할당 됩니다.

>  meaning “no string yet”, when a new instance of `SurveyQuestion` is initialized.

`SurveyQuestion`의 새 인스턴스가 초기화 될 때 "아직 문자열이 없음"을 의미합니다.

### Assigning Constant Properties During Initialization(초기화 중 상수 속성 할당)

> You can assign a value to a constant property at any point during initialization, as long as it’s set to a definite value by the time initialization finishes. 

초기화가 완료될 때까지 일정한 값으로 설정되어 있는 한 초기화 중 언제라도 상수 속성에 값을 할당할 수 있습니다.

> Once a constant property is assigned a value, it can’t be further modified.

상수 속성에 값이 할당되면 더 이상 수정할 수 없습니다.

NOTE

> For class instances, a constant property can be modified during initialization only by the class that introduces it. It can’t be modified by a subclass.
> 💡Note: 클래스 인스턴스의 경우 상수 속성은 초기화하는 동안 해당 속성을 도입한 클래스에서만 수정할 수 있습니다. 하위클래스에서는 수정할 수 없습니다.

> You can revise the `SurveyQuestion` example from above to use a constant property rather than a variable property for the text property of the question, to indicate that the question doesn’t change once an instance of `SurveyQuestion` is created. 

질문의 텍스트 속성 중에 대해 변수 속성 대신 상수 속성을 사용하도록 위에서 `SurveyQuestion` 예제를 수정하여 `SurveyQuestion` 인스턴스가 생성된 후에는 질문이 변경되지 않음을 나타낼 수 있습니다.

> Even though the text property is now a constant, it can still be set within the class’s initializer:

`text`속성은 이제 상수이지만 여전히 클래스의 이니셜라이저 내에서 설정할 수 있습니다.
```swift
class SurveyQuestion {
    let text: String
    var response: String?
    init(text: String) {
        self.text = text
    }
    func ask() {
        print(text)
    }
}
let beetsQuestion = SurveyQuestion(text: "How about beets?")
beetsQuestion.ask()
// Prints "How about beets?"
beetsQuestion.response = "I also like beets. (But not with cheese.)"
```
