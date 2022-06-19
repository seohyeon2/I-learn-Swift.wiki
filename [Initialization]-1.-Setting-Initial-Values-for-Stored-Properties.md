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