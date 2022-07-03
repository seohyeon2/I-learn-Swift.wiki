## Closures Are Reference Types

> In the example above, `incrementBySeven` and incrementByTen are constants, but the closures these constants refer to are still able to increment the `runningTotal` variables that they have captured.

위의 예에서 `incrementBySeven` 및 incrementByTen은 상수이지만 이러한 상수가 참조하는 클로저는 캡쳐한 `runningTotal` 변수를 계속 증가시킬 수 있습니다.

> This is because functions and closures are reference types.

함수와 클로저가 참조 유형이기 떄문 입니다.

> Whenever you assign a function or a closure to a constant or a variable, you are actually setting that constant or variable to be a reference to the function or closure.

상수나 변수에 함수나 클로저를 할당할 때마다 실제로 그 상수나 변수를 함수나 클로저에 대한 참조로 설정하는 것 입니다.

> example above, it’s the choice of closure that `incrementByTen` refers to that’s constant, and not the contents of the closure itself.

위의 예에서 `incrementByTen`이 참조하는 클로저의 선택은 클로저 자체의 내용이 아니라 상수 입니다.

> This also means that if you assign a closure to two different constants or variables, both of those constants or variables refer to the same closure.

이것은 또한 두 개의 서로 다른 상수 또는 변수에 클로저를 할당하는 경우 해당 상수 또는 변수가 모두 동일한 클로저를 참조한다는 것을 의미 합니다.