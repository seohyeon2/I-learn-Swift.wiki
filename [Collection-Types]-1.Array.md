# **Collection Types(컬렉션 타입)**

**Collection Types**

 콜렉션 타입

Swift provides three primary *collection types*, known as arrays, sets, and dictionaries, for storing collections of values. Arrays are ordered collections of values. Sets are unordered collections of unique values. Dictionaries are unordered collections of key-value associations.

 - 스위프트에서는 3개의 arrays, sets, dictionaries로 알려진 기본 컬렉션 타입 3가지를 제공합니다. 배열은 정렬된 값 모음(순서가 있는) 입니다. Set(집합)은 정렬되지 않은 (순서가 없는) 값의 컬렉션입니다. dictionary는 key-value의 연관성을 따르는 순서가 없는 컬렉션입니다.


![](https://docs.swift.org/swift-book/_images/CollectionTypes_intro_2x.png)


Arrays, sets, and dictionaries in Swift are always clear about the types of values and keys that they can store. This means that you can’t insert a value of the wrong type into a collection by mistake. It also means you can be confident about the type of values you will retrieve from a collection.

 - Array, Sets, 그리고 dictinaies는 저장할 수 있는 값과 키의 타입에 대해 항상 명확해야 하고 이는 실수로 잘못된 타입의 값을 삽입하는 것은 불가능함을 의미합니다.(같은 타입의 값만 담을 수 있다.) 

NOTE
Swift’s array, set, and dictionary types are implemented as *generic collections*. For more about generic types and collections, see [[Generics](https://docs.swift.org/swift-book/LanguageGuide/Generics.html)](https://docs.swift.org/swift-book/LanguageGuide/Generics.html).

스위프트의 array, set, dicitionary는 일반 컬렉션 타입으로 구현됩니다. 제네릭 타입 및 컬렉션에 대한 자세한 내용은 제네릭부분을 참조.

**Mutability of Collections**

Collection 의 가변성

If you create an array, a set, or a dictionary, and assign it to a variable, the collection that’s created will be *mutable*. This means that you can change (or *mutate*) the collection after it’s created by adding, removing, or changing items in the collection. If you assign an array, a set, or a dictionary to a constant, that collection is *immutable*, and its size and contents can’t be changed.

 - array, set, dicitonary는 변수에 할당하면 변경이 가능합니다. 즉, 컬렉션의 항목을 추가하거나 제거 또는 변경하여 컬렉션이 생성된 후에도 컬렉션을 변경 할 수 있습니다. 반대로 상수에 할당하게 되면 해당 컬렉션은 항목 추가 제거 또는 변경을 할 수 없으며 크기와 내용을 변경할 수 없습니다

NOTE
It’s good practice to create immutable collections in all cases where the collection doesn’t need to change. Doing so makes it easier for you to reason about your code and enables the Swift compiler to optimize the performance of the collections you create.

  컬렉션을 변경할 필요가 없는 경우에는 상수로 선언하는 것이 좋습니다. 상수로 선언하게 되면 코드에 대해 더 쉽게 추론이 가능해지고 Swift 컴파일러가 생성한 컬렉션의 성능을 최적화할 수 있습니다. 

**Arrays( 배열)**

An *array* stores values of the same type in an ordered list. The same value can appear in an array multiple times at different positions.

 - 배열은 순서가 있는 같은 타입의 값을 저장하고 중복이 가능합니다.

NOTE(이 부분 이해가 안됨 같이 얘기하면 좋을듯)
Swift’s `Array` type is bridged to Foundation’s `NSArray` class.

 - 스위프트 배열타입은 Foundation의 NSArray클래스와 연결되어 있다.
For more information about using `Array` with Foundation and Cocoa, see [Bridging Between Array and NSArray](https://developer.apple.com/documentation/swift/array#2846730).

 - 배열을 Foundation과 Cocoa와 함께 사용하는 방법에 대한 자세한 내용은 [Bridging Between Array and NSArray](https://developer.apple.com/documentation/swift/array#2846730).를 참조하세요.

**Array Type Shorthand Syntax**

 배열 타입 단축 구문
The type of a Swift array is written in full as `Array<Element>`, where `Element` is the type of values the array is allowed to store. You can also write the type of an array in shorthand form as `[Element]`. Although the two forms are functionally identical, the shorthand form is preferred and is used throughout this guide when referring to the type of an array.

 - 배열을 선언할 때 기본형은 Array<Element>이고 여기서 Element는 배열에 담기는 값의 타입을 따릅니다.

 - 배열 선언의 축약형은 [Element]로 하면 되고 두 형식은 기능적으로 동일하지만 축약형을 더 선호하며 이 가이드 전체에서 축약형을 사용할 것이다.

**Creating an Empty Array**

빈 배열 만들기
You can create an empty array of a certain type using initializer syntax:

 - 초기화구문을 사용하여 특정유형의 빈 배열을 만들 수 있다.

```swift
var someInts: [Int] = []
print("someInts is of type [Int] with \\(someInts.count) items.")
// Prints "someInts is of type [Int] with 0 items."
```

Note that the type of the `someInts` variable is inferred to be `[Int]` from the type of the initializer.

 - someInts의 유형은 이니셜라이저의 유형에서 유추 될 수 있다. [Int]

Alternatively, if the context already provides type information, such as a function argument or an already typed variable or constant, you can create an empty array with an empty array literal, which is written as `[]` (an empty pair of square brackets):
 - 또는 변수와 상수의 타입을 이미 제공 받고 있는 경우 빈 배열 리터럴을 사용하여 빈배열로 만들어 줄 수 있고 이것은 []으로 작성된다.

```swift
someInts.append(3)
// someInts now contains 1 value or type Int
//[3]
someInt = []
// someInts is now an empty array, but is still of type [Int]
//[]
```

**Creating an Array with a Default Value**

 기본값으로 배열 만들기
Swift’s `Array` type also provides an initializer for creating an array of a certain size with all of its values set to the same default value. You pass this initializer a default value of the appropriate type (called `repeating`): and the number of times that value is repeated in the new array (called `count`):

 스위프트의 Array타입은 이니셜라이저를 통해 특정  크기의 배열을 생성 할 수 있다. 이 이니셜라이저에 적절한 타입의 기본값(repeating)을 전달하고 해당 값이 새로운 배열에서 반복되는 횟수(count)를 전달한다.

```swift
var threeDoubles = Array(repeating: 0.0, count: 3)
// threeDoubles is of type [Double], and equals [0.0, 0.0, 0.0]
```

**Creating an Array by Adding Two Arrays Together**

 - 두개의 배열을 함께 추가하여 새로운 배열 만들기

You can create a new array by adding together two existing arrays with compatible types with the addition operator (`+`). The new array’s type is inferred from the type of the two arrays you add together:

 더하기 연산자 “+”를 이용하여 서로 같은 유형의 기존 배열 두개를 합쳐서 새로운 배열을 만들 수 있다. 새 배열의 유형은 함께 추가하는 두 배열의 유형에서 유추 할 수 있다.

```swift
var anotherThreeDoubles = Array(repeating: 2.5, count: 3)
// anotherThreeDoubles is of type [Double], and equals [2.5, 2.5, 2.5]
var sixDoubles = threeDoubles + anotherThreeDoubles
// sixDoubles is inferred as [Double], and equals [0.0, 0.0, 0.0, 2.5, 2.5, 2.5]
```

**Creating an Array with an Array Literal**

 배열 리터럴로 배열 만들기
 You can also initialize an array with an *array literal*, which is a shorthand way to write one or more values as an array collection. An array literal is written as a list of values, separated by commas, surrounded by a pair of square brackets:

 하나 혹은 그 이상의 값을 배열 컬렉션으로 쓰는 축약형 배열 리터럴로 초기화 할수도 있다. 배열 리터럴은 한 쌍의 대괄호로 묶인 쉼표로 구분된 값 목록으로 작성된다.

[`value 1`, `value 2`, `value 3`]

The example below creates an array called `shoppingList` to store `String` values:

아래의 예에서는 ShoppingList배열에 문자열 값을 저장한다.

```swift
var shoppingList: [String] = ["Eggs", "Milk"]
// shoppingList has been initialized with two initial items
```

The `shoppingList` variable is declared as “an array of string values”, written as `[String]`. Because this particular array has specified a value type of `String`, it’s allowed to store `String` values only. Here, the `shoppingList` array is initialized with two `String` values (`"Eggs"` and `"Milk"`), written within an array literal.

  shoppingList변수는 문자열 배열로 선언되고 이 배열은 문자열 타입을 지정했기 때문에 문자열만 저장할 수 있습니다. 여기서 배열은 배열 리터럴 내에 작성된 Eggs, Milk로 초기화 된다.

NOTE
The `shoppingList` array is declared as a variable (with the `var` introducer) and not a constant (with the `let` introducer) because more items are added to the shopping list in the examples below.

shoppingList 배열은 더 많은 항목이 추가되기 때문에 상수가 아니라 변수로 선언했다.

In this case, the array literal contains two `String` values and nothing else. This matches the type of the `shoppingList` variable’s declaration (an array that can only contain `String` values), and so the assignment of the array literal is permitted as a way to initialize `shoppingList` with two initial items.

 이 경우에는 배열 리터럴에 두개의 문자열 값만 포함되어 있다. 이는 shoppingList변수의 타입과 일치 하므로 두개의 초기 항목 문자열 값으로 초기화하는 방법으로 배열 리터럴의 할당이 허용된다.

Thanks to Swift’s type inference, you don’t have to write the type of the array if you’re initializing it with an array literal containing values of the same type. The initialization of `shoppingList` could have been written in a shorter form instead:

 스위프트의 타입 추론 덕분에 동일한 유형의 값을 포함하는 배열 리터럴로 초기화 하는 경우 배열 유형을 작성할 필요가 없다. 타입을 생략가능
`1. var shoppingList = ["Eggs", "Milk"]`

Because all values in the array literal are of the same type, Swift can infer that `[String]` is the correct type to use for the `shoppingList` variable.

 배열 리터럴의 모든 값이 동일 타입이기 때문에 스위프트는 해당 타입이 [String]임을  유추 할 수 있다.

**Accessing and Modifying an Array**

Array 엑세스 및 수정

You access and modify an array through its methods and properties, or by using subscript syntax.

 메서드 및 프로퍼티를 통해 배열에 접근하고 수정한다. 
To find out the number of items in an array, check its read-only `count` property:

 배열의 항목 수를 찾으려면 count를 확인해라(읽기전용)

```swift
print("The shopping list contains \\(shoppingList.count) items.")
// Prints "The shopping list contains 2 items."

```

Use the Boolean `isEmpty` property as a shortcut for checking whether the `count` property is equal to `0`:

 프로퍼티의 카운트가 0인지 확인하기 위한 Bool타입 속성(배열이 비었는지 확인)

```swift
if shoppingList.isEmpty {
print("The shopping list is empty.")
			} else {
print("The shopping list isn't empty.")
}

// Prints "The shopping list isn't empty."

```

You can add a new item to the end of an array by calling the array’s `append(_:)` method:

 append(_:)를 사용하여 배열 끝에 새 항목을 추가 할 수 있다.

```swift
shoppingList.append("Flour")
// shoppingList now contains 3 items, and someone is making pancakes
```

Alternatively, append an array of one or more compatible items with the addition assignment operator (`+=`): +=또는 추가 할당 연산자()를 사용하여 하나이상의 호환 가능한 배열을 추가한다.

```swift
shoppingList += ["Baking Powder"]
// shoppingList now contains 4 items
shoppingList += ["Chocolate Spread", "Cheese", "Butter"]
// shoppingList now contains 7 items

```

Retrieve a value from the array by using *subscript syntax*, passing the index of the value you want to retrieve within square brackets immediately after the name of the array:

 서브스크립트구문을 사용하여 배열에서 값 을 검색하고, 검색하려는 값의 인덱스를 배열 이름 바로 뒤에 대괄호 안에서 전달 한다.

```swift
 var firstItem = shoppingList[0]
// firstItem is equal to "Eggs"

```

NOTE
The first item in the array has an index of `0`, not `1`. Arrays in Swift are always zero-indexed.

 배열의 첫 번째 항목의 인덱스는 1이 아닌 0이다. 스위프트의 배열은 항상 인덱스가 0에서 시작한다.

You can use subscript syntax to change an existing value at a given index:

서브스크립트를 사용하여 주어진 인덱스에서 기존값을 변경할 수 있다.

```swift
shoppingList[0] = "Six eggs"
// the first item in the list is now equal to "Six eggs" rather than "Eggs"
```

When you use subscript syntax, the index you specify needs to be valid. For example, writing `shoppingList[shoppingList.count] = "Salt"` to try to append an item to the end of the array results in a runtime error.

 서브스크립트 문법을 사용할 때 지정한 인덱스가 유효해야 한다.  예를들어, `shoppingList[shoppingList.count] = "Salt"`

이렇게 읽기전용인 count에 할당을 하려하면 런타임 오류가 발생한다.

You can also use subscript syntax to change a range of values at once, even if the replacement set of values has a different length than the range you are replacing. The following example0 replaces `"Chocolate Spread"`, `"Cheese"`, and `"Butter"` with `"Bananas"` and `"Apples"`:

 서브스크립트를 사용하여 범위를 한번에 변경해 줄 수도 있다.

```swift
shoppingList[4...6] = ["Bananas", "Apples"]
// shoppingList now contains 6 items
```

To insert an item into the array at a specified index, call the array’s `insert(_:at:)` method:

 insert를 이용하면 지정된 인덱스에 원하는 항목을 삽입 할 수 있다.

```swift
shoppingList.insert("Maple Syrup", at: 0)
// shoppingList now contains 7 items
// "Maple Syrup" is now the first item in the list

```

This call to the `insert(_:at:)` method inserts a new item with a value of `"Maple Syrup"` at the very beginning of the shopping list, indicated by an index of `0`.

 이 메서드 호출은 쇼핑목록의 맨 처음에 insert(_:at:) 된다.

Similarly, you remove an item from the array with the `remove(at:)` method. This method removes the item at the specified index and returns the removed item (although you can ignore the returned value if you don’t need it):

 이와 비슷하게 remove(at:)메서드를 사용하면 배열내에서 지정된 인덱스의 값을 제거하고 반환하여 준다.(필요하지 않은 경우 반환된 값을 무시할 수 있다.)
 

```swift
let mapleSyrup = shoppingList.remove(at: 0)
// the item that was at index 0 has just been removed
// shoppingList now contains 6 items, and no Maple Syrup
// the mapleSyrup constant is now equal to the removed "Maple Syrup" string

```

NOTE
If you try to access or modify a value for an index that’s outside of an array’s existing bounds, you will trigger a runtime error. You can check that an index is valid before using it by comparing it to the array’s `count` property. The largest valid index in an array is `count - 1` because arrays are indexed from zero—however, when `count` is `0` (meaning the array is empty), there are no valid indexes.

 배열의 인덱스값을 벗어난 인덱스에 접근하거나 수정하려고 하면 런타임 오류가 발생한다. 인덱스를 사용하기 전에 배열의 count속성과 비교해서 유효한 인덱스를 확인할 수 있다. 배열의 인덱스는 0부터 시작하기 때문에 count-1의 값을 갖는다.

Any gaps in an array are closed when an item is removed, and so the value at index `0` is once again equal to `"Six eggs"`:

  항목이 제거되면 배열의 갭은 닫히므로 0인덱스는 다음과 같다 ??

```swift
firstItem = shoppingList[0]
// firstItem is now equal to "Six eggs"
```

If you want to remove the final item from an array, use the `removeLast()` method rather than the `remove(at:)` method to avoid the need to query the array’s `count` property. Like the `remove(at:)` method, `removeLast()` returns the removed item:

  배열에서 마지막 값만 제거하려면 remove(at:)이 아니라 removeLast()를 사용해라. remove(at:)과 마찬가지로 제거된 항목을 반환한다.

```swift
let apples = shoppingList.removeLast()
// the last item in the array has just been removed
// shoppingList now contains 5 items, and no apples
// the apples constant is now equal to the removed "Apples" string
```

 
**Iterating Over an Array**

 배열에 대한 반복
You can iterate over the entire set of values in an array with the `for`-`in` loop:

 for - in루프를 사용하여 배열의 전체 값을 반복할 수 있다.

```swift
 for item in shoppingList {
     print(item)
 }
 // Six eggs
// Milk
// Flour
// Baking Powder
// Bananas
```

If you need the integer index of each item as well as its value, use the `enumerated()` method to iterate over the array instead. For each item in the array, the `enumerated()` method returns a tuple composed of an integer and the item. The integers start at zero and count up by one for each item; if you enumerate over a whole array, these integers match the items’ indices. You can decompose the tuple into temporary constants or variables as part of the iteration:

 각 항목의 정수 인덱스와 해당 값이 필요한 경우 아래의 메서드를 사용하여 배열을 반복한다. 배열의 각 항목에 대해 enumerated()메서드는 정수와 항목으로 구성된 튜플을 반환한다. 정수는 0에서 시작하여 각 항목당 1씩 증가하고 전체 배열에 대해 열거하는 경우 정수는 항목의 인덱스와 일치한다. 반복의 일부로 튜플을 임시적인 상수 또는 변수로 분해할 수 잇다.

```swift
for (index, value) in shoppingList.enumerated() {
			print("Item \\(index + 1): \\(value)")
}
// Item 1: Six eggs
// Item 2: Milk
// Item 3: Flour
// Item 4: Baking Powder
// Item 5: Bananas
```

For more about the for-in loop, see For-In Loops.

자세한건 For-In Loops참조
