## 계산 프로퍼티

- 그떄그떄 특정 연산작업을 수행 한다.
- 저장공간을 갖지 않는다
- 다른 저장 프로퍼티의 값을 읽어 연산을 하거나 다른 프로퍼티에 저장한다. → 고차함수 클로저

저장 프로퍼티 뿐 아니면 추가적으로 클래스, 구조체, 열거형도 계산 프로퍼티를 선언할 수 있다. 이 계산 프로퍼티는 실제 값을 저장하고 있는 것이 아니라 `getter` 와 optinonal한 setter를 제공해 값을 탐색하고 간접적으로 다른 프로퍼티 값을 설정할 수 있는 방법을 제공

```swift
struct Point {
    var x = 0.0, y = 0.0
}
struct Size {
    var width = 0.0, height = 0.0
}
struct Rect {
    var origin = Point()
    var size = Size()
    var center: Point {
        get {
            let centerX = origin.x + (size.width / 2)
            let centerY = origin.y + (size.height / 2)
            return Point(x: centerX, y: centerY)
        }
        set(newCenter) {
            origin.x = newCenter.x - (size.width / 2)
            origin.y = newCenter.y - (size.height / 2)
        }
    }
}
var square = Rect(origin: Point(x: 0.0, y: 0.0),
                  size: Size(width: 10.0, height: 10.0))
let initialSquareCenter = square.center
square.center = Point(x: 15.0, y: 15.0)
print("square.origin is now at (\(square.origin.x), \(square.origin.y))")
// "square.origin is now at (10.0, 10.0)" 출
```

### Setter 선언의 간랸한 표현

앞의 코드에서 `Setter` 의 인자 이름을 아래와 같이 `set(newCenter)` 라고 명시 했지만, 이렇게 `(newCenter)` 라고 인자 이름을 지정하지 않으면 인자 기본 이름인 `newValue` 를 사용할 수 있다.

```swift
struct AlternativeRect {
    var origin = Point()
    var size = Size()
    var center: Point {
        get {
            let centerX = origin.x + (size.width / 2)
            let centerY = origin.y + (size.height / 2)
            return Point(x: centerX, y: centerY)
        }
        set {
            origin.x = newValue.x - (size.width / 2)
            origin.y = newValue.y - (size.height / 2)
        }
    }
}
```

위 코드에서는 `set` 메소드 안에서 인자 이름을 지정하지 않았는데도 `newValue.x`, `newValue.y` 를 사용할 수 있다.

### 읽기 전용 계산 프로퍼티

`getter` 만 있고 `setter` 를 제공하지 않는 계산된 프로퍼티를 읽기 전용 계산 프로퍼티 라고함.
→ 보통 읽기전용(read-only)이라 함은 한번 값이 정해지면 변하지 않기 때문에 `let` 으로 선언하는 것이 맞으나 계산된 프로퍼티는 읽기전용(read-only)이라 하더라고 계산 값에 따라 값이 변할 수 있기 때문에 `var` 로 선언

다음 코드는 `volume` 이라는 읽기전용 계산 프로퍼티를 사용한 예 입니다.

```swift
struct Cuboid {
    var width = 0.0, height = 0.0, depth = 0.0
    var volume: Double {
        return width * height * depth
    }
}
let fourByFiveByTwo = Cuboid(width: 4.0, height: ₩ depth: 2.0)
print("the volume of fourByFiveByTwo is \(fourByFiveByTwo.volume)")
// "the volume of fourByFiveByTwo is 40.0" 출력
```