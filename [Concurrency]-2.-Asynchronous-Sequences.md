> # Asynchronous Sequences
- 비동기 시퀀스

>The listPhotos(inGallery:) function in the previous section asynchronously returns the whole array at once, after all of the array’s elements are ready.
- 이전 섹션의listPhotos(inGallery:)함수는 배열의 모든 요소가 준비된 후 비동기적으로 자체 배열을 한번에 반환했습니다.
 
> Another approach is to wait for one element of the collection at a time using an asynchronous sequence. Here’s what iterating over an asynchronous sequence looks like:
- 또 다른 접근 방식은 비동기 시퀀스를 사용하여 한번에 컬렉션의 한요소를 기다리는 것입니다. 비동기 시퀀스에 대한 반복은 다음과 같습니다.

```swift
import Foundation

let handle = FileHandle.standardInput
for try await line in handle.bytes.lines {
    print(line)
}
```
>Instead of using an ordinary for-in loop, the example above writes for with await after it. Like when you call an asynchronous function or method, writing await indicates a possible suspension point.
- 일반적인 for문을 사용하는 대신 위의 예에서는 뒤에 in을 씁니다. 비동기 함수나 메서드를 호출할 때와 마찬가지로 await를 쓰는것은 중단 가능 지점을 나타냅니다.
 
> A for-await-in loop potentially suspends execution at the beginning of each iteration, when it’s waiting for the next element to be available.
- 대기루프(for-await-in)는 다음요소를 사용할 수 있을 때까지 기다릴 때 각 반복이 시작될 때 잠재적으로 실행을 일시 중단합니다.

>In the same way that you can use your own types in a for-in loop by adding conformance to the Sequence protocol, you can use your own types in a for-await-in loop by adding conformance to the AsyncSequence protocol.
- 프로토콜에 적합성을 추가하여 for-in루프에서 고유의 타입을 사용하는 것과 같은 방식으로, 비동기 시퀀스 프로토을 준수하여 대기 루프에서 사용자 타입을 사용할 수 있습니다.
