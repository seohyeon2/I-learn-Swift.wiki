# Type Casting - 해석본

>Type casting is a way to check the type of an instance, or to treat that instance as a different superclass or subclass from somewhere else in its own class hierarchy.

타입 캐스팅은 인스턴스의 타입을 확인하거나, 해당 인스턴스를 자체 클래스 계층 구조의 다른 곳에서 다른 상위 클래스 또는 하위 클래스로 처리하는 방법입니다.

>Type casting in Swift is implemented with the `is` and `as` operators. 

Swift에서 타입 캐스팅은 `is` 와 `as` 연산자로 구현됩니다

>These two operators provide a simple and expressive way to check the type of a value or cast a value to a different type.

이 두 연산자는 값의 타입을 확인하거나 값을 다른 타입으로 캐스트하는 간단하고 표현적인 방법을 제공합니다.

>You can also use type casting to check whether a type conforms to a protocol, as described in [Checking for Protocol Conformance].

Checking for Protocol Conformance] 에서 설명한대로 타입 캐스팅을 사용하여 타입이 프로토콜을 준수하는지 확인할 수도 있습니다.


## Defining a Class Hierarchy for Type Casting

>You can use type casting with a hierarchy of classes and subclasses to check the type of a particular class instance and to cast that instance to another class within the same hierarchy. 

클래스와 하위 클래스의 계층도와 함께 타입 캐스팅을 사용하여 특정 클래스 인스턴스의 타입을 확인하고 같은 계층도 내에서 다른 클래스로 인스턴스를 캐스트 할 수 있습니다. 

>The three code snippets below define a hierarchy of classes and an array containing instances of those classes, for use in an example of type casting.

아래의 세 코드는 타입 캐스팅의 예제에서 사용하기 위해 클래스의 계층도와 해당 클래스의 인스턴스를 포함하는 배열을 정의합니다.

>The first snippet defines a new base class called `MediaItem`. 

첫번째 코드는 `MediaItem` 이라는 새로운 기본 클래스를 정의합니다. 

>This class provides basic functionality for any kind of item that appears in a digital media library. 

이 클래스는 디지털 미디어 라이브러리에 나타나는 모든 종류의 항목에 대한 기본 기능을 제공합니다.

>Specifically, it declares a `name` property of type String, and an `init name` initializer. 
>(It’s assumed that all media items, including all movies and songs, will have a name.)

특히 String 타입의 `name` 프로퍼티와 `init name` 초기화 구문을 선언합니다. 
(영화와 노래를 포함하여 모든 미디어 항목은 이름을 가지고 있다고 가정합니다).


```swift
class MediaItem {
    var name: String
    init(name: String) {
        self.name = name
    }
}
```

>The next snippet defines two subclasses of `MediaItem`. 

다음 코드는 `MediaItem` 의 2개의 하위 클래스를 정의합니다.

>The first subclass, Movie, encapsulates additional information about a movie or film. 

첫번째 하위 클래스 `Movie` 는 영화 또는 필름에 대한 추가 정보를 캡슐화 합니다.

>It adds a director property on top of the base MediaItem class, with a corresponding initializer. 

기본 `MediaItem` 클래스의 상단에 `director` 프로퍼티와 해당 초기화 구문을 추가합니다.

>The second subclass, Song, adds an artist property and initializer on top of the base class:

두번째 하위 클래스 `Song` 은 기본 클래스의 상단에 `artist` 프로퍼티와 초기화 구문을 추가합니다:

```swift
class Movie: MediaItem {
    var director: String
    init(name: String, director: String) {
        self.director = director
        super.init(name: name)
    }
}

class Song: MediaItem {
    var artist: String
    init(name: String, artist: String) {
        self.artist = artist
        super.init(name: name)
    }
}
```

>The final snippet creates a constant array called library, which contains two Movie instances and three Song instances. 

마지막 코드는 2개의 `Movie` 인스턴스와 3개의 `Song` 인스턴스를 포함하는 library 라는 배열 상수를 생성합니다. 

>The type of the `library` array is inferred by initializing it with the contents of an array literal. 

`library` 배열의 타입은 배열 리터럴의 내용으로 초기화하여 유추됩니다.

>Swift’s type checker is able to deduce that `Movie` and `Song` have a common superclass of `MediaItem`, and so it infers a type of `[MediaItem]` for the `library` array:

Swift의 타입 검사기는 `Movie` 와 `Song` 이 `MediaItem` 의 상위 클래스를 공통으로 가지고 있으므로 `library` 배열에 대해 ``[MediaItem]` 에 타입으로 유추할 수 있습니다:

```swift
let library = [
    Movie(name: "Casablanca", director: "Michael Curtiz"),
    Song(name: "Blue Suede Shoes", artist: "Elvis Presley"),
    Movie(name: "Citizen Kane", director: "Orson Welles"),
    Song(name: "The One And Only", artist: "Chesney Hawkes"),
    Song(name: "Never Gonna Give You Up", artist: "Rick Astley")
]
// the type of "library" is inferred to be [MediaItem]
```

>The items stored in `library` are still `Movie` and `Song` instances behind the scenes. 

library 에 저장된 항목은 여전히 `Movie` 와 `Song` 인스턴스 입니다.

>However, if you iterate over the contents of this array, the items you receive back are typed as `MediaItem`, and not as `Movie` or `Song`. 

그러나, 이 배열의 항목을 반복하면, 항목은 `Movie` 또는 `Song` 이 아닌 `MediaItem` 타입으로 받습니다.

>In order to work with them as their native type, you need to check their type, or downcast them to a different type, as described below.

기본 타입으로 작업을 하려면, 아래에 설명된대로 타입을 확인하거나, 다른 타입으로 다운캐스트 해야합니다.


## Checking Type

>Use the type `check operator (is)` to check whether an instance is of a certain subclass type. 

인스턴스가 특정 하위 클래스 타입인지 확인하기 위해 `타입 검사 연산자 (is)`를 사용합니다.

>The type check operator returns `true` if the instance is of that subclass type and `false` if it’s not.

이 타입 검사 연산자는 인스턴스가 하위 클래스 타입이면 `true` 아니면 `false` 를 반환합니다.

>The example below defines two variables, `movieCount` and `songCount`, which count the number of `Movie` and `Song` instances in the `library` array:

아래의 예제는 `library` 배열에 `Movie` 와 `Song` 인스턴스의 숫자를 나타내는 `movieCount` 와 `songCount` 인 2개의 변수를 정의합니다:

```swift
var movieCount = 0
var songCount = 0

for item in library {
    if item is Movie {
        movieCount += 1
    } else if item is Song {
        songCount += 1
    }
}

print("Media library contains \(movieCount) movies and \(songCount) songs")
// Prints "Media library contains 2 movies and 3 songs"
```

>his example iterates through all items in the `library` array. 

이 예제는 `library` 배열의 모든 항목을 통해 반복합니다. 

>On each pass, the `for-in` loop sets the `item` constant to the next `MediaItem` in the array.

각 패스에서, `for-in` 루프는 배열에서 다음 `MediaItem` 을 `item` 상수에 설정합니다.


>`item is Movie` returns true if the current `MediaItem` is a `Movie` instance and `false` if it’s not. 

`item is Movie` 는 현재 `MediaItem` 이 `Movie` 인스턴스이면 `true` 를 반환하고 아니면 `false` 를 반환합니다.

>Similarly, `item is Song` checks whether the item is a `Song` instance. 

유사하게, `item is Song` 은 항목이 `Song` 인스턴스인지 확인합니다.

>At the end of the `for-in` loop, the values of `movieCount` and `songCount` contain a count of how many `MediaItem` instances were found of each type.

`for-in` 루프의 마지막에 `movieCount` 와 `songCount` 의 값은 `MediaItem` 인스턴스에서 얼마나 많은 각 타입을 포함하는지 카운트를 나타냅니다.

## Downcasting

>A constant or variable of a certain class type may actually refer to an instance of a subclass behind the scenes. 

특정 클래스 타입의 상수 또는 변수는 하위 클래스의 인스턴스를 참조할 수 있습니다. 

>Where you believe this is the case, you can try to downcast to the subclass type with a `type cast operator (as? or as!)`.

이것이 사실이라고 생각하는 경우, `타입 캐스트 연산자 (as? 또는 as!)`를 사용하여 하위 클래스 타입으로 다운 캐스트 할 수 있습니다.

>Because downcasting can fail, the type cast operator comes in two different forms. 

다운 캐스팅은 실패할 수 있으므로, 타입 캐스트 연산자는 2가지 다른 형태로 제공됩니다. 

>The conditional form, `as?`, returns an optional value of the type you are trying to downcast to. 

조건부 형식 `as?` 은 다운 캐스트를 하려고 할 때 타입의 옵셔널 값을 반환합니다.

>The forced form, `as!`, attempts the downcast and force-unwraps the result as a single compound action.

`as!` 은 다운 캐스트를 시도하고 단일 복합 동작으로 강제 언래핑합니다.

>Use the conditional form of the type cast operator `(as?)` when you aren’t sure if the downcast will succeed. 

다운 캐스트가 성공할지 확신이 없을 때 조건부 형식의 타입 캐스트 연산자 `(as?)` 를 사용합니다. 

>This form of the operator will always return an optional value, and the value will be `nil` if the downcast was not possible. 

이 연산자의 형식은 항상 옵셔널 값을 반환하고, 다운 캐스트가 불가능하면 `nil` 을 반환합니다.

>This enables you to check for a successful downcast.

이것은 다운 캐스트가 성공여부를 확인하는 용도로도 사용 가능합니다.

>Use the forced form of the type cast operator `(as!)` only when you are sure that the downcast will always succeed. 

다운 캐스트가 항상 성공할 것이라는 확신이 있을 때만 강제 형식의 타입 캐스트 연산자 `(as!)`를 사용합니다.

>This form of the operator will trigger a runtime error if you try to downcast to an incorrect class type.

이 연산자의 형식은 유효하지 않은 클래스 타입으로 다운 캐스트를 시도하면 런타임 에러를 트리거 합니다.

>The example below iterates over each `MediaItem` in `library`, and prints an appropriate description for each item. 

아래의 예제는 `library` 에 각 `MediaItem` 을 반복하고, 각 항목에 대한 적절한 설명을 출력합니다. 

>To do this, it needs to access each item as a true `Movie` or `Song`, and not just as a `MediaItem`. 

이렇게 하려면, `MediaItem` 이 아닌, `Movie` 또는 `Song` 으로 각 항목에 접근해야 합니다.

>This is necessary in order for it to be able to access the `director` or `artist` property of a `Movie` or `Song` for use in the description.

이것은 설명을 사용하기 위해 `Movie` 또는 `Song` 의 `director` 또는 `artist` 프로퍼티에 접근할 수 있도록 하기위해 필요합니다.

>In this example, each item in the array might be a `Movie`, or it might be a `Song`. 

이 예제는, 배열의 각 항목은 `Movie` 또는 `Song` 일 수 있습니다.

>You don’t know in advance which actual class to use for each item, and so it’s appropriate to use the conditional form of the type `cast operator (as?)` to check the downcast each time through the loop:

각 항목에 사용할 실제 클래스를 미리 알지 못하므로, 루프를 통해 매번 다운 캐스트를 확인하기 위해 `타입 캐스트 연산자 (as?)`의 조건부 형식을 사용하는 것이 적절합니다:

```swift
for item in library {
    if let movie = item as? Movie {
        print("Movie: \(movie.name), dir. \(movie.director)")
    } else if let song = item as? Song {
        print("Song: \(song.name), by \(song.artist)")
    }
}

// Movie: Casablanca, dir. Michael Curtiz
// Song: Blue Suede Shoes, by Elvis Presley
// Movie: Citizen Kane, dir. Orson Welles
// Song: The One And Only, by Chesney Hawkes
// Song: Never Gonna Give You Up, by Rick Astley
```

>The example starts by trying to downcast the current `item` as a `Movie`. 

이 예제는 `Movie` 로 현재 `item` 을 다운 캐스트 하는 것으로 시작합니다. 

>Because `item` is a `MediaItem` instance, it’s possible that it might be a `Movie`; equally, it’s also possible that it might be a `Song`, or even just a base `MediaItem`. 

`item` 은 `MediaItem` 인스턴스 이므로, `Movie` 일 수도 있고 마찬가지로 `Song` 일 수 있습니다, 또는 기본 `MediaItem` 일 수도 있습니다.

>Because of this uncertainty, the `as?` form of the type cast operator returns an optional value when attempting to downcast to a subclass type.

이 불확실성 때문에, 타입 캐스트 연산자의 `as?` 형식은 하위 클래스 타입으로 다운 캐스트를 시도할 때 옵셔널 값으로 반환합니다.

>The result of `item as? Movie` is of type `Movie?`, or `“optional Movie”`.

`item as? Movie` 의 결과는 `Movie?` 타입 또는 `"옵셔널 Movie"` 입니다.

>Downcasting to `Movie` fails when applied to the `Song` instances in the `library` array. 

`library` 배열에 `Song` 인스턴스로 적용할 때 `Movie` 로 다운 캐스팅은 실패합니다

>To cope with this, the example above uses optional binding to check whether the optional `Movie` actually contains a value. 
>(that is, to find out whether the downcast succeeded.) 

이것을 대응하기 위해, 위의 예제는 옵셔널`Movie` 가 실제 값에 포함되어 있는지 확인하기 위해 (다운 캐스트가 성공 되었는지 확인하기 위해) 옵셔널 바인딩을 사용합니다.

>This optional binding is written `“if let movie = item as? Movie”`, which can be read as:

이 옵셔널 바인딩은 `"if let movie = item as? Movie"` 로 작성되고 아래와 같이 읽을 수 있습니다:

>“Try to access item as a Movie. 
>If this is successful, set a new temporary constant called `movie` to the value stored in the returned optional `Movie`.”

"`Movie` 로 `item` 은 접근하려고 합니다. 
성공하면 반환된 옵셔널 `Movie` 를 `movie` 라는 새로운 임시 상수로 설정합니다."

>If the downcasting succeeds, the properties of `movie` are then used to print a description for that `Movie` instance, including the name of its `director`. 

다운 캐스팅이 성공하면, `movie` 의 프로퍼티는 `director` 의 이름을 포함하여 `Movie` 인스턴스에 대해 설명을 출력하는데 사용합니다.

>A similar principle is used to check for `Song` instances, and to print an appropriate description (including `artist` name) whenever a `Song` is found in the `library`.

 유사한 원칙을 사용하여 Song 인스턴스를 확인하고, `library`에서 `Song` 을 찾을 때마다 `artist` 이름을 포함하여 적절한 설명을 출력하는데 사용합니다.

> NOTE
> Casting doesn’t actually modify the instance or change its values. 
> The underlying instance remains the same; 
> it’s simply treated and accessed as an instance of the type to which it has been cast.

캐스팅은 실제로 인스턴스를 수정하거나 값을 변경하지 않습니다. 
기본 인스턴스는 동일하게 유지됩니다. 
단순히 캐스팅된 유형의 인스턴스로 처리되고 접근됩니다.


## Type Casting for Any and AnyObject

>Swift provides two special types for working with nonspecific types:

Swift는 비특정 타입 작업을 위해 2개의 특별한 타입을 제공합니다:

> - Any can represent an instance of any type at all, including function types.

- `Any` 는 함수 타입을 포함하여 모든 타입의 인스턴스를 나타낼 수 있습니다

> - AnyObject can represent an instance of any class type.

- `AnyObject` 는 모든 클래스 타입의 인스턴스를 나타낼 수 있습니다.

>Use `Any` and `AnyObject` only when you explicitly need the behavior and capabilities they provide. 

제공하는 동작과 기능이 명시적으로 필요한 경우에만 `Any` 와 `AnyObject` 를 사용합니다. 

>It’s always better to be specific about the types you expect to work with in your code.

코드에서 작업할 것으로 예상되는 타입에 대해 구체적으로 지정하는 것이 항상 좋습니다.

>Here’s an example of using `Any` to work with a mix of different types, including function types and nonclass types. 

다음은 함수 타입과 비 클래스 타입을 포함하여, 다른 타입에 혼합으로 작업하기 위해 `Any` 를 사용하는 예제입니다.

>The example creates an array called `things`, which can store values of type `Any`:

이 예제는 `Any` 타입에 값을 저장할 수 있는 `things` 라는 배열을 생성합니다:

```swift
var things: [Any] = []

things.append(0)
things.append(0.0)
things.append(42)
things.append(3.14159)
things.append("hello")
things.append((3.0, 5.0))
things.append(Movie(name: "Ghostbusters", director: "Ivan Reitman"))
things.append({ (name: String) -> String in "Hello, \(name)" })
```

>The `things` array contains two Int values, two Double values, a String value, a tuple of type (Double, Double), the movie “Ghostbusters”, and a closure expression that takes a String value and returns another String value.

`things` 배열은 2개의 `Int` 값, 2개의 `Double` 값, 하나의 `String` 값, 하나의 `(Double, Double)` 타입의 튜플, "Ghostbusters" 영화, 그리고 `String` 값과 다른 `String` 값을 반환하는 클로저 표현식을 포함합니다.

>To discover the specific type of a constant or variable that’s known only to be of type `Any` or `AnyObject`, you can use an `is` or `as` pattern in a `switch` statement’s cases. 

`Any` 또는 `AnyObject` 타입으로만 알려진 상수 또는 변수의 특정 타입을 알아보려면, `switch` 구문의 케이스로 `is` 또는 `as` 패턴을 사용할 수 있습니다.

>The example below iterates over the items in the `things` array and queries the type of each item with a `switch` statement. 

아래의 예제는 `things` 배열에 항목을 반복하고 `switch` 구문으로 각 항목의 타입을 조회합니다. 

>Several of the `switch` statement’s cases bind their matched value to a constant of the specified type to enable its value to be printed:

몇몇의 `switch` 구문의 케이스는 일치된 값을 지정된 타입의 상수에 바인딩하여 해당 값을 출력할 수 있도록 합니다:

```swift
for thing in things {
    switch thing {
    case 0 as Int:
        print("zero as an Int")
    case 0 as Double:
        print("zero as a Double")
    case let someInt as Int:
        print("an integer value of \(someInt)")
    case let someDouble as Double where someDouble > 0:
        print("a positive double value of \(someDouble)")
    case is Double:
        print("some other double value that I don't want to print")
    case let someString as String:
        print("a string value of \"\(someString)\"")
    case let (x, y) as (Double, Double):
        print("an (x, y) point at \(x), \(y)")
    case let movie as Movie:
        print("a movie called \(movie.name), dir. \(movie.director)")
    case let stringConverter as (String) -> String:
        print(stringConverter("Michael"))
    default:
        print("something else")
    }
}

// zero as an Int
// zero as a Double
// an integer value of 42
// a positive double value of 3.14159
// a string value of "hello"
// an (x, y) point at 3.0, 5.0
// a movie called Ghostbusters, dir. Ivan Reitman
// Hello, Michael
```

>NOTE
>The `Any` type represents values of any type, including optional types. 
>Swift gives you a warning if you use an optional value where a value of type `Any` is expected. 
>If you really do need to use an optional value as an `Any` value, you can use the `as` operator to explicitly cast the optional to `Any`, as shown below.
> ```swift
> let optionalNumber: Int? = 3
> things.append(optionalNumber)        // Warning
> things.append(optionalNumber as Any) // No warning
> ```

`Any` 타입은 옵셔널 타입을 포함하여, 모든 타입의 값을 나타냅니다. 
Swift는 `Any` 타입의 값이 기대되는 곳에 옵셔널 값을 사용하면 경고를 줍니다. 
`Any` 값으로 옵셔널 값을 사용하는 것이 필요하다면, 아래와 같이 `as` 연산자를 사용하여 명시적으로 옵셔널을 `Any` 로 캐스트 할 수 있습니다.

<br>
<br>

# Type Casting - 설명본

```swift
/*
 <타입 캐스팅을 위한 준비!>
 */

// MediaItem: 영화와 노래를 포함한 미디어 항목의 이름을 갖고 있는 클래스
class MediaItem {
    var name: String
    init(name: String) {
        self.name = name
    }
}

// Movie: 영화 이름과 감독에 대한 정보를 갖고 있는 클래스
class Movie: MediaItem {
    var director: String
    init(name: String, director: String) {
        self.director = director
        super.init(name: name)
    }
}

// Song: 곡 이름과 아티스트에 대한 정보를 갖고 있는 클래스
class Song: MediaItem {
    var artist: String
    init(name: String, artist: String) {
        self.artist = artist
        super.init(name: name)
    }
}

let library = [
    Movie(name: "Casablanca", director: "Michael Curtiz"),
    Song(name: "Blue Suede Shoes", artist: "Elvis Presley"),
    Movie(name: "Citizen Kane", director: "Orson Welles"),
    Song(name: "The One And Only", artist: "Chesney Hawkes"),
    Song(name: "Never Gonna Give You Up", artist: "Rick Astley")
]

print(type(of: library), terminator: "\n\n") // 출력 결과: Array<MediaItem>

/*
왜 이런 결과가 나오지?
-> 타입 유추는 배열 리터럴의 공통의 내용으로 초기화 됨
-> Movie와 Song은 MediaItem라는 상위클래스를 공통으로 가지고 있으므로 [MediaItem] 타입
*/

/*
 Movie와 Song 타입으로 작업하려면 어떻게 해야하지?
 -> 1. 타입을 검사해서 배열안에 넣거나
 -> 2. 다른 타입으로 다운캐스트 해야함.
 */


// -------------------------------------------------------------------------------


/*
 <1. 타입 검사>
 */

var movieCount = 0
var songCount = 0

for item in library {
    if item is Movie {
        movieCount += 1
    } else if item is Song {
        songCount += 1
    }
}

print("Media library contains \(movieCount) movies and \(songCount) songs", terminator: "\n\n")
// Prints "Media library contains 2 movies and 3 songs"

/*
 <2. 다운 캐스트>
 - 의미 : 상위 클래스를 하위 클래스 타입으로 바꾸는 것
 - 종류
    - as? : 옵셔널 타입이라 다운 캐스트가 안되면 nil 반환 -> 다운 캐스트 성공여부를 확인하는 용도로 사용 가능
    - as! : 강제 언래핑이라 다운 캐스트가 안되면 런타임 에러 트리거함
 */

for item in library {
    if let movie = item as? Movie {
        print("Movie: \(movie.name), dir. \(movie.director)")
    } else if let song = item as? Song {
        print("Song: \(song.name), by \(song.artist)")
    }
}

print()

// Movie: Casablanca, dir. Michael Curtiz
// Song: Blue Suede Shoes, by Elvis Presley
// Movie: Citizen Kane, dir. Orson Welles
// Song: The One And Only, by Chesney Hawkes
// Song: Never Gonna Give You Up, by Rick Astley

/*
 "if let movie = item as? Movie" 의 의미는?
 -> "Movie 로 item 은 접근하려고 합니다.
 -> 성공하면 반환된 옵셔널 Movie 를 movie 라는 새로운 임시 상수로 설정합니다."
 */

/*
 💡
 캐스팅은 실제로 인스턴스를 수정하거나 값을 변경하지 않습니다.
 기본 인스턴스는 동일하게 유지됩니다.
 캐스트된 타입의 인스턴스로 처리하고 접 됩니다.
 */



// -------------------------------------------------------------------------------


/*
 <Any와 AnyObject에 대한 타입 캐스팅>
 - Any 는 함수 타입을 포함하여 모든 타입의 인스턴스를 나타낼 수 있습니다.
 - AnyObject 는 모든 클래스 타입의 인스턴스를 나타낼 수 있습니다.
 */

var things: [Any] = []

things.append(0)
things.append(0.0)
things.append(42)
things.append(3.14159)
things.append("hello")
things.append((3.0, 5.0))
things.append(Movie(name: "Ghostbusters", director: "Ivan Reitman"))
things.append({ (name: String) -> String in "Hello, \(name)" })

print(type(of: things), terminator: "\n\n")

for i in 0...things.count-1 {
    print("값: \(things[i]), 타입: \(type(of: things[i]))")
}

print()

for thing in things {
    switch thing {
    case 0 as Int:
        print("zero as an Int")
    case 0 as Double:
        print("zero as a Double")
    case let someInt as Int:
        print("an integer value of \(someInt)")
    case let someDouble as Double where someDouble > 0:
        print("a positive double value of \(someDouble)")
    case is Double:
        print("some other double value that I don't want to print")
    case let someString as String:
        print("a string value of \"\(someString)\"")
    case let (x, y) as (Double, Double):
        print("an (x, y) point at \(x), \(y)")
    case let movie as Movie:
        print("a movie called \(movie.name), dir. \(movie.director)")
    case let stringConverter as (String) -> String:
        print(stringConverter("Michael"))
    default:
        print("something else")
    }
}

let optionalNumber: Int? = 3
things.append(optionalNumber)        // Warning
things.append(optionalNumber as Any) // No warning

```