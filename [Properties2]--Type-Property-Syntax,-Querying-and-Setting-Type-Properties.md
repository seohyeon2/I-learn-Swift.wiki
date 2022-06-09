# Type Properties
- 타입 프로퍼티
Instance properties are properties that belong to an instance of a particular type.
- 인스턴스 프로퍼티는 특정 타입의 인스턴스에 속하는 프로퍼티입니다.

Every time you create a new instance of that type, it has its own set of property values, separate from any other instance.
- 이 타입의 인스턴스를 만들 때 마다 다른 인스턴스와 분리된 고유한 프로퍼티 값의 집합이 있습니다.

You can also define properties that belong to the type itself, not to any one instance of that type. 
- 해당 타입의 인스턴스가 아닌 타입 자체에 속하는 프로퍼티를 정의 할수도 있습니다.

There will only ever be one copy of these properties, no matter how many instances of that type you create.
- 얼마나 많은 인스턴스들을 만드는지 상관없이 이런 타입의 복사본은 하나만 존재 합니다.

These kinds of properties are called type properties.
- 이런 종류의 프로퍼티를 타입 프로퍼티라고 부릅니다.

Type properties are useful for defining values that are universal to all instances of a particular type, such as a constant property that all instances can use (like a static constant in C), or a variable property that stores a value that’s global to all instances of that type (like a static variable in C).
- 타입 프로퍼티는 모든 인스턴스가 사용 할 수 있는 타입입니다. (예를 들면 static 상수 처럼), 또는 모든 인스턴스에 변수 전역적인 값을 저장하는 변수 프로퍼티와 같이 특정 타입의 모든 인스턴스에 보편적인 값을 정의하는데 유용합니다.(C의 정적변수와 같은)

Stored type properties can be variables or constants. Computed type properties are always declared as variable properties, in the same way as computed instance properties.
- 저장 타입 프로퍼티는 변수이거나 상수일 수 있습니다. 계산 타입 프로퍼티는 항상 계산 프로퍼티 타입과 같은 방식으로 변수로 선언됩니다.

NOTE

Unlike stored instance properties, you must always give stored type properties a default value. 
- 저장 프로퍼티와는 달리 타입 인스턴스에서는 항상 기본값을 제공해야 합니다.

This is because the type itself doesn’t have an initializer that can assign a value to a stored type property at initialization time.
- 이렇게 하는 이유는 초기화 시 저장 타입 프로퍼티에 값을 할당할 수 있는 이니셜라이져가 없기 때문입니다.

Stored type properties are lazily initialized on their first access. 
- 저장 타입 프로퍼티는 처음 접근 할때 느리게 초기화 됩니다.

They’re guaranteed to be initialized only once, even when accessed by multiple threads simultaneously, and they don’t need to be marked with the lazy modifier.
- 멀티 스레드 환경에서도 한번만 초기화 되도록 보장되며 lazy키워드를 붙여줄 필요가 없습니다.

## Type Property Syntax
- 타입프로퍼티 구문

In C and Objective-C, you define static constants and variables associated with a type as global static variables.
- C와 오브젝트C에서는 스테틱 상수와 타입에 관련된 변수를 전역 스태틱 변수로 정의합니다.

In Swift, however, type properties are written as part of the type’s definition, within the type’s outer curly braces, and each type property is explicitly scoped to the type it supports.
- 그러나, 스위프트에서는 타입 프로퍼티는 타입정의의 일부분으로 작성되며 각 타입 프로퍼티는 지원한 타입의 범위가 명시됩니다.

You define type properties with the static keyword.
- 스테틱 키워드로 타입 프로퍼티를 정의 합니다.

For computed type properties for class types, you can use the class keyword instead to allow subclasses to override the superclass’s implementation. 
- 계산 프로퍼티의 경우에는 class키워드를 static키워드대신 사용하여 하위 클래스가 상위 클래스의 구현을 재정의하도록 할 수 있습니다.

The example below shows the syntax for stored and computed type properties:
- 아래의 예시에는 저장, 계산 프로퍼티의 구문을 보여주고 있습니다.

```swift=

struct SomeStructure {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 1
    }
}
enum SomeEnumeration {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 6
    }
}
class SomeClass {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 27
    }
    class var overrideableComputedTypeProperty: Int {
        return 107
    }
}
```
NOTE
The computed type property examples above are for read-only computed type properties, but you can also define read-write computed type properties with the same syntax as for computed instance properties.
- 위의 계산 프로퍼티 예제는 읽기전용 계산프로퍼티에 대한 것이지만 읽기-쓰기가 가능한 계산 타입 프로퍼티도 동일하게 정의 할 수 있습니다.

## Querying and Setting Type Properties
- 타입프로퍼티와 쿼링(?? 데이터베이스에서 원하는 정보를 가져오고 작성한다 ??)

Type properties are queried and set with dot syntax, just like instance properties.
- 타입프로퍼티는 .구문을 통해서, 인스턴스 프로퍼티와 마찬가지로 쿼리되고 설정되어 집니다

However, type properties are queried and set on the type, not on an instance of that type. For example:
- 타입프로퍼티는 해당 타입을 갖는 인스턴스가 아니라 타입자체에서 쿼리되고 설정됩니다. 예를들어 :
```swift=
print(SomeStructure.storedTypeProperty)
// Prints "Some value."
SomeStructure.storedTypeProperty = "Another value."
print(SomeStructure.storedTypeProperty)
// Prints "Another value."
print(SomeEnumeration.computedTypeProperty)
// Prints "6"
print(SomeClass.computedTypeProperty)
// Prints "27"
````

The examples that follow use two stored type properties as part of a structure that models an audio level meter for a number of audio channels. 
- 다음 예제에서는 여러 오디오 체널에서의 오디오 레벨 측정기를 모델링 하는 두개의 저장 프로퍼티를 사용합니다.
Each channel has an integer audio level between 0 and 10 inclusive.
- 각 체널에는 0부터 10레벨까지 있습니다.

The figure below illustrates how two of these audio channels can be combined to model a stereo audio level meter.
- 아래의 그림은 두개의 오디오 체널을 결합하여 스테레오 오디오 레벨 측정기를 모델링 하는 방법을 보여줍니다.
When a channel’s audio level is 0, none of the lights for that channel are lit. 
- 체널의 오디오 레벨이 0일때는 해당 체널의 표시등이 켜지지 않습니다.
When the audio level is 10, all of the lights for that channel are lit. 
- 오디오 레벨이 10일 때는 해당 체널의 모든 표시등이 켜집니다.
In this figure, the left channel has a current level of 9, and the right channel has a current level of 7:
- 이그림에서 왼쪽 체널의 현재 레벨은 9이고 오른쪽 체널의 현재 레벨은 7입니다.

![](https://i.imgur.com/E7E9aJh.png)

The audio channels described above are represented by instances of the AudioChannel structure:
- 위에서 설명한 오디오 체널은 AudioChannel구조체의 인스턴스로 표현되어 집니다.
```swift
struct AudioChannel {
    static let thresholdLevel = 10
    static var maxInputLevelForAllChannels = 0
    var currentLevel: Int = 0 {
        didSet {
            if currentLevel > AudioChannel.thresholdLevel {
                // cap the new audio level to the threshold level
                currentLevel = AudioChannel.thresholdLevel
            }
            if currentLevel > AudioChannel.maxInputLevelForAllChannels {
                // store this as the new overall maximum input level
                AudioChannel.maxInputLevelForAllChannels = currentLevel
            }
        }
    }
}
```
The AudioChannel structure defines two stored type properties to support its functionality. 
- AudioChannel구조체는 기능적인 지원을 위해 두개의 저장 타입 프로퍼티를 정의 합니다.

The first, thresholdLevel, defines the maximum threshold value an audio level can take. 
- 첫번째, thresholdLevel는 오디로 레벨의 최댓값을 정의합니다.

This is a constant value of 10 for all AudioChannel instances.
- 모든 오디오 체널 인스턴스에서 10의 상수값을 갖습니다.
If an audio signal comes in with a higher value than 10, it will be capped to this threshold value (as described below).
- 오디오 신호가 10보다 높은값으로 들어오는 경우 이것은 임계값으로 제한됩니다.(아래 참조)

The second type property is a variable stored property called maxInputLevelForAllChannels.
- 두번째 타입프로퍼티는 변수 저장 프로퍼티 maxInputLevelForAllChannels입니다.

This keeps track of the maximum input value that has been received by any AudioChannel instance.
- 이것은 모든 오디오체널 인스턴스에서 수신한 최대 입력값을 추적합니다.
It starts with an initial value of 0.
- 이것은 초기 값 0으로 시작합니다.

The AudioChannel structure also defines a stored instance property called currentLevel, which represents the channel’s current audio level on a scale of 0 to 10.
- 오디오체널 구조체는 현재 오디오 레벨을 0~10 레벨로 나타내는 저장 인스턴스 프로퍼티를 정의 합니다, 

The currentLevel property has a didSet property observer to check the value of currentLevel whenever it’s set. This observer performs two checks:
- currentLevel프로퍼티에는 값이 설정될때 마다 체크하는 didSet프로퍼티 감시자가 설정이 되어 있습니다. 이 감시자는 두가지 검사를 수행합니다.

If the new value of currentLevel is greater than the allowed thresholdLevel, the property observer caps currentLevel to thresholdLevel.
- 새로운 값인 currentLevel이 허용된 thresholdLevel값보다 크면 프로퍼티 감시자는 현재의 레벨을 thresholdLevel로 제한합니다.

If the new value of currentLevel (after any capping) is higher than any value previously received by any AudioChannel instance, the property observer stores the new currentLevel value in the maxInputLevelForAllChannels type property.
- (제한 후) currentLevel의 새로운 값이 이전의 값보다 크면 프로퍼티 감시자는 새로운 값을 maxInputLevelForAllChannels타입 프로퍼티에 저장합니다.

NOTE

In the first of these two checks, the didSet observer sets currentLevel to a different value.
- 이 두번의 체크에서, didSet 감시자는 currentLevel을 다른 값으로 설정합니다.
This doesn’t, however, cause the observer to be called again.
- 하지만 이로 인해 새로운 감시자가 호출되지는 않습니다.

You can use the AudioChannel structure to create two new audio channels called leftChannel and rightChannel, to represent the audio levels of a stereo sound system:
- AudioChannel구조체를 사용하여 스테레오 사운드 시스템의 오디오 레벨을 대표하는 두개의 새로운 오디오 체널을 만들 수 있습니다. (leftChannel and rightChannel),
```swift=
var leftChannel = AudioChannel()
var rightChannel = AudioChannel()
```

If you set the currentLevel of the left channel to 7, you can see that the maxInputLevelForAllChannels type property is updated to equal 7:
- 왼쪽 체널을 currentLevel로 설정하고 레벨7을 설정하면 maxInputLevelForAllChannels가 다음과 같이 7로 업데이트 되는 것을 볼 수 있습니다.

```swift
leftChannel.currentLevel = 7
print(leftChannel.currentLevel)
// Prints "7"
print(AudioChannel.maxInputLevelForAllChannels)
// Prints "7"
```
If you try to set the currentLevel of the right channel to 11, you can see that the right channel’s currentLevel property is capped to the maximum value of 10, and the maxInputLevelForAllChannels type property is updated to equal 10:
- 오른쪽 체널의 currentLevel을 11로 설정하려고 하면, 오른쪽 체널의 currentLevel프로퍼티는 최대 10레벨로 제한되어 지는 것을 확인 할 수 있고 maxInputLevelForAllChannels값은 10으로 업데이트 되는것을 알 수 있다.
```swift=
rightChannel.currentLevel = 11
print(rightChannel.currentLevel)
// Prints "10"
print(AudioChannel.maxInputLevelForAllChannels)
// Prints "10"
```