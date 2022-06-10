## Inheritance
> A class can inherit methods, properties, and other characteristics from another class. 

클래스는 메소드, 프로퍼티, 다른 특징을 다른 클래스로 부터 상속할 수 있습니다.

> When one class inherits from another, the inheriting class is known as a subclass, and the class it inherits from is known as its superclass.

하나의클래스가 다른 것으로부터 상속을 받을때, 그 상속하는 클래스는 서브(자식)클래스라고 하고, 그리고 그 상속받은 클래스를 슈퍼(부모)클래스라고 합니다

>  Inheritance is a fundamental behavior that differentiates classes from other types in Swift.

Swift에서 클래스가 다른 타입과 구분되는 근복적인 요소입니다.

> Classes in Swift can call and access methods, properties, and subscripts belonging to their superclass and can provide their own overriding versions of those methods, properties, and subscripts to refine or modify their behavior. 

Swift에서의 클래스는 상위 클래스에 속한 메소드 또는 프로파티 그리고 서브스크립트를 호출하고 접근할 수 있고, 해당 메소드, 속성 그리고 서브스크립트의 행동을 재정의하거나 수정하도록 오버라이딩을 지원합니다. 

> Swift helps to ensure your overrides are correct by checking that the override definition has a matching superclass definition.

Swift는 오버라이드 정의가 일치하는 슈퍼클래스 정의를 가지는 확인하여 정확하게 되었음을 보장하도록 도와줍니다.

> Classes can also add property observers to inherited properties in order to be notified when the value of a property changes. 

클래스는 또한 속성 감시자를 상속받은 속성에 추가하여 속성의 값이 바뀔때 순서대로 통지합니다.

> Property observers can be added to any property, regardless of whether it was originally defined as a stored or computed property.

Swift는 오버라이드 정의가 일치하는 슈퍼클래스 정의를 가지는지 확인하여 오버라이드가 정확하게 되었음을 보장하도록 도와줍니다.


## Defining a Base Class
> Any class that doesn’t inherit from another class is known as a base class.

다른 클래스로부터 상속받은 않은 클래스를 기반 클래스라고 합니다.

> NOTE
Swift classes don’t inherit from a universal base class. Classes you define without specifying a superclass automatically become base classes for you to build upon.

Swift 클래스는 보편적인 기반 클래스로부터 상속받지 않는다. 지정한 슈퍼 클래스가 없으면 클래스는 자동으로 기반 클래스가 됩니다.

> The example below defines a base class called Vehicle. This base class defines a stored property called currentSpeed, with a default value of 0.0 (inferring a property type of Double). 

아래 예제에서 Vehicle이라는 기반 클래스를 정의하는데, 이 클래스는 currentSpeed라는 저장 속성으로 기본 값이 0.0으로 정의 됩니다.

> The currentSpeed property’s value is used by a read-only computed String property called description to create a description of the vehicle.

currentSpeed 속성의 값은 description이라는 문자열 타입의 읽기 전용 속성이 사용하면 Vehicle의 설명을 반환합니다.

> The Vehicle base class also defines a method called makeNoise. This method doesn’t actually do anything for a base Vehicle instance, but will be customized by subclasses of Vehicle later on:

Vehicle 기반 클래스는 mkaeNoise라는 메소드를 정의하는데, 기반 Vehicle인스턴스를 위한 어떠한 행동도 하지 않지만 나중에 Vehicle의 서브클래스에서 바뀔 것 입니다.

```swift
class Vehicle {
    var currentSpeed = 0.0
    var description: String {
        return "traveling at \(currentSpeed) miles per hour"
    }
    func makeNoise() {
        // do nothing - an arbitrary vehicle doesn't necessarily make a noise
    }
}
```

> You create a new instance of Vehicle with initializer syntax, which is written as a type name followed by empty parentheses:

초기화 문법으로 새로 만든 Vehicle 인스턴스는 타입 명과 뒤에 빈 괄호로 작성됩니다.
```
let someVehicle = Vehicle()
```