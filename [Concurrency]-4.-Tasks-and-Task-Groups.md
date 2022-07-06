## >Tasks and Task Groups
- 작업 및 작업 그룹

>A task is a unit of work that can be run asynchronously as part of your program. All asynchronous code runs as part of some task.
- 작업은 프로그램의 일부로 비동기적으로 실행할 수 있는 작업 단위입니다. 모든 비동기 코드는 일부 작업의 일부로 실행됩니다.

>The async-let syntax described in the previous section creates a child task for you.
- 이전 섹션에서 설명한 async-let구문은 하위 작업을 생성합니다. 

>You can also create a task group and add child tasks to that group, which gives you more control over priority and cancellation, and lets you create a dynamic number of tasks.
- 작업 그룹을 생성하고 해당 그룹에 하위 작업을 추가할 수도 있습니다. 그러면 우선 순위와 취소를 더 잘 제어할 수 있으며 동적으로 여러 작업을 생성할 수 있습니다.

>Tasks are arranged in a hierarchy. Each task in a task group has the same parent task, and each task can have child tasks. Because of the explicit relationship between tasks and task groups, this approach is called structured concurrency. 
- 작업은 계층구조로 정렬됩니다. 작업 그룹의 각 작업에는 동일한 상위 작업이 있으며 각 작업에는 하위 작업이 있을 수 있습니다. 작업과 작업 그룹 간의 명시적 관계 때문에 이 접근 방식을 '구조적 동시성' 이라고 합니다.

>Although you take on some of the responsibility for correctness, the explicit parent-child relationships between tasks lets Swift handle some behaviors like propagating cancellation for you, and lets Swift detect some errors at compile time.
- 정확성에 대한 책임 중 일부는 사용자가 담당하지만 작업간의 명시적 parent-child관계를 통해 스위프트는 취소전파와 같은 일부동작을 처리할 수 있고 스위프트는 컴파일타임에 일부 오류를 감지할 수 있습니다.

```swift
await withTaskGroup(of: Data.self) { taskGroup in
    let photoNames = await listPhotos(inGallery: "Summer Vacation")
    for name in photoNames {
        taskGroup.addTask { await downloadPhoto(named: name) }
    }
}
```
>For more information about task groups, see TaskGroup.
- 작업그룹에 대한 자세한 내용은 [TaskGroup](https://developer.apple.com/documentation/swift/taskgroup)

## >Unstructured Concurrency
- 구조화되지 않은 동시성.
>In addition to the structured approaches to concurrency described in the previous sections, Swift also supports unstructured concurrency.
- 이전 섹션에서 설명한 동시성에 대한 구조화된 접근 방식 외에도 스위프트는 구조화 되지않은 동시성을 지원합니다.

>Unlike tasks that are part of a task group, an unstructured task doesn’t have a parent task. 
- 작업그룹의 일부인 작업과 달리 구조화되지 않은 작업을 관리할 수 있는 완전한 유연성이 있지만 정확성에 대한 완전한 책임도 있습니다.

>You have complete flexibility to manage unstructured tasks in whatever way your program needs, but you’re also completely responsible for their correctness. To create an unstructured task that runs on the current actor, call the Task.init(priority:operation:) initializer.
- 프로그램이 필요로 하는 방식으로 구조화되지 않은 작업을 관리할 수 있는 완전한 유연성이 있지만 이러한 작업의 정확성에 대한 책임은 본인에게 있다. 현재 작업자에서 실행되는 구조화 되지않은 작업을 생성하려면 Task.init(priority:operation:) 이니셜라이저를 호출하세요.

>To create an unstructured task that’s not part of the current actor, known more specifically as a detached task, call the Task.detached(priority:operation:) class method. Both of these operations return a task that you can interact with—for example, to wait for its result or to cancel it.
- 현재 작업자의 일부가 아닌 비정형 작업(특히 분리된 작업)을 만들려면 Task.detached(우선순위: operation:)클래스 메서드를 호출합니다. 이 두 작업은 모두 결과를 기다리거나 취소하기 위해 상호 작용할 수 있는 태스크를 반환합니다.

```swift
let newPhoto = // ... some photo data ...
let handle = Task {
    return await add(newPhoto, toGalleryNamed: "Spring Adventures")
}
let result = await handle.value
For more information about managing detached tasks, see Task.
```

## >Task Cancellation
작업 취소

>Swift concurrency uses a cooperative cancellation model.
- 스위프트 동시성은 협력취소 모델을 사용합니다.

> Each task checks whether it has been canceled at the appropriate points in its execution, and responds to cancellation in whatever way is appropriate. Depending on the work you’re doing, that usually means one of the following:
-  각 작업은 실행의 적절한 시점에서 취소되었는지  여부를 확인하고 적절한 시점에서 취소에 응답합니다. 작업에 따라 보통 다음 중 하나를 의미합니다.

>Throwing an error like CancellationError
- 취소 오류와 같은 오류를 발생시킵니다.

>Returning nil or an empty collection
- nil이나 empty컬렉션을 반환한다.

>Returning the partially completed work
- 부분적으로 완료된 작업 반환

>To check for cancellation, either call Task.checkCancellation(), which throws CancellationError if the task has been canceled, or check the value of Task.isCancelled and handle the cancellation in your own code.
- 취소 여부를 확인하려면 Task.checkCancelation()를 호출하거나 Task.isCancelld값을 확인하고 코드에서 취소를 처리해 줍니다.

> For example, a task that’s downloading photos from a gallery might need to delete partial downloads and close network connections.
- 예를 들어 갤러리에서 사진을 다운로드 하는 작업은 부분 다운로드를 삭제하고 네트워크 연결을 닫아야 할 수 있습니다.

To propagate cancellation manually, call Task.cancel().
- 취소를 수동으로 전파하려면 호출하십시오.
