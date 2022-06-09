### Projecting a Value From a Property Wrapper

>In addition to the wrapped value, a property wrapper can expose additional functionality by defining a projected value—for example, a property wrapper that manages access to a database can expose a flushDatabaseConnection() method on its projected value. 

래핑된 값 외에도, 프로퍼티 래퍼는 투영된 값(projected value) 정의에 의해 추가적인 기능을 노출할 수 있습니다.  예를 들어 데이터베이스 접근을 관리하는 프로퍼티 래퍼는 투영된 값으로 `flushDatabaseConnection()` 메서드를 노출할 수 있습니다. ?

>The name of the projected value is the same as the wrapped value, except it begins with a dollar sign ($). 

projected value의 이름은 앞에 달러 표시 ($)가 붙는 것을 제외하면 래핑된 값과 동일합니다.

>Because your code can’t define properties that start with $ the projected value never interferes with properties you define.

왜냐하면 코드에서 `$` 로 시작하는 프로퍼티를 정의할 수 없기 때문에 projected value은 정의한 프로퍼티를 절대 방해하지 않습니다.

>In the SmallNumber example above, if you try to set the property to a number that’s too large, the property wrapper adjusts the number before storing it.

위의 `SmallNumber` 예제에서 프로퍼티에 큰 숫자로 설정하려고 하면 프로퍼티 래퍼가 이전에 저장한 숫자로 변경합니다. 


> The code below adds a projectedValue property to the SmallNumber structure to keep track of whether the property wrapper adjusted the new value for the property before storing that new value.

아래의 코드는 새로운 값을 저장하기 전에 프로퍼티 래퍼가 프로퍼티에 새로운 값을 변경하는지 판단하기 위해 `SmallNumber` 구조체에 `projectedValue` 프로퍼티를 추가합니다.

```swift=
@propertyWrapper
struct SmallNumber {
    private var number: Int
    private(set) var projectedValue: Bool

    var wrappedValue: Int {
        get { return number }
        set {
            if newValue > 12 {
                number = 12
                projectedValue = true
            } else {
                number = newValue
                projectedValue = false
            }
        }
    }

    init() {
        self.number = 0
        self.projectedValue = false
    }
}
struct SomeStructure {
    @SmallNumber var someNumber: Int
}
var someStructure = SomeStructure()

someStructure.someNumber = 4
print(someStructure.$someNumber)
// Prints "false"

someStructure.someNumber = 55
print(someStructure.$someNumber)
// Prints "true"
```


>Writing someStructure.$someNumber accesses the wrapper’s projected value. 

`someStructure.$someNumber` 는 래퍼의 투영된 값에 접근합니다.

>After storing a small number like four, the value of someStructure.$someNumber is false. 

4와 같은 작은 숫자를 저장한 후에 someStructure.$someValue 의 값은 false 입니다. 


>However, the projected value is true after trying to store a number that’s too large, like 55.

하지만, 5와 같은 큰 숫자를 저장한 후에 투영된 값은 true 입니다.

>A property wrapper can return a value of any type as its projected value. 

프로퍼티 래퍼는 투영된 값으로 어떤 타입의 값도 반환할 수 있습니다.

In this example, the property wrapper exposes only one piece of information—whether the number was adjusted—so it exposes that Boolean value as its projected value. 

>이 예제에서 속성 래퍼는 한 가지 정보(숫자가 조정되었는지 여부)만 표시하므로 해당 부울 값을 투영 값으로 표시합니다.

A wrapper that needs to expose more information can return an instance of some other data type, or it can return self to expose the instance of the wrapper as its projected value.

> 더 많은 정보의 노출이 필요한 래퍼는 다른 데이터 타입의 인스턴스를 반환하거나 투영된 값으로 래퍼의 인스턴스를 노출하기 위해 `self` 를 반환할 수 있습니다.

>method on its projected value. The name of the projected value is the same as the wrapped value, except it begins with a dollar sign ($). Because your code can’t define properties that start with $ the projected value never interferes with properties you define.

타입의 부분으로 코드로 부터 투영된 값에 접근할 때 프로퍼티 `getter` 나 인스턴스 메서드 처럼 다른 프로퍼티에 접근하듯이 프로퍼티 이름 전에 self. 을 생략할 수 있습니다. 다음 예제의 코드는 $height 와 $width 로 height 와 width 래퍼의 투영된 값을 참조합니다:


```swift=
enum Size {
    case small, large
}

struct SizedRectangle {
    @SmallNumber var height: Int
    @SmallNumber var width: Int

    mutating func resize(to size: Size) -> Bool {
        switch size {
        case .small:
            height = 10
            width = 20
        case .large:
            height = 100
            width = 100
        }
        return $height || $width
    }
}
```

### Global and Local Variables
>The capabilities described above for computing and observing properties are also available to global variables and local variables. 

프로퍼티를 계산하고 관찰하기 위해 위에서 설명한 기능은 전역 변수와 지역 변수에도 사용할 수 있습니다.

>Global variables are variables that are defined outside of any function, method, closure, or type context. 

전역 변수는 함수, 메서드, 클로저, 또는 타입 컨텍스트의 외부에 정의된 변수입니다.

>Local variables are variables that are defined within a function, method, or closure context.

지역 변수는 함수, 메서드, 또는 클로저 컨텍스트 내에 정의된 변수입니다.

>Stored variables, like stored properties, provide storage for a value of a certain type and allow that value to be set and retrieved.

저장된 프로퍼티처럼 저장된 변수는 타입의 값을 위한 저장소를 제공하고 값을 설정하고 조회하는 것을 허락합니다.

>However, you can also define computed variables and define observers for stored variables, in either a global or local scope. 

그러나, 전역 또는 지역 범위로 계산된 변수 와 저장된 변수를 위한 옵저버를 정의할 수도 있습니다. 

Computed variables calculate their value, rather than storing it, and they’re written in the same way as computed properties.
계산된 변수는 값을 저장하기 보다 값을 계산하고 계산된 프로퍼티와 같은 방법으로 작성됩니다.


>💡 Note
>Global constants and variables are always computed lazily, in a similar manner to Lazy Stored Properties. 
>Unlike lazy stored properties, global constants and variables don’t need to be marked with the lazy modifier.

전역 상수와 변수는 지연 저장된 프로퍼티 (Lazy Stored Properties) 와 유사한 방법으로 항상 느리게 계산됩니다. 
지연 저장된 프로퍼티와 다르게 전역 상수와 변수는 lazy 수식어가 필요하지 않습니다.

>Local constants and variables are never computed lazily.

지역 상수와 변수는 절대 느리게 계산되지 않습니다.

>You can apply a property wrapper to a local stored variable, but not to a global variable or a computed variable.
저장된 지역 변수에 프로퍼티 래퍼를 적용할 수 있지만, 전역 변수 또는 계산된 변수에는 적용할 수 없습니다. 

```swift=
func someFunction() {
    @SmallNumber var myNumber: Int = 0

    myNumber = 10
    // now myNumber is 10

    myNumber = 24
    // now myNumber is 12
}
```

### Type Properties
>Instance properties are properties that belong to an instance of a particular type.

인스턴스 프로퍼티는 특정 타입의 인스턴스에 속하는 프로퍼티 입니다. 

>Every time you create a new instance of that type, it has its own set of property values, separate from any other instance.

타입의 새로운 인스턴스를 만들 때마다 다른 인스턴스와는 별도로 고유한 프로퍼티 값을 설정합니다.

>You can also define properties that belong to the type itself, not to any one instance of that type. 

또한 해당 타입의 인스턴스가 아닌 타입 자체에 속하는 프로퍼티를 정의할 수도 있습니다.

>There will only ever be one copy of these properties, no matter how many instances of that type you create. 

생성하는 해당 타입의 인스턴스 수에 관계없이 이러한 프로퍼티의 복사본은 하나만 있습니다.

>These kinds of properties are called type properties.
>이런 프로퍼티의 종류를 타입 프로퍼티 (type properties) 라고 합니다.

>Type properties are useful for defining values that are universal to all instances of a particular type, such as a constant property that all instances can use (like a static constant in C), or a variable property that stores a value that’s global to all instances of that type (like a static variable in C).

타입 프로퍼티는 C에서 static 상수 처럼 모든 인스턴스에서 사용할 수 있는 프로퍼티 상수나 C에서 static 변수 처럼 타입에 모든 인스턴스에 전역인 값을 저장하는 프로퍼티 변수와 같은 특정 타입에 모든 인스턴스에 보편적인 값을 정의하는데 유용합니다.

>Stored type properties can be variables or constants. 

저장된 타입 프로퍼티는 변수 또는 상수 일 수 있습니다. 

>Computed type properties are always declared as variable properties, in the same way as computed instance properties.

계산된 타입 프로퍼티는 계산된 인스턴스 프로퍼와 같은 방식으로 항상 프로퍼티 변수로 선언됩니다.


>💡 Note
> Unlike stored instance properties, you must always give stored type properties a default value. 
저장된 타입 프로퍼티는 변수 또는 상수 일 수 있습니다. 계산된 타입 프로퍼티는 계산된 인스턴스 프로퍼와 같은 방식으로 항상 프로퍼티 변수로 선언됩니다.


> This is because the type itself doesn’t have an initializer that can assign a value to a stored type property at initialization time.

C와 Objective-C에서 전역 static 변수로 타입과 연관된 static 상수와 변수를 정의합니다.

Stored type properties are lazily initialized on their first access. They’re guaranteed to be initialized only once, even when accessed by multiple threads simultaneously, and they don’t need to be marked with the lazy modifier.

저장된 타입 프로퍼티는 처음 접근될 때 느리게 초기화 됩니다. 여러 쓰레드가 동시에 접근할 때도 한번만 초기화 되도록 보장하고 lazy 수식어가 필요하지 않습니다.