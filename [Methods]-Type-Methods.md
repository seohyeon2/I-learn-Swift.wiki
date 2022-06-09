## Type Methods
>Instance methods, as described above, are methods that you call on an instance of a particular type. 

위에서 설명한대로, 인스턴스 메서드는 특정 타입의 인스턴스에 대해 호출하는 메서드입니다.

>You can also define methods that are called on the type itself.

또한 타입 자체에 호출되는 메서드를 정의할 수도 있습니다.

>These kinds of methods are called type methods.

이런 메서드의 종류를 타입 메서드라고 부릅니다.

>You indicate type methods by writing the `static` keyword before the method’s `func` keyword. 

메서드의 `func`키워드 앞에 `static` 키워드를 적어 타입 메서드를 나타냅니다.

>Classes can use the `class` keyword instead, to allow subclasses to override the superclass’s implementation of that method.

클래스는 대신에 `class` 키워드를 사용하여, 하위 클래스가 해당 메서드의 슈퍼 클래스 구현을 재정의할 수 있습니다.

>💡 Note
>In Objective-C, you can define type-level methods only for Objective-C classes. 
>In Swift, you can define type-level methods for all classes, structures, and enumerations.
> Each type method is explicitly scoped to the type it supports.

오브젝트-C에서는, Objective-C 클래스에 대해서만 타입 레벨 메서드를 정의할 수 있습니다. 
Swift에서는, 모든 클래스, 구조체, 그리고 열거형에 대해서 타입 레벨 메서드를 정의할 수 있습니다. 
각 타입 메서드는 지원하는 타입으로 명시적으로 범위가 지정됩니다.

? 타입 레벨 메서드?

>Type methods are called with dot syntax, like instance methods. 

타입 메서드는 인스턴스 메서드처럼 점 구문으로 호출합니다. 

>However, you call type methods on the type, not on an instance of that type. 

하지만 해당 타입의 인스턴스가 아닌, 타입으로 타입메서드를 호출합니다.

```swift=
class SomeClass {
    class func someTypeMethod() {
        // type method implementation goes here
    }
}
SomeClass.someTypeMethod()

// Error!
var someClass = SomeClass()
someClass.someTypeMethod()
```

>Within the body of a type method, the implicit `self` property refers to the type itself, rather than an instance of that type. 

타입 메서드의 바디 내에서, 암시적 `self` 프로퍼티는 타입의 인스턴스가 아닌 타입 자체를 참조합니다.

>This means that you can use `self` to disambiguate between type properties and type method parameters, just as you do for instance properties and instance method parameters.

이 의미는 인스턴스 프로퍼티와 인스턴스 메서드 파라미터의 경우와 마찬가지로 `self`를 사용하여 타입 메서드와 타입 메서드 파라미터를 구분할 수 있습니다.

>More generally, any unqualified method and property names that you use within the body of a type method will refer to other type-level methods and properties. 

일반적으로, 타입 메서드의 바디 내에서 사용하는 부적격한 메서드와 프로퍼티 이름은 다른 타입 레벨 메서드와 프로퍼티를 참조합니다. ?

>A type method can call another type method with the other method’s name, without needing to prefix it with the type name.

타입 메서드는 타입 이름을 접두어로 필요치 않고, 다른 메서드의 이름으로 다른 타입 메서드를 호출할 수 있습니다. 

>Similarly, type methods on structures and enumerations can access type properties by using the type property’s name without a type name prefix.

유사하게, 구조체와 열거형에서 타입 메서드는 타입 이름 접두어 없이 타입 프로퍼티의 이름을 사용하여 타입 프로퍼티에 접근할 수 있습니다.

```swift=
struct LevelTracker {

    // 타입 프로퍼티
    static var highestUnlockedLevel = 1
    
    // 프로퍼티
    var currentLevel = 1

    // 아래 2개의 함수는 모두 타입 메서드
    static func unlock(_ level: Int) {
        if level > highestUnlockedLevel { highestUnlockedLevel = level }
        
        // 접두어 필요없음
        print(LevelTracker.highestUnlockedLevel)
        // 다른 메서드의 이름으로 다른 타입 메서드 호출 가능
        print(isUnlocked(7))
    }
    static func isUnlocked(_ level: Int) -> Bool {
        return level <= highestUnlockedLevel
    }

    // 반환값을 안 사용해도 되는 속성
    @discardableResult
    mutating func advance(to level: Int) -> Bool {
        if LevelTracker.isUnlocked(level) {
            currentLevel = level
            return true
        } else {
            return false
        }
    }
}
```