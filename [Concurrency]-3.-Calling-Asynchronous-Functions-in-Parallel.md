## >Calling Asynchronous Functions in Parallel
- 병렬로 비동기 함수 호출

>Calling an asynchronous function with await runs only one piece of code at a time.
- 비동기 함수는 await한번 호출마다 한코드만 실행됩니다.

> While the asynchronous code is running, the caller waits for that code to finish before moving on to run the next line of code.
- 비동기 코드가 러닝되는동안 호출자는 다음 줄의 코드를 실행하러 움직이기 전에 해당 코드가 완료될 때까지 기다립니다.

> For example, to fetch the first three photos from a gallery, you could await three calls to the downloadPhoto(named:) function as follows:
- 예를들어, 갤러리에서 처음 세장의 사진을 가져오려면 downloadPhoto(named:)함수에 대한 세번의 호출을 기다릴 수 있습니다.

```swift
let firstPhoto = await downloadPhoto(named: photoNames[0])
let secondPhoto = await downloadPhoto(named: photoNames[1])
let thirdPhoto = await downloadPhoto(named: photoNames[2])

let photos = [firstPhoto, secondPhoto, thirdPhoto]
show(photos)
```
>This approach has an important drawback: Although the download is asynchronous and lets other work happen while it progresses, only one call to downloadPhoto(named:) runs at a time.
- 이 접근 방식에는 중요한 단점이 있습니다. 다운로드가 비동기적이고 진행되는 동안 다른 작업을 수행할 수 있지만 한번에 하나의 호출만 실행됩니다.

> Each photo downloads completely before the next one starts downloading. However, there’s no need for these operations to wait—each photo can download independently, or even at the same time.
- 각 사진은 다음 사진이 다운로드를 시작하기 전에 완전히 다운도르됩니다. 그러나 이러한 작업을 기다릴 필요가 없습니다. 각 사진은 개별적으로 또는 동시에 다운로드할 수 있습니다.

>To call an asynchronous function and let it run in parallel with code around it, write async in front of let when you define a constant, and then write await each time you use the constant.
- 비동기 함수를 호출하고 주변의 코드와 병렬로 실행하려면 상수를 정의할 때 async를 앞에 쓰고 상수를 사용할 때 마다 await를 씁니다.
```swift
async let firstPhoto = downloadPhoto(named: photoNames[0])
async let secondPhoto = downloadPhoto(named: photoNames[1])
async let thirdPhoto = downloadPhoto(named: photoNames[2])

let photos = await [firstPhoto, secondPhoto, thirdPhoto]
show(photos)
```
>In this example, all three calls to downloadPhoto(named:) start without waiting for the previous one to complete.
- 이 예에서는 세 호출 모두 downloadPhoto(named:)이전 호출이 완료될 때까지 기다리지 않고 시작됩니다.

> If there are enough system resources available, they can run at the same time. None of these function calls are marked with await because the code doesn’t suspend to wait for the function’s result
- 사용가능한 시스템 리소스가 충분하면 동시에 실행할 수 있습니다. 코드가 함수가 끝나기를 기다리지 않기 때문에 함수 호출 앞에 await를 붙이지 않습니다.

>Instead, execution continues until the line where photos is defined—at that point, the program needs the results from these asynchronous calls, so you write await to pause execution until all three photos finish downloading.
- 대신, 정의된 행까지 계속해서 실행 됩니다. 이 시점에서 프로그램은 이러한 비동기 호출의 결과를 필요로 하기 때문에 세개의 사진 다운로드가 모두 완료 될때까지 대기합니다.

>Here’s how you can think about the differences between these two approaches:
- 다음은 이 두 접근 방식의 차이점에 대해 생각할 수 있는 방법입니다


>Call asynchronous functions with await when the code on the following lines depends on that function’s result. This creates work that is carried out sequentially.
- await다음 줄의 코드가 해당 함수의 결과에 따라 달라지는 경우 비동기 함수를 호출합니다.

>Call asynchronous functions with async-let when you don’t need the result until later in your code. This creates work that can be carried out in parallel.
- 코드에서 다음의 결과가 필요하지 않을 때는 async-let를 사용하여 비동기 함수를 호출합니다. 이렇게 하면 병렬로 수행할 수 있는 작업이 생성됩니다.

>Both await and async-let allow other code to run while they’re suspended.
- await와 async-let은 다른 코드가 일시 중단된 동안 실행 되도록 허용합니다.

>In both cases, you mark the possible suspension point with await to indicate that execution will pause, if needed, until an asynchronous function has returned.
- 두 경우 모두 필요한 경우 비동기 함수가 반환될 때까지 실행이 일시 중지됨을 나타내기 위해 가능한 일시 중단 지점을 표시합니다.

>You can also mix both of these approaches in the same code.
- 동일한 코드에서 이 두가지 접근 방식을 혼합할 수도 있습니다.