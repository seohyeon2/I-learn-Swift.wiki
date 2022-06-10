## Subclassing
> Subclassing is the act of basing a new class on an existing class. 

서브클래스는 기존 클래스를 기반으로 새로운 클래스를 만드는 작업입니다.

> The subclass inherits characteristics from the existing class, which you can then refine. You can also add new characteristics to the subclass.

서브클래스는 기존 클래스로부터 특징을 상속받아 재정의할 수 있습니다. 또한 서브클래스에 새로운 특징을 추가할 수 있습니다.

> To indicate that a subclass has a superclass, write the subclass name before the superclass name, separated by a colon:

서브클래스는 슈퍼클래스를 가지고 있음을 나타내기 위해 슈퍼클래스 이름 앞에 서브클래스 이름을 쓰고 콜론으로 분리합니다.

```swift
class SomeSubclass: SomeSuperclass {
    // subclass definition goes here
}
```

> The following example defines a subclass called Bicycle, with a superclass of Vehicle:

다음예제는 Vehice 슈퍼클래스를 가진 Bicyle이라는 서브클래스 정의 예제입니다.

```swif
class Bicycle: Vehicle {
    var hasBasket = false
}
```

> The new Bicycle class automatically gains all of the characteristics of Vehicle, such as its currentSpeed and description properties and its makeNoise() method.

새로운 Bicycle클래스는 자동적으로 currentSpeed와 description 속성 그리고 makeNoise 메소드인 Vehicle의 특징을 모두 얻습니다.

> In addition to the characteristics it inherits, the Bicycle class defines a new stored property, hasBasket, with a default value of false (inferring a type of Bool for the property).

상속 특성에 추가하여 Bicycle 클래스는 기본 값으로 false를 가지는 저장 프로퍼티를 정의합니다 -> hasBasket

> By default, any new Bicycle instance you create will not have a basket. 

기본적으로, 모든 새로운 Bicycle 인스턴스는 basket을 가지지 않을 것입니다. 

> You can set the hasBasket property to true for a particular Bicycle instance after that instance is created:

인스턴스를 생성한 후에 특정 Bicycle 인스턴스의 hasBasket속성에 true로 설정할 수 있습니다.

```swift
let bicycle = Bicycle()
bicycle.hasBasket = true
```

> You can also modify the inherited currentSpeed property of a Bicycle instance, and query the instance’s inherited description property:

또한 Bicycle 인스턴스의 상속받은 currentSpeed 속성을 변경할 수 있으며 인스턴스의 상속받은 description 속성을 조회할 수 있습니다.

```swift
bicycle.currentSpeed = 15.0
print("Bicycle: \(bicycle.description)")
// Bicycle: traveling at 15.0 miles per hour
```

> Subclasses can themselves be subclassed. The next example creates a subclass of Bicycle for a two-seater bicycle known as a “tandem”:

서브클래스는 스스로가 서브클래스화 할 수 있습니다. 다음 예제는 Bicycle의 서브클래스를 생성하는 예제입니다.

```swift
class Tandem: Bicycle {
    var currentNumberOfPassengers = 0
}
```
> Tandem inherits all of the properties and methods from Bicycle, which in turn inherits all of the properties and methods from Vehicle.

Tandom은 Bicycle로부터 모든 속성과 메소드를 상속받고 Vehicle의 모든 속성과 메소드를 상속받습니다.

>  The Tandem subclass also adds a new stored property called currentNumberOfPassengers, with a default value of 0.

Tandem 서브클래스는 또한 새로운 저장 속성을 추가합니다. currentNumberOfPassenger라는, 기본값 0을 가지는

> If you create an instance of Tandem, you can work with any of its new and inherited properties, and query the read-only description property it inherits from Vehicle:

Tandem 인스턴스를 생성하면 상속받은 속성과 새로 만든 속성으로 작업할 수 있으며, Vehicle로 부터 상속받은 읽기전용 description 속성을 조회 할 수 있습니다.

```swift
let tandem = Tandem()
tandem.hasBasket = true
tandem.currentNumberOfPassengers = 2
tandem.currentSpeed = 22.0
print("Tandem: \(tandem.description)")
// Tandem: traveling at 22.0 miles per hour
```