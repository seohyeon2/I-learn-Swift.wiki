# Initialization

> Initialization is the process of preparing an instance of a class, structure, or enumeration for use. 

Initalization는 클래스, 구조체, 열거형에서 인스턴스를 준비하기 위한 과정이다.

> This process involves setting an initial value for each stored property on that instance and performing any other setup or initialization that’s required before the new instance is ready for use.

이러한 과정은 인스턴스의 프로퍼티들마다 초기값을 설정해주고 새 인스턴스를 사용하기 전에 필요한 설정과 초기화를 수행하는 과정이 포함된다.

> You implement this initialization process by defining initializers, which are like special methods that can be called to create a new instance of a particular type

각각의 타입에서 새로운 인스턴스를 만들 수 있는 특수한 메서드와 같은 역활을 하는 생성자를 정의하여 사용할 수 있다.

> Objective-C initializers, Swift initializers don’t return a value. 

Objective-C의 생성자와는 다르게 Swift의 생성자는 값을 반환하지는 않는다.

> Their primary role is to ensure that new instances of a type are correctly initialized before they’re used for the first time.

Objective-C의 생성자와는 다르게 Swift의 생성자는 값을 반환하지는 않는다.

> Instances of class types can also implement a deinitializer, which performs any custom cleanup just before an instance of that class is deallocated.

생성자의 가장 중요한 역활은 새로운 인스턴스가 처음 사용되기 전에 올바르게 초기화되는 것을 보장하는 것이다.
클래스 인스턴스는 인스턴스를 메모리에서 제거하는 deinitializer(소멸자)도 지원한다.

> For more information about deinitializers, see Deinitialization.

## Setting Initial Values for Stored Properties(저장 프로퍼티의 초기 값 설정)
> Classes and structures must set all of their stored properties to an appropriate initial value by the time an instance of that class or structure is created

클래스와 구조체의 저장 프로퍼티는 인스턴스가 생성될 때 저장된 모든 속성을 적절한 초기 값으로 설정해야 한다. 

> Stored properties can’t be left in an indeterminate state.
저장 프로퍼티를 불확실한 상태로 둘 수 없다.

> You can set an initial value for a stored property within an initializer, or by assigning a default property value as part of the property’s definition.

생성자 또는 프로퍼티 선언 시 직접 default 값을 할당하는 방법으로 저장 프로퍼티의 값을 설정할 수 있다

### Initializers(이니셜라이저)

> Initializers are called to create a new instance of a particular type.

생성자는 특정 타입의 새로운 인스턴스가 생성될 때 호출 된다.

> In its simplest form, an initializer is like an instance method with no parameters, written using the `init` keyword

가장 간단한 모양은, 생성자가 매개변수가 없는 인스턴스 메서드 같이 선언된 것으로 `init`키워드를 사용하여 정의 된다.
```swift
init(){
    // perform some initialization here
}
```
> The example below defines a new structure called Fahrenheit to store temperatures expressed in the Fahrenheit scale.

아래 예시는 화씨로 표현된 온도를 저장하기 위해 화씨라는 새로운 구조체를 정의 합니다.

> The `Fahrenheit` structure has one stored property, temperature, which is of type `Double:`

`Fahrenheit`구조에는 `Double`유형의 하나의 저장된 속성인 `temperature`가 있습니다.

```swift
struct Fahrenheit {
    var temperature: Double
    init() {
        temperature = 32.0
    }
}
var f = Fahrenheit()
print("The default temperature is \(f.temperature)° Fahrenheit")
// Prints "The default temperature is 32.0° Fahrenheit"
```

> The structure defines a single initializer, `init`, with no parameters, which initializes the stored temperature with a value of `32.0 (the freezing point of water in degrees Fahrenheit)`.

이 구조체는 매개변수가 없는 단일 초기화인 `init`를 정의하고, 저장된 온도를 `32.0(화씨의 물이 어는점)` 값으로 초기화 합니다.

## Default Property Values(기본 속성 값)

> You can set the initial value of a stored property from within an initializer, as shown above. Alternatively, specify a default property value as part of the property’s declaration.

위와 같이 이니셜라이저 내에서 저장된 속성의 초기 값을 설정할 수 있습니다. 또는 속성 선언의 일부로 기본 속성 값을 지정 합니다.

>  You specify a default property value by assigning an initial value to the property when it’s defined.

속성이 정의될 때 속성에 초기 값을 할당하여 기본 속성을 지정 합니다.

> 💡Note: 속성이 항상 동일한 초기 값을 사용하는 경우 이니셜라이저 내에서 값을 설정하는 것보다 기본값을 제공하세요. 최종 결과는 동일하지만 기본값은 속성의 초기화를 선언과 더 밀접하게 연결합니다. 더 짧고 명확한 이니셜라이저를 만들고 기본값에서 속성 유형을 유추할 수 있습니다. 또한 이 장의 뒷부분에서 설명하는 것처럼 기본값을 사용하면 기본 이니셜라이저와 이니셜라이저 상속을 더 쉽게 활용할 수 있습니다.

> You can write the Fahrenheit structure from above in a simpler form by providing a default value for its temperature property at the point that the property is declared:

속성이 선언된 지점에서 온도 속성에 대한 기본값을 제공하여 위에서 화씨 구조를 더 간단한 형식으로 작성할 수 있습니다.
```swift
struct Fahrenheit {
    var temperature = 32.0
}
```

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

## Default Initalizers(기본 이니셜라이저)

> `Swift` provides a default initializer for any structure or class that provides default values for all of its properties and doesn’t provide at least one initializer itself

`Swift`는 모든 속성에 대한 기본값을 제공하고 하나 이상의 초기화 자체를 제공하지 않는 모든 구조 또는 클래스에 대한 기본 초기화를 제공 합니다.

> The default initializer simply creates a new instance with all of its properties set to their default values.

기본 이니셜라이저는 모든 속성이 기본값으로 설정된 새 인스턴스를 생성합니다.

> This example defines a class called `ShoppingListItem`, which encapsulates the name, quantity, and purchase state of an item in a shopping list:

아래 코드는 쇼핑 목록에 있는 항목의 이름, 수량 및 구매 상태를 캡슐화하는 `ShoppingListItem`이라는 클래스를 정의 합니다.

```swift
class ShoppingListItem {
    var name: String?
    var quantity = 1
    var purchased = false
}
var item = ShoppingListItem()
```

> Because all properties of the `ShoppingListItem` class have default values, and because it’s a base class with no superclass, 

`ShoppingListItem` 클래스의 모든 속성에는 기본값이 있고 상위 클래스가 없는 기본 클래스이기에

>  ShoppingListItem automatically gains a default initializer implementation that creates a new instance with all of its properties set to their default values.

`ShoppingListItem`은 모든 속성이 기본값으로 설정된 새 인스턴스를 생성하는 기본 이니셜라이저 구현을 자동으로 얻습니다.

> (The `name` property is an optional `String` property, and so it automatically receives a default value of `nil`, even though this value isn’t written in the code.)

(`name`속성은 옵셔널 `String`속성이므로 이 값이 코드에 작성되지 않아도 기본값 `nil`을 자동으로 받습니다.)

>  The example above uses the default initializer for the ShoppingListItem class to create a new instance of the class with initializer syntax

위의 예는 `ShoppingListItem` 클래스의 기본 이니셜라이저를 사용하여 이니셜라이저 구문으로 클래스의 새 인스턴스를 생성 합니다.

>  written as `ShoppingListItem()`, and assigns this new instance to a variable called `item`.

`ShoppingListItem()`으로 작성되고 이 새 인스턴스를 `item`이라는 변수에 할당 합니다.

### Memberwise Initializers for Structure Types(구조체 유형에 대한 멤버별 이니셜라이저)

> Structure types automatically receive a memberwise initializer if they don’t define any of their own custom initializers. 

구조체 유형은 자체 사용자 정의 이니셜라이저를 정의 하지 않으면 자동으로 멤버별 이니셜라이저를 수신 합니다.

> Unlike a default initializer, the structure receives a memberwise initializer even if it has stored properties that don’t have default values.

기본 이니셜라이저와 달리 구조체는 기본값이 없는 저장된 속성이 있어도 멤버별 이니셜라이저를 받습니다.

> The memberwise initializer is a shorthand way to initialize the member properties of new structure instances.

멤버별 이니셜라이저는 새 구조체 인스턴스의 멤버 속성을 초기화하는 약식 방법입니다.

> Initial values for the properties of the new instance can be passed to the memberwise initializer by name.

새 인스턴스의 속성에 대한 초기 값은 이름으로 멤버별 이니셜라이저에 전달할 수 있습니다.

> The example below defines a structure called `Size` with two properties called width and height. 

아래 예제 코드는 너비와 높이라는 두 가지 속성이 있는 `Size`구조체 입니다.

> Both properties are inferred to be of type `Double` by assigning a default value of `0.0`.

두 속성 모두 기본값 `0.0`을 할당하여 `Double`유형으로 유추됩니다.

> The `Size` structure automatically receives an `init(width: height: ) `memberwise initializer, which you can use to initialize a new `Size` instance:

`Size`구조체는 새로운 `Size` 인스턴스를 초기화하는데 사용할 수 있는 `init(width: height: )`멤버별 이니셜라이저를 자동으로 받습니다.

```swift
struct Size {
    var width = 0.0, height = 0.0
}
let twoByTwo = Size(width: 2.0, height: 2.0)
```

> When you call a memberwise initializer, you can omit values for any properties that have default values

멤버별 이니셜라이저를 호출할 떄 기본값이 있는 모든 속성의 값을 생략할 수 있습니다.

> In the example above, the Size structure has a default value for both its height and width properties. 

위의 예제 코드에서 `Size` 구조체는 `height` 및 `width` 속성 모두에 대한 기본값을 갖습니다.

> You can omit either property or both properties, and the initializer uses the default value for anything you omit. For example:

속성 중 하나 또는 두 속성을 모두 생략할 수 있으며 이니셜라이저는 생략된 모든 항목에 대한 기본값을 제공합니다. 예를 들면

```swift
let zeroByTwo = Size(height: 2.0)
print(zeroByTwo.width, zeroByTwo.height)
// Prints "0.0 2.0"

let zeroByZero = Size()
print(zeroByZero.width, zeroByZero.height)
// Prints "0.0 0.0"
```