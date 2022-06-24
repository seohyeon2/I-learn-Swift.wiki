### Initializer Inheritance and Overriding(이니셜라이저 상속 및 재정의)

> Unlike subclasses in `Objective-C`, `Swift` subclasses don’t inherit their superclass initializers by default. 

`Objective-C`의 서브클래스와 달리 `Swift` 서브클래스는 기본적으로 슈퍼클래스 이니셜라이저를 상속하지 않습니다

> `Swift’s` approach prevents a situation in which a simple initializer from a superclass is inherited by a more specialized subclass and is used to create a new instance of the subclass that isn’t fully or correctly initialized.

`Swift`의 접근 방식은 슈퍼 클래스의 간단한 초기화가 더 전문화된 하위 클래스에 상속되고 완전히 또는 올바르게 초기화되지 않은 하위 클래스의 새 인스턴스를 만드는데 사용되는 상황을 방지 합니다.

> 💡 NOTE<br/>
> Superclass initializers are inherited in certain circumstances, but only when it’s safe and appropriate to do so. For more information, see Automatic Initializer Inheritance below.

💡 노트<br/>
슈퍼 클래스 이니셜라이저는 특정 상황에서 상속되지만 그렇게 하는 것이 안전하고 적절한 경우에만 상속 됩니다. 자세한 내용은 아래의 자동 이니셜라이저 상속을 참조 하세요.

> If you want a custom subclass to present one or more of the same initializers as its superclass, you can provide a custom implementation of those initializers within the subclass.

사용자 정의 하위 클래스가 상위 클래스와 동일한 이니셜라이저 중 하나 이상을 제공하도록 하려면 하위 클래스 내에서 해당 이니셜라이저의 사용자 정의 구현을 제공할 수 있습니다.

> When you write a subclass initializer that matches a superclass designated initializer, you are effectively providing an override of that designated initializer. 

슈퍼클래스 지정 이니셜라이저와 일치하는 서브 클래스 이니셜라이저를 작성할 때 해당 지정된 이니셜라이저의 재정의를 효과적으로 제공하는 것 입니다.

>  Therefore, you must write the override modifier before the subclass’s initializer definition.

따라서 서브클래스의 이니셜라이저 정의 전에 `override` 수정자를 작성해야 합니다.

> This is true even if you are overriding an automatically provided default initializer, as described in Default Initializers.

기본 이니셜라이저에 설명된 대로 자동으로 제공되는 기본 이니셜라이저를 재정의하는 경우에도 마찬가지 입니다.

> As with an overridden property, method or subscript, the presence of the override modifier prompts Swift to check that the superclass has a matching designated initializer to be overridden,

재정의된 속성, 메서드 또는 하위 첨자에서와 마찬가지로 재정의 수정자의 존재는 슈퍼 클래스에 재정의할 지정된 이니셜라이저가 일치하는지 확인하도록 `Swift`에 프롬프트를 표시 합니다.

> and validates that the parameters for your overriding initializer have been specified as intended.

그리고 재정의 이니셜라이저에 대한 매개변수가 의도한 대로 지정되었는지 확인 합니다.

> 💡 NOTE<br/>
> You always write the override modifier when overriding a superclass designated initializer, even if your subclass’s implementation of the initializer is a convenience initializer.

💡 노트<br/>
노트 서브클래스의 이니셜라이저 구현이 편의 이니셜라이저인 경우에도 슈퍼클래스 지정 이니셜라이저를 재정의할 때 항상 `override` 수정자를 작성 합니다.

> Conversely, if you write a subclass initializer that matches a superclass convenience initializer,

반대로 슈퍼클래스 편의 이니셜라이저와 일치하는 서브 클래스 이니셜라이저를 작성하면 

> that superclass convenience initializer can never be called directly by your subclass,

상위 클래스의 편의 초기화 프로그램은 하위 클래스에서 직접 호출할 수 없습니다.

> as per the rules described above in Initializer Delegation for Class Types. Therefore, your subclass is not (strictly speaking) providing an override of the superclass initializer.

클래스 유형에 대한 초기화 위임에서 위에 설명된 규칙에 따라, 하위 클래스는 (엄밀히 말하면) 상위 클래스 이니셜라이저의 재정의를 제공하지 않습니다.

> As a result, you don’t write the override modifier when providing a matching implementation of a superclass convenience initializer.

결과적으로 슈퍼클래스 편의 이니셜라이저의 일치하는 구현을 제공할 때 `override` 수정자를 작성하지 않습니다.

> The example below defines a base class called `Vehicle`.

아래 예제에서는 `Vechicel`이라는 기본 클래스를 정의 합니다.

> This base class declares a stored property called `numberOfWheels`, with a default `Int` value of `0`

이 기본 클래스는 기본 `Int`값이 `0`인 `numberOfWheels`라는 저장 속성을 선언 합니다.

> The `numberOfWheels` property is used by a computed property called `description` to create a String description of the vehicle’s characteristics:

`numberOfWheels` 속성은 `description`이라는 계산 프로퍼티에서 차량 특성에 대한 문자열 설명을 만드는 데 사용 됩니다.

```swift
class Vehicle {
    var numberOfWheels = 0
    var description: String {
        return "\(numberOfWheels) wheel(s)"
    }
}
```

> The `Vehicle` class provides a default value for its only stored property, and doesn’t provide any custom initializers itself

`Vehicle`클래스는 유일하게 저장된 속성에 대한 기본값을 제공하며 사용자 정의 이니셜라이저 자체를 제공하지 않습니다.

> As a result, it automatically receives a default initializer, as described in Default Initializers. 

결과적으로 기본 이니셜라이저에 설명된 대로 기본 이니셜라이저를 자동으로 받습니다.

> The default initializer (when available) is always a designated initializer for a class, and can be used to create a new Vehicle instance with a numberOfWheels of 0:

기본 이니셜라이저(사용 가능한 경우) 항상 클래스에 대해 지정된 이니셜라이저이며 `numberOfWheels`가 `0`인 새 `Vehicle` 인스턴스를 만드는 데 사용할 수 있습니다.

```swift
let vehicle = Vehicle()
print("Vehicle: \(vehicle.description)")
// Vehicle: 0 wheel(s)
```

> The next example defines a subclass of `Vehicle` called `Bicycle`:

다음 예제는 `Bicycle`이라는 `Vehicle`의 서브 클래스를 정의 합니다.

```swift
class Bicycle: Vehicle {
    override init() {
        super.init()
        numberOfWheels = 2
    }
}
```
> The `Bicycle` subclass defines a custom designated initializer, `init()`. 

`Bicycle` 서브클래스는 사용자 지정 이니셜라이저 `init()`를 정의 합니다.

> This designated initializer matches a designated initializer from the superclass of `Bicycle`, and so the `Bicycle` version of this initializer is marked with the override modifier.

이 지정된 이니셜라이저는 `Bicycle` 슈퍼클래스의 지정된 이니셜라이저와 일치하므로 이 이니셜라이저의 `Bicycle` 버전은 재정의 수정자로 표시 됩니다.

> The `init()` initializer for Bicycle starts by calling super.`init()`, which calls the default initializer for the `Bicycle` `class’s superclass`, `Vehicle`.

`Bicycle`에 대한 `init()`이니셜라이저는 `Bicycle` 클래스의 슈퍼 클래스인 `Vehicle`에 대한 기본 이니셜라이저를 호출하는 `super.init()`를 호출하여 시작합니다.

> This ensures that the `numberOfWheels` inherited property is initialized by `Vehicle` before `Bicycle` has the opportunity to modify the property. 

이렇게 하면 `Bicycle`이 프로퍼티를 수정할 기회가 생기기 전에 상속된 `numberOfWheels` 프로퍼티가 `vehicle`에 의해 초기화 됩니다.

> After calling `super.init()`, the original value of `numberOfWheels` is replaced with a new value of `2`.

`super.init()`를 호출한 후 `numberOfWheels`의 원래 값은 새 값 `2`로 대체 됩니다.

> If you create an instance of `Bicycle`, you can call its inherited description computed property to see how its `numberOfWheels` property has been updated:

`Bicycle`의 인스턴스를 만드는 경우 상속된 설명 계산 프로퍼티를 호출하여 `numberOfWheels` 속성이 어떻게 업데이트 되었는지 확인할 수 있습니다.

```swift
let bicycle = Bicycle()
print("Bicycle: \(bicycle.description)")
// Bicycle: 2 wheel(s)
```

> If a subclass initializer performs no customization in phase 2 of the initialization process, and the superclass has a synchronous

서브 클래스 이니셜라이저가 초기화 프로세스의 2단계에서 사용자 정의를 수행하지 않고 슈퍼클래스에 동기가 있는 경우,

> zero-argument designated initializer, you can omit a call to super.init() after assigning values to all of the subclass’s stored properties. 

인수가 없는 지정 이니셜라이저의 경우 모든 하위 클래스의 저장된 속성에 값을 할당한 후 `super.init()` 호출을 생략할 수 있습니다.

> if the superclass’s initializer is asynchronous, you need to write `await super.init()` explicitly.

슈퍼클래스의 이니셜라이저가 비동식이면 `await super.init()` 를 명시적으로 작성해야 합니다

> This example defines another subclass of `Vehicle`, called `Hoverboard`.

이 예제는 `Hoverboard`라고 하는 `Vehicle`의 또 다른 하위 클래스를 정의 합니다.

> In its initializer, the `Hoverboard` class sets only its `color` property
이니셜라이저에서 `Hoverboard` 클래스는 `color` 프로퍼티만 설정 합니다.

> Instead of making an explicit call to super.init(), this initializer relies on an implicit call to its superclass’s initializer to complete the process.

`super.init()`를 명시적으로 호출하는 대신 이 초기화 프로그램은 슈퍼 클래스의 초기화 프로그램에 대한 암시적 호출에 의존하여 프로세스를 완료 합니다.

```swift
class Hoverboard: Vehicle {
    var color: String
    init(color: String) {
        self.color = color
        // super.init() implicitly called here
    }
    override var description: String {
        return "\(super.description) in a beautiful \(color)"
    }
}
```

> An instance of `Hoverboard` uses the default number of wheels supplied by the `Vehicle` initializer.

`Hoverboard`의 인스턴스는 `Vehicle` 이니셜라이저에서 제공하는 기본 휠 수를 사용 합니다.

```swift
let hoverboard = Hoverboard(color: "silver")
print("Hoverboard: \(hoverboard.description)")
// Hoverboard: 0 wheel(s) in a beautiful silver
```

>💡NOTE<br/>
> Subclasses can modify inherited variable properties during initialization, but can’t modify inherited constant properties.

💡 노트<br/>
서브클래스는 초기화 중에 상속된 변수 속성을 수정할 수 있지만 상속된 상수 속성은 수정할 수 없습니다.