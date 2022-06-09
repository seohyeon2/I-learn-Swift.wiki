## 사전(Dictionaries)

> **Note**
Swift의 `Dictionary` 타입은 `Foundation` 클래스의 `NSDictionary` 를 bridge한 타입
> 

### 딕셔너리 형태는 어디서, 왜 사용할까?

- 값은 중복이 가능하지만 key는 중복이 불가능하다.
- key만의 타입, value의 자료형 은 같아야 한다.
- Json 형태로 데이터를 보낼 경우에 사용하지 않을까??

### 축약형 Dictionary

[Key: Value] 형태로 Dictionary를 선언해 사용할 수 있음.

### 빈 Dictionary의 생성

```swift
var nameOfIntegers = [Int: String]()
[1: "hi"]
```

```swift
nameOfIntegers[16] = "sixteen"
nameOfIntergers [:]
// 초기화
```

### 리터럴를 이용한 Dictionary의 생성

`[key 1: value1, key 2: value 2, key 3: value 3, key 4: value4]` 형태로 사전을 선언할 수 있다.

```swift
var airports: [String: String] = ["YYZ": "Toronto Pearson", "DUB": "Dublin"]
```

### Dictionary의 접근과 변경

갯수확인 → `.count`

```swift
print("The airports dictionary contains \(airports.count) items.")
// The airports dictionary contains 2 items.
```

빈 Dictionary 확인 → `.isEmpty`

```swift
if airports.isEmpty {
    print("The airports dictionary is empty.")
} else {
    print("The airports dictionary is not empty.")
}
// The airports dictionary is not empty.
```

값 할당 → [key] = [value]

```swift
airports["LHR"] = "London"
// the airports dictionary now contains 3 items
```