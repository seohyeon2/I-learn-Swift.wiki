# Properties

>Properties associate values with a particular class, structure, or enumeration. 

프로퍼티는 값을 특정 클래스, 구조체, 열거형과 연결합니다.(사용 가능하다)

>Stored properties store constant and variable values as part of an instance, whereas computed properties calculate (rather than store) a value.

저장 프로퍼티는 상수 및 변수 값을 인스턴스의 일부로 저장합니다.
반면 계산 프로퍼티는 값을 (저장보다는) 계산합니다.

>Computed properties are provided by classes, structures, and enumerations. Stored properties are provided only by classes and structures.

계산 프로퍼티는 클래스, 구조체, 열거형에 의해 제공됩니다.
저장 프로퍼티는 오직 클래스, 구조체에서만 제공됩니다.

>Stored and computed properties are usually associated with instances of a particular type.

저장 및 계산 프로퍼티는 대게 특정 타입의 인스턴스와 연결되어 있습니다.

>However, properties can also be associated with the type itself. Such properties are known as type properties.

하지만, 프로퍼티는 타입 스스로와도 연걸되어 있을 수 있습니다. 
이러한 프로퍼티를 타입 프로퍼티라고 합니다.

>In addition, you can define property observers to monitor changes in a property’s value, which you can respond to with custom actions.

게다가, 프로퍼티 옵저버를 정의하여 프로퍼티의 값이 변경되는 것을 모니터링 하고 사용자 지정 동작에 응답할 수 있습니다.

>Property observers can be added to stored properties you define yourself, and also to properties that a subclass inherits from its superclass.

프로퍼티 옵저버는 직접 정의한 저장 프로퍼티를 위해 추가될 수 있습니다.
또 프로퍼티 옵저버는 하위 클래스가 슈퍼 클래스에서 상속하는 프로퍼티에 추가될 수 있습니다.

>You can also use a property wrapper to reuse code in the getter and setter of multiple properties.

또한 프로퍼티 wrapper를 사용하여 여러 프로퍼티의 게터와 세터에서 코드를 재사용할 수 있습니다.
(정확한 사용 알아보기)

## Stored Properties

>In its simplest form, a stored property is a constant or variable that’s stored as part of an instance of a particular class or structure. 

가장 간단한 형태는, 저장 프로퍼티는 특정 클래스 또는 구조체의 인스턴스의 부분으로 저장된 상수 또는 변수 입니다.

>Stored properties can be either variable stored properties (introduced by the var keyword) or constant stored properties (introduced by the let keyword).

저장 프로퍼티는 저장 프로퍼티 변수(var 키워드 사용) 또는 저장 프로퍼티 상수(let 키워드 사용)일 수 있습니다.

>You can provide a default value for a stored property as part of its definition, as described in [Default Property Values]. 

[Default Property Values]에 설명한 대로 정의의 부분으로 저장 프로퍼티에 대한 기본값을 제공할 수 있습니다. ?

>You can also set and modify the initial value for a stored property during initialization.

또한 초기화 중에 저장 프로퍼티에 초기값을 설정하고 수정할 수도 있습니다. 

>This is true even for constant stored properties, as described in [Assigning Constant Properties During Initialization].

[Assigning Constant Properties During Initialization]에 설명한 대로 상수 저장 프로퍼티에도 마찬가지 입니다.

```swift=
struct FixedLengthRange {
    var firstValue: Int // 변경 가능
    let length: Int // 변경 불가능
}
var rangeOfThreeItems = FixedLengthRange(firstValue: 0, length: 3)
rangeOfThreeItems.firstValue = 6
```


### Stored Properties of Constant Structure Instances

>If you create an instance of a structure and assign that instance to a constant, you can’t modify the instance’s properties, even if they were declared as variable properties:

구조체의 인스턴스를 만들고 상수를 할당한다면, 변수 프로퍼티로 선언되었다 할지라도 인스턴스의 프로퍼티는 수정할 수 없습니다.

```swift=
struct/class FixedLengthRange {
    var firstValue: Int
}

let rangeOfFourItems = FixedLengthRange(firstValue: 0, length: 4)
rangeOfFourItems.firstValue = 6 // 에러!
```

>This behavior is due to structures being value types. When an instance of a value type is marked as a constant, so are all of its properties.

이 동작은 구조체가 값 타입이기 때문입니다. 값 타입의 인스턴스가 상수로 표시되면, 인스턴스의 프로퍼티 모두 상수로 표시됩니다.

>The same isn’t true for classes, which are reference types. If you assign an instance of a reference type to a constant, you can still change that instance’s variable properties.

클래스는 참조 타입이여서 같지 않습니다. 참조 타입의 인스턴스를 상수로 할당하면, 여전히 인스턴스의 변수 프로퍼티를 바꿀 수 있습니다.
? 왜 클래스는 에러가 안나지? -> 소들이 블로그 참조
 
### Lazy Stored Properties 
 
>A lazy stored property is a property whose initial value isn’t calculated until the first time it’s used.

지연 저장 프로퍼티는 처음 사용될 때까지 초기값은 계산되지 않는 프로퍼티 입니다.

>You indicate a lazy stored property by writing the `lazy` modifier before its declaration.

지연 저장 프로퍼티는 선언 전에 lazy 수정자를 붙여 나타냅니다.

>💡 Note
>You must always declare a lazy property as a variable (with the var keyword), because its initial value might not be retrieved until after instance initialization completes. 
>Constant properties must always have a value before initialization completes, and therefore can’t be declared as lazy.

지연 저장 프로퍼티는 항상 변수로 선언해야합니다.
왜냐하면 인스턴스 초기화가 완료될 때까지 초기값이 검색되지 않을 수 있기 때문입니다.
상수 프로퍼티는 초기화가 완료되기 전에 항상 값을 가져야해서 `lazy`로 선언할 수 없습니다.

>Lazy properties are useful when the initial value for a property is dependent on outside factors whose values aren’t known until after an instance’s initialization is complete.

지연 프로퍼티는 인스턴스의 초기화가 완료될 때까지 값을 알 수 없는 외부 요인에 인해 초기값이 달라질 때 유용합니다.

>Lazy properties are also useful when the initial value for a property requires complex or computationally expensive setup that shouldn’t be performed unless or until it’s needed.

지연 프로퍼티는 프로퍼티의 초기값으로 필요할 때까지 수행하면 안되는 복잡하거나 계산 비용이 많이 드는 경우에도 유용합니다.

```swift=
class DataImporter {
    /*
    DataImporter is a class to import data from an external file.
    The class is assumed to take a nontrivial amount of time to initialize.
    DataImporter는 외부 파일에서 데이터를 가져오는 클래스입니다.
    클래스를 초기화하는 데 상당한 시간이 걸리는 것으로 가정합니다.
    */
    var filename = "data.txt"
    /*
    the DataImporter class would provide data importing functionality here
    DataImporter 클래스는 여기서 데이터 가져오기 기능을 제공합니다.
    */
}

class DataManager {
    lazy var importer = DataImporter()
    var data = [String]()
    /* 
    the DataManager class would provide data management functionality here
    데이터 관리자 클래스는 여기서 데이터 관리 기능을 제공합니다.
    */
}

let manager = DataManager()
manager.data.append("Some data")
manager.data.append("Some more data")
// the DataImporter instance for the importer property has not yet been created

print(manager.importer.filename)
// the DataImporter instance for the importer property has now been created
// Prints "data.txt"
```

>💡 Note
>If a property marked with the `lazy` modifier is accessed by multiple threads simultaneously and the property hasn’t yet been initialized, there’s no guarantee that the property will be initialized only once.

`lazy` 수식어가 표시된 프로퍼티는 여러 쓰레드에서 동시에 접근되고 프로퍼티가 아직 초기화되지 않은 경우 프로퍼티가 한번만 초기화 된다는 보장이 없습니다.

### Stored Properties and Instance Variables ??? -> 오브젝트 c를 비교해보고 알아보자!

>If you have experience with Objective-C, you may know that it provides two ways to store values and references as part of a class instance. 

만약 Objective-C에 대한 경험을 가지고 있다면, 아마도 클래스 인스턴스의 일부로 값과 참조를 저장하는 2가지 방법을 제공한다는 것을 알 수 있습니다.

>In addition to properties, you can use instance variables as a backing store for the values stored in a property.

프로퍼티 외에도 프로퍼티에 저장된 값을 백업 저장소로 인스턴스 변수를 사용할 수 있습니다.
?

>Swift unifies these concepts into a single property declaration. 

Swift는 단일 프로퍼티 선언으로 개념을 통합합니다.

>A Swift property doesn’t have a corresponding instance variable, and the backing store for a property isn’t accessed directly. 

Swift 프로퍼티는 해당 인스턴스 변수가 없으며, 프로퍼티에 백업 저장소에 직접적으로 접근할 수 없습니다. 

>This approach avoids confusion about how the value is accessed in different contexts and simplifies the property’s declaration into a single, definitive statement. 

이 접근법은 다른 컨텍스트에서 값이 어떻게 접근되는지에 대한 혼동을 방지하고 타입의 선언을 하나의 확정적인 컨텍스트로 단순화합니다.

>All information about the property—including its name, type, and memory management characteristics—is defined in a single location as part of the type’s definition.

이름, 타입, 그리고 메모리 관리, 특성을 포함한 프로퍼티에 대한 모든 정보는 타입의 정의에 부분으로 한곳에서 정의됩니다.