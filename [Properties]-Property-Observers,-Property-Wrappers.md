Property Observers
프로퍼티 감시자

Property observers observe and respond to changes in a property’s value. Property observers are called every time a property’s value is set, even if the new value is the same as the property’s current value.
- 프로퍼티 감시자는 프로퍼티 값의 변경사항을 관찰하고 응답합니다. 새로운 값이 프로퍼티의 현재 값과 같더라도 프로퍼티 값이 설정될 때마다 프로퍼티 감시자가 호출됩니다.

You can add property observers in the following places:
- 다음 위치에 프로퍼티 감시자를 추가할 수 있습니다.

- Stored properties that you define
- 사용자가 정의한 저장 프로퍼티
- Stored properties that you inherit
- 상속 받은 저장 프로퍼티
- Computed properties that you inherit
- 상속 받은 연산 프로퍼티

For an inherited property, you add a property observer by overriding that property in a subclass.
 - 상속된 프로퍼티는 서브클래스에 프로퍼티 감시자를 재정의 하여 추가 할 수 있습니다.
For a computed property that you define, use the property’s setter to observe and respond to value changes, instead of trying to create an observer. Overriding properties is described in [Overriding](https://docs.swift.org/swift-book/LanguageGuide/Inheritance.html#ID196).
- 연산 프로퍼티의 경우에는 감시자를 만드는 대신 속성에 setter를 사용하여 값 변경을 관찰하고 응답합니다. 프로퍼티의 재정의는 [재정의]에 설명 되어 있습니다.

You have the option to define either or both of these observers on a property:
- 프로퍼티 감시자는 둘중 하나만 정의하거나 둘다 정의 할 수 있는 옵션이 있습니다.
- 
- `willSet` is called just before the value is stored.
- "willSet"은 값이 저장되기 직전에 호출됩니다.
- `didSet` is called immediately after the new value is stored.
- "didSet"은 값이 저장된 직후에 호출됩니다.

If you implement a `willSet` observer, it’s passed the new property value as a constant parameter. You can specify a name for this parameter as part of your `willSet` implementation. If you don’t write the parameter name and parentheses within your implementation, the parameter is made available with a default parameter name of `newValue`.
- "willSet"을 구현하면 새 프로퍼티 값이 상수의 매개변수로 전달됩니다. willSet의 구현시 매개변수의 이름을 지정해 줄 수 있습니다. 구현 할때 매개변수 이름과 괄호를 작성하지 않으면 매개변수 이름은 newValue로 사용할 수 있습니다. 

Similarly, if you implement a `didSet` observer, it’s passed a constant parameter containing the old property value. You can name the parameter or use the default parameter name of `oldValue`. If you assign a value to a property within its own `didSet` observer, the new value that you assign replaces the one that was just set.
- "didSet"도 비슷하게 감시자를 구현하게 되면 이전 속성값을 포함하는 매개변수가 전달됩니다. 매개변수의 이름을 지정하거나 바꿔줄 수 있고 따로 지정하지 않으면 oldValue를 사용합니다.

NOTE

The `willSet` and `didSet` observers of superclass properties are called when a property is set in a subclass initializer, after the superclass initializer has been called. They aren’t called while a class is setting its own properties, before the superclass initializer has been called.
- 슈퍼클래스 프로퍼티의 willSet, didSet은 서브클래스 이니셜라이져가 설정될 때 호출됩니다. 슈퍼클래스 이니셜라이저가 호출되기 전에 클래스가 자체 프로퍼티를 설정하는 동안에는 호출되지 않습니다.

For more information about initializer delegation, see [Initializer Delegation for Value Types](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html#ID215) and [Initializer Delegation for Class Types](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html#ID219).
- 이니셜라이져 위임에 관한 자세한 내용은 다음을 참고 하세요

Here’s an example of `willSet` and `didSet` in action. The example below defines a new class called `StepCounter`, which tracks the total number of steps that a person takes while walking. This class might be used with input data from a pedometer or other step counter to keep track of a person’s exercise during their daily routine.
- 다음은 willSet과 didSet의 실행 예 입니다. 아래 예제 stepCounter는 사람이 걷는 동안 걷는 총 걸음 수를 추적하는 클래스 입니다. 이 클래스는 만보계의 입력 데이터와 함께 사용하여 일상 생활 중 개인의 운동을 추적할 수 있습니다.

```swift
class StepCounter {
    var totalSteps: Int = 0 {
        willSet(newTotalSteps) {
            print("About to set totalSteps to \(newTotalSteps)")
        }
        didSet {
            if totalSteps > oldValue  {
                print("Added \(totalSteps - oldValue) steps")
            }
         }
     }
 }

 let stepCounter = StepCounter()
 stepCounter.totalSteps = 200
 // About to set totalSteps to 200
 // Added 200 steps
 stepCounter.totalSteps = 360
 // About to set totalSteps to 360
 // Added 160 steps
 stepCounter.totalSteps = 896
 // About to set totalSteps to 896
 // Added 536 steps
```

The `StepCounter` class declares a `totalSteps` property of type `Int`. This is a stored property with `willSet` and `didSet` observers.
- StepCounter클래스는 totalSteps라는 정수형의 저장 프로퍼티를 선언하고 프로퍼티 감시자인 willSet, didSet을 함께 선언합니다.

The `willSet` and `didSet` observers for `totalSteps` are called whenever the property is assigned a new value. This is true even if the new value is the same as the current value.
- 프로퍼티에 새로운 속성이 할당되는 언제든지 willSet과 didSet이 호출이 된다. 이 새로운 값이 현재의 값과 동일 하더라도 마찬가지 입니다.


This example’s `willSet` observer uses a custom parameter name of `newTotalSteps` for the upcoming new value. In this example, it simply prints out the value that’s about to be set.
- 이 예제의 willSet감시자는 newTotalSteps라는 커스텀된 파라미터이름을 사용했습니다. 이 예제에서는 설정하려는 값을 단순히 출력해주고 있습니다.
- 
The `didSet` observer is called after the value of `totalSteps` is updated. It compares the new value of `totalSteps` against the old value. If the total number of steps has increased, a message is printed to indicate how many new steps have been taken. The `didSet` observer doesn’t provide a custom parameter name for the old value, and the default name of `oldValue` is used instead.
- didSet감시자는 totalSteps값이 업데이트 된 이후에 호출이 됩니다. 이 프로퍼티의 새로운 값과 이전의 값을 비교합니다. 총 단계 수가 증가한 경우 새단계 수를 나타내는 메세지를 프린트합니다. didSet감시자에서는 커스텀된 파라미터이름을 사용하지 않았으므로 oldValue라는 매개변수를 사용합니다.


NOTE

If you pass a property that has observers to a function as an in-out parameter, the `willSet` and `didSet` observers are always called. This is because of the copy-in copy-out memory model for in-out parameters: The value is always written back to the property at the end of the function. For a detailed discussion of the behavior of in-out parameters, see [In-Out Parameters](https://docs.swift.org/swift-book/ReferenceManual/Declarations.html#ID545).
- 감시자가 있는 프로퍼티에 in-out 매개변수로 함수에 전달하면 willSet 및 didSet 관찰자가 항상 호출됩니다. 이것은 in-out파라미터에 대한 copy-in, copy-out메모리 모델 때문입니다. 값은 항상 함수 끝에서 프로퍼티에 다시 기록됩니다. 자세한 사항은  [In-Out Parameters]참조
- 
## Property Wrappers
- 프로퍼티 래퍼

A property wrapper adds a layer of separation between code that manages how a property is stored and the code that defines a property. 
- 프로퍼티 래퍼는 코드에서 프로퍼티가 어떻게 저장되는지와 코드와 프로퍼티의 정의 사이에 분리된 계층을 추가한다.

For example, if you have properties that provide thread-safety checks or store their underlying data in a database, you have to write that code on every property.
- 예를들어서, 너의 프로퍼티가 스레드의 안정성을 체크하거나 데이타베이스에 저장하는 프로퍼티인 경우 모든 프로퍼티에 해당 코드를 작성해야합니다.

When you use a property wrapper, you write the management code once when you define the wrapper, and then reuse that management code by applying it to multiple properties.
- 프로퍼티 래퍼를 사용할 때 래퍼를 정의 할때 관리하는 코드를 한번 작성한 다음 여러 프로퍼티에 적용하여 해당 관리 코드를 재 사용할 수 있습니다.

To define a property wrapper, you make a structure, enumeration, or class that defines a `wrappedValue` property. In the code below, the `TwelveOrLess` structure ensures that the value it wraps always contains a number less than or equal to 12. If you ask it to store a larger number, it stores 12 instead.
- 프로퍼티 래퍼를 정의 하기위해, wrappedValue프로퍼티를 갖는 구조체, 열거형, 또는 클래스를 만들 수 있습니다. 아래 코드에서 TwelveOrLess구조체는 래핑된 값이 항상 12보다 작거나 같은 숫자를 포함하도록 합니다. 12보다 더 큰 숫자를 저장하려 하면 12를 대신 저장합니다.

```swift
@propertyWrapper
struct TwelveOrLess {
    private var number = 0
    var wrappedValue: Int {
        get { return number }
        set { number = min(newValue, 12) }
    }
}
```
The setter ensures that new values are less than or equal to 12, and the getter returns the stored value.
- setter는 새 값이 12보다 작거나 같은지 확인하고, getter는 저장된 값을 반환합니다.
NOTE

The declaration for `number` in the example above marks the variable as `private`, which ensures `number` is used only in the implementation of `TwelveOrLess`. Code that’s written anywhere else accesses the value using the getter and setter for `wrappedValue`, and can’t use `number` directly. For information about `private`, see [Access Control](https://docs.swift.org/swift-book/LanguageGuide/AccessControl.html).
- number 변수는 private로 선언했기 때문에 TwelveOrLess 구조체에서만 사용됩니다. wrappedValue를 통해서 어디서든 접근 할 수 있습니다. getter, setter를 사용하여, 하지만 number변수에 직접 접근하여 사용할 수는 없습니다. number에 대한 정보는 다음을 참조하세요.

You apply a wrapper to a property by writing the wrapper’s name before the property as an attribute. 
- 프로퍼티 앞에 래퍼를 적용한 타입의 이름을 작성하여 적용합니다.
Here’s a structure that stores a rectangle that uses the `TwelveOrLess` property wrapper to ensure its dimensions are always 12 or less:
- 여기의 TwelverOrLess구조체는 면적이 12 이하인지 확인하기 위해 프로퍼티 래퍼를 사용하는 사각형을 저장하는 구조입니다.
```swift=
struct SmallRectangle {
    @TwelveOrLess var height: Int
    @TwelveOrLess var width: Int
}
var rectangle = SmallRectangle()
print(rectangle.height)
// Prints "0"
rectangle.height = 10
print(rectangle.height)
// Prints "10"
rectangle.height = 24
print(rectangle.height)
// Prints "12"
```


The `height` and `width` properties get their initial values from the definition of `TwelveOrLess`, which sets `TwelveOrLess.number` to zero.
- hegiht와 width프로퍼티는 0으로 초기화 된 값을 가져옵니다.
The setter in `TwelveOrLess` treats 10 as a valid value so storing the number 10 in `rectangle.height` proceeds as written. 
- TwelveOrLess구조체의 setter는 10을 유효한 숫자로 취급하므로 숫자 10을 그 대로 저장 합니다.
However, 24 is larger than `TwelveOrLess` allows, so trying to store 24 end up setting `rectangle.height` to 12 instead, the largest allowed value.
- 하지만 24는  허용된 값인 12 보다 크기 때문에 허용되는 가장 큰 숫자인 12로 설정됩니다.

When you apply a wrapper to a property, the compiler synthesizes code that provides storage for the wrapper and code that provides access to the property through the wrapper.
- 프로퍼티에 래퍼를 적용할 때 컴파일러는 래퍼와 코드의 저장소를 제공하는 코드를 합성합니다. 그리고 이 코드는 래퍼를 통해 프로퍼티에 접근을 제공합니다.

(The property wrapper is responsible for storing the wrapped value, so there’s no synthesized code for that.) 
- ( 프로퍼티 래퍼는 래핑된 값을 저장하는 역할 이므로 이에 대한 합성 코드가 없습니다.)

You could write code that uses the behavior of a property wrapper, without taking advantage of the special attribute syntax.
- 특별한 구문을 활용하지 않고도 프로퍼티 래퍼의 동작을 사용하는 코드를 작성할 수 있습니다.

For example, here’s a version of `SmallRectangle` from the previous code listing that wraps its properties in the structure explicitly, instead of writing `TwelveOrLess@TwelveOrLess` as an attribute:
- 예를들면, 다음은 @TwelveOrLess로 작성하는 대신 SmallRectangle구조체에서 프로퍼티를 명시적으로 래핑하는 이전 버전의 코드 목록입니다.

```swift
struct SmallRectangle {
    private var _height = TwelveOrLess()
    private var _width = TwelveOrLess()
    var height: Int {
        get { return _height.wrappedValue }
        set { _height.wrappedValue = newValue }
    }
    var width: Int {
        get { return _width.wrappedValue }
        set { _width.wrappedValue = newValue }
    }
}
```

The `_height` and `_width` properties store an instance of the property wrapper, `TwelveOrLess`. The getter and setter for `height` and `width` wrap access to the `wrappedValue` property.
- `_height` 와 `_width` 프로퍼티는 래퍼의 인스턴스를 저장합니다. wrappedValue 프로퍼티는 _height와 _width프로퍼티에 접근하기 위한 getter 및 setter입니다.