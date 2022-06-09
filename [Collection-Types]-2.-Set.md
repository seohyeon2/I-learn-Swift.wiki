# Collection Types

## Sets

>A *set* stores distinct values of the same type in a collection with no defined ordering.

Set은 같은 타입의 분명한 값이 순서가 정의되지 않은 채로 컬렉션에 저장되어 있습니다.

>You can use a set instead of an array when the order of items isn’t important, or when you need to ensure that an item only appears once.

당신은 항목의 순서가 중요하지 않거나 항목이 한 번만 나타난 것을 보장할 필요가 있을 때 배열대신 Set을 사용할 수 있습니다.

>💡 Note
>Swift’s `Set` type is bridged to Foundation’s `NSSet` class.
For more information about using `Set` with Foundation and Cocoa, see [Bridging Between Set and NSSet](https://developer.apple.com/documentation/swift/set#2845530).

Swift의 Set 타입은 Foundation 프레임워크의 NSSet 클래스로 형성되어 있습니다.
Foundation과 Cocoa에서 Set을 사용하는 것에 대한 더 많은 정보는 링크를 참고하세요.


### Hash Values for Set Types

>A type must be *hashable* in order to be stored in a set—that is, the type must provide a way to compute a *hash value* for itself.

Set에 저장되려면 반드시 hashable(해쉬가 될 수 있는)한 타입이어야 합니다.
즉, 타입 스스로 해쉬 값을 계산할 수 있는 방법을 반드시 제공해야 합니다. 

? 왜 해쉬 사용하는지
? 헥사값
? 그럼 해쉬가 아닌건 무엇인지


>A hash value is an `Int`value that’s the same for all objects that compare equally, such that if `a == b`, the hash value of `a`is equal to the hash value of `b`.

해시 값은 동등하게 비교되는 모든 객체에 대해 동일한 Int 값이며, 
만약 `a == b`일 경우, `a`의 해시 값은 `b`의 해시 값과 같습니다.

>All of Swift’s basic types (such as `String`, `Int`, `Double`, and `Bool`) are hashable by default, and can be used as set value types or dictionary key types.

Swift의 모든 기본 타입(String, Int, Double, Bool)은 기본적으로 hashable하고, 
Set 값 타입이나 Dictionary의 Key 타입으로서 사용할 수 있습니다.
 
>Enumeration case values without associated values (as described in [Enumerations](https://docs.swift.org/swift-book/LanguageGuide/Enumerations.html)) are also hashable by default.

(열거형 아티클에 적힌)연관값 없는 열거형 케이스 또한 기본적으로 hashable 합니다.

>💡 Note
>You can use your own custom types as set value types or dictionary key types by making them conform to the `Hashable` protocol from the Swift standard library.
>For information about implementing the required `hash(into:)` method, see `[Hashable](https://developer.apple.com/documentation/swift/hashable)`. 
>For information about conforming to protocols, see [Protocols](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html).

Swift 표준 라이브러리의 Hashable 프로토콜에 맞게 사용자 정의 타입을 Set 값 타입 또는 Dictionary의 Key 타입으로 사용할 수 있습니다.
필요한 해시(into:) 메서드를 구현하는 방법에 대한 자세한 내용은 Hashable을 참조하십시오.
프로토콜 준수에 대한 자세한 내용은 프로토콜을 참조하십시오.

### Set Type Syntax

>The type of a Swift set is written as `Set<Element>`, where `Element` is the type that the set is allowed to store. 

Swift 타입의 Set은 `Set<Element>` 로 표기합니다, 여기서 `Element`는 Set이 저장할 수 있는 타입입니다.


>Unlike arrays, sets don’t have an equivalent shorthand form.

배열과 달리, Set은 동등한 약식 형식이 없습니다.

### Creating and Initializing an Empty Set

>You can create an empty set of a certain type using initializer syntax:

초기화 구문을 사용하여 타입을 포함한 빈 Set을 만들 수 있습니다.

```swift
var letters = Set<Character>()
```

>💡 Note
>The type of the `letters`variable is inferred to be `Set<Character>`, from the type of the initializer.

`letters`변수의 타입은 이니셜라이저 타입에서 `Set<Character>`이 유추됩니다.

> Alternatively, if the context already provides type information, such as a function argument or an already typed variable or constant, you can create an empty set with an empty array literal:

또는 context가 함수 인수 또는 이미 준비된 변수 또는 상수와 같은 형식 정보를 이미 제공하는 경우, 빈 배열 리터럴을 사용하여 빈 Set을 만들 수 있습니다.

```swift
letters.insert("a")
letters = []
```

### Creating a Set with an Array Literal

>You can also initialize a set with an array literal, as a shorthand way to write one or more values as a set collection.

하나 이상의 값을 Set 컬렉션으로 작성하는 약식 방법으로 배열 리터럴을 사용하여 Set을 초기화할 수도 있습니다.

```swift
var favoriteGenres: Set<String> = ["Rock", "Classical", "Hip hop"]
```

>A set type can’t be inferred from an array literal alone, so the type `Set` must be explicitly declared. 

Set 타입은 배열 리터럴만으로는 유추할 수 없으므로 형식 `Set`을 명시적으로 선언해야 합니다.  

>However, because of Swift’s type inference, you don’t have to write the type of the set’s elements if you’re initializing it with an array literal that contains values of just one type. 

그러나 Swift의 타입 추론 때문에 한 타입의 값만 포함하는 배열 리터럴로 초기화하는 경우 Set 요소의 타입을 작성할 필요가 없습니다.

>The initialization of `favoriteGenres` could have been written in a shorter form instead

`favoriteGenres`의 초기화는 대신 더 짧은 형식으로 작성되었을 수 있습니다.

```swift
var favoriteGenres: Set = ["Rock", "Classical", "Hip hop"]
```

>Because all values in the array literal are of the same type, Swift can infer that `Set<String>` is the correct type to use for the `favoriteGenres` variable.

배열 리터럴의 모든 값이 동일한 타입이기 때문에 Swift는 해당 타입이 `favoriteGenres` 변수 `Set<String>`에 사용할 올바른 타입임을 유추할 수 있습니다.

### Accessing and Modifying a Set

>You access and modify a set through its methods and properties.

메서드와 속성을 통해 Set에 접근하고 수정합니다.

>To find out the number of items in a set, check its read-only `count` property

세트의 항목 수를 확인하려면 읽기 전용 `count`속성 을 확인하세요.

`insert(_:)` 메서드를 호출하여 Set에 새 항목을 추가할 수 있습니다.

`remove(_:)` 메서드를 호출하여 Set에 구성원인 경우 항목을 제거하고,

제거된 값을 반환하거나 Set에 포함되지 않는 경우 nil을 반환합니다.

`removeAll()`로 모든 항목 다 지울 수 있습니다.

`contains(_:)` 로 Set에 특정 항목이 포함되어 있는지 확인도 가능합니다.

### Iterating Over a Set

>You can iterate over the values in a set with a `for`-`in` loop.

`for - in`루프 를 사용하여 Set의 값을 반복할 수 있습니다.

```swift
for genre in favoriteGenres.sorted() {
    print("\(genre)")
}
```

>Swift’s `Set` type doesn’t have a defined ordering. 

Swift의 `Set`타입에는 정의된 순서가 없습니다.

>To iterate over the values of a set in a specific order, use the `sorted()` method, which returns the set’s elements as an array sorted using the `<` operator.

특정 순서로 Set의 값을 반복하려면 Set의 요소를 연산자 `sorted()`를 사용하여 정렬된 배열로 반환하는 메서드를 사용합니다.

---

## Performing Set Operations

>You can efficiently perform fundamental set operations, such as combining two sets together, determining which values two sets have in common, or determining whether two sets contain all, some, or none of the same values.

두 Set를 함께 결합하거나, 두 Set가 공통적으로 갖는 값을 결정하거나, 두 Set에 동일한 값이 모두 포함되어 있는지, 일부가 포함되어 있는지 또는 전혀 포함되어 있지 않은지 확인하는 것과 같은 기본 Set 작업을 효율적으로 수행할 수 있습니다.

### Fundamental Set Operations

<img width="817" alt="스크린샷 2022-06-04 오후 12 32 12" src="https://user-images.githubusercontent.com/50102522/171979421-03b69688-a753-4ec4-ac64-5fe88b55e0e3.png">


>Use the `intersection(_:)` method to create a new set with only the values common to both sets.

이 `intersection(_:)` 메서드를 사용하여 두 Set에 공통적인 값만 있는 새 집합을 만듭니다.

>Use the `symmetricDifference(_:)` method to create a new set with values in either set, but not both.

이 `symmetricDifference(_:)` 메서드를 사용하여 둘 중 하나의 값이 포함된 새 집합을 생성합니다.

>Use the `union(_:)` method to create a new set with all of the values in both sets.

이 `union(_:)` 메서드를 사용하여 두 집합의 모든 값을 사용하여 새 집합을 만듭니다.

>Use the `subtracting(_:)` method to create a new set with values not in the specified set.

이 `subtracting(_:)` 메서드를 사용하여 지정된 집합에 없는 값으로 새 집합을 만듭니다.

```swift
let oddDigits: Set = [1, 3, 5, 7, 9]
let evenDigits: Set = [0, 2, 4, 6, 8]
let singleDigitPrimeNumbers: Set = [2, 3, 5, 7]

oddDigits.union(evenDigits).sorted()
// [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
oddDigits.intersection(evenDigits).sorted()
// []
oddDigits.subtracting(singleDigitPrimeNumbers).sorted()
// [1, 9]
oddDigits.symmetricDifference(singleDigitPrimeNumbers).sorted()
// [1, 2, 9]
```

### Set Membership and Equality

>The illustration below depicts three sets—`a`, `b`and `c`
—with overlapping regions representing elements shared among sets. 

아래 그림은 세 집합(a, b, c)을 나타내며, 집합 간에 공유되는 요소를 나타내는 영역이 겹칩니다.

>Set `a`is a *superset* of set `b`, because `a`contains all elements in `b`.

집합 a는 집합 b의 상위 집합인데, 이는 a가 b의 모든 원소를 포함하기 때문이다.

>Conversely, set `b`is a *subset* of set `a`, because all elements in `b` are also contained by `a`. 

반대로, 집합 b는 집합 a의 부분집합인데, 이는 b의 모든 원소들도 a에 의해 포함되기 때문이다.

>Set `b` and set `c`are *disjoint* with one another, because they share no elements in common.

공통 요소를 공유하지 않기 때문에 set b 와 set c는 서로 분리됩니다.

>Use the “is equal” operator (`==`) to determine whether two sets contain all of the same values.

"같음" 연산자( `==`)를 사용하여 두 집합에 동일한 값이 모두 포함되어 있는지 확인합니다.

>Use the `isSubset(of:)` method to determine whether all of the values of a set are contained in the specified set.

이  `isSubset(of:)`메서드를 사용하여 집합의 모든 값이 지정된 집합에 포함되어 있는지 여부를 확인합니다.

>Use the `isSuperset(of:)` method to determine whether a set contains all of the values in a specified set.

이  `isSuperset(of:)` 메서드를 사용하여 집합에 지정된 집합의 모든 값이 포함되어 있는지 확인합니다.

>Use the `isStrictSubset(of:)` or `isStrictSuperset(of:)` methods to determine whether a set is a subset or superset, but not equal to, a specified set.

`isStrictSubset(of:)`또는 메서드를 사용하여 `isStrictSuperset(of:)`집합이 하위 집합인지 상위 집합인지 확인하지만 지정된 집합과 같지는 않습니다.

>Use the `isDisjoint(with:)` method to determine whether two sets have no values in common.

이 `isDisjoint(with:)` 메서드를 사용하여 두 집합에 공통된 값이 없는지 여부를 확인합니다.

참고 
- [https://woongsios.tistory.com/145](https://woongsios.tistory.com/145)
- [https://docs.swift.org/swift-book/LanguageGuide/CollectionTypes.html]
