# Initializer Delegation for Class Types
- 클래스타입의 이니셜라이져 델리게이션
>To simplify the relationships between designated and convenience initializers, Swift applies the following three rules for delegation calls between initializers:
- 지정 이니셜라이저와 편의 이니셜라이저 간의 관계를 단순화하기위해, 스위프트는 이니셜라져 간의 위임 호출에 대해 다음 세 가지 규칙을 적용합니다.

>Rule 1
A designated initializer must call a designated initializer from its immediate superclass.
- 규칙 1
- 지정 이니셜라이저는 직계 슈퍼클래스에서 지정된 이니셜라이저를 호출해야합니다.

> Rule 2
A convenience initializer must call another initializer from the same class.
- 규칙 2
- 편의 이니셜라이져는 동일한 클래스의 다른 이니셜라저를 호출해야합니다.

>Rule 3
A convenience initializer must ultimately call a designated initializer.
- 규칙 3
- 편의 이니셜라이저는 궁극적으로 지정 이니셜라이저를 호출해야합니다.

>A simple way to remember this is:
- 이를 기억하는 간단한 방법은 다음과 같습니다.

>Designated initializers must always delegate up.
- 지정 이니셜라이저는 항상 위로 위임 해야합니다.(서브클래스의 지정생성자는 슈퍼클래스의 지정생성자를 반드시 호출해야함)

>Convenience initializers must always delegate across.
- 편의 이니셜라이져는 항상 동일한 클래스에 위임해야합니다.

>These rules are illustrated in the figure below:
- 이러한 규칙은 아래 그림에 설명되어 있습니다.
![](https://i.imgur.com/5YebeCh.png)

>Here, the superclass has a single designated initializer and two convenience initializers.
- 여기에서 슈퍼클래스는 하나의 지정된 이니셜라져와 2개의 편의 이니셜라이저를 가지고 있습니다.

>   One convenience initializer calls another convenience initializer, which in turn calls the single designated initializer.
- 하나의 편의 이니셜라이저는 다른 편의 이니셜라이저를 호출하고 차례로 단일 지정된 이니셜라이저를 호출합니다.

>This satisfies rules 2 and 3 from above. The superclass doesn’t itself have a further superclass, and so rule 1 doesn’t apply.
- 이것은 위의 규칙 2와 3을 충족합니다. 슈퍼클래스 자체에는 추가 슈퍼클래스가 없으므로 규칙 1이 적용되지 않습니다.

>The subclass in this figure has two designated initializers and one convenience initializer.
- 이 그림의 서브 클래스에는 두개의 지정 이니셜라이저와 하나의 편의 이니셜라이저가 있습니다.
 
> The convenience initializer must call one of the two designated initializers, because it can only call another initializer from the same class.
 - 편의 이니셜라이저는 두 개의 지정된 이니셜라이져 중 하나를 호출해야합니다. 동일한 클래스의 다른 이니셜라이져만 호출 할 수 있기 때문입니다.
  
>This satisfies rules 2 and 3 from above.
- 이것은 위의 규칙 2와 3을 충족합니다.
 
> Both designated initializers must call the single designated initializer from the superclass, to satisfy rule 1 from above.
- 두개의 지정된 이니셜라이져는 위의 규칙 1을 충족하기 위해 슈퍼클래스에서 단일 지정된 이니셜라이져를 호출해야합니다.

>NOTE
>These rules don’t affect how users of your classes create instances of each class.
- 이러한 규칙은 클래스 사용자가 각 클래스의 인스턴스를 만드는 방법에 영향을 주지 않습니다.

>Any initializer in the diagram above can be used to create a fully initialized instance of the class they belong to.
- 위 다이어그램의 모든 이니셜라이저는 속한 클래스의 완전히 초기화된 인스턴스를 만드는 데 사용할 수 있습니다.

>   The rules only affect how you write the implementation of the class’s initializers.
- 규칙은 클래스의 이니셜라이져 구현을 작성하는 방법에만 영향을 줍니다.

>The figure below shows a more complex class hierarchy for four classes.
- 아래 그림은 4개 클래스에 대한 보다 복잡한 클래스 계층 구조를 보여줍니다.

> It illustrates how the designated initializers in this hierarchy act as “funnel” points for class initialization, simplifying the interrelationships among classes in the chain
- 이 계층 구조의 지정된 초기화 프로그램이 클래스 초기화를 위한 "funnel"지점 역할을 하여 클래스 상호 관계를 단순화하는 방법을 보여줍니다.(깔대기 구조??)

![](https://i.imgur.com/WfDx8L2.png)

## Two-Phase Initialization
- 2단계 초기화

Class initialization in Swift is a two-phase process.
- 스위프트 클래스 초기화는 2단계 프로세스입니다.

>In the first phase, each stored property is assigned an initial value by the class that introduced it.
- 첫번째 페이즈에서 각 저장프로퍼티는 이를 도입한 클래스에 의해 초기 값이 할당됩니다.

>Once the initial state for every stored property has been determined, the second phase begins, and each class is given the opportunity to customize its stored properties further before the new instance is considered ready for use.
- 모든 저장 프로퍼티의 초기화가 결정되면 두 번째 단계가 시작되고 새 인스턴스가 사용할 준비가 된 것으로 간주되기 전에 각 클래스에 저장된 프로퍼티를 추가로 사용자 지정할 수 있습니다. 

>The use of a two-phase initialization process makes initialization safe, while still giving complete flexibility to each class in a class hierarchy.
- 2단계 초기화 프로세스를 사용하면 초기화를 안전하게 수행하는 동시에 클래스 계층의 각 클래스에 완전한 유연성을 제공합니다.

>Two-phase initialization prevents property values from being accessed before they’re initialized, and prevents property values from being set to a different value by another initializer unexpectedly.
- 2단계 초기화는 프로퍼티 값이 초기화되기 전에 엑세스 되는것을 방지하고 속성 값이 다른 이니셜라이져에 의해 예기치 않게 다른 값으로 설정되는 것을 방지합니다.

>NOTE
Swift’s two-phase initialization process is similar to initialization in Objective-C.
- 스위프트의 2단계 초기화 프로세스는 Objective-C의 초기화와 유사합니다.

>The main difference is that during phase 1, Objective-C assigns zero or null values (such as 0 or nil) to every property.
- 주요 차이점은 1단계에서 Objective-C가 모든 프로퍼티에 0또는 null값을 할당한다는 것입니다.

>Swift’s initialization flow is more flexible in that it lets you set custom initial values, and can cope with types for which 0 or nil isn’t a valid default value.
- 스위프트의 초기화 흐름은 사용자 정의 초기 값을 설정할 수 있다는 점에서 더 유연하고 유효한 기본값이 있거나 없는 경우에 nil유형에 대처할 수 있습니다.

>Swift’s compiler performs four helpful safety-checks to make sure that two-phase initialization is completed without error:
- 스위프트의 컴파일러는 2단계 초기화가 오류없이 완료되었는지 확인하기 위해 4가지 유용한 안전 검사를 수행합니다.

>Safety check 1
A designated initializer must ensure that all of the properties introduced by its class are initialized before it delegates up to a superclass initializer.
- 지정 이니셜라이져는 상위 클래스 이니셜라이져에 위임하기 전에 해당 클래스에 의해 도입된 모든 프로퍼티가 초기화되었는지 확인해야 합니다.

>As mentioned above, the memory for an object is only considered fully initialized once the initial state of all of its stored properties is known.
- 위에서 언급했듯이 객체에 대한 메모리는 저장된 모든 속성의 초기 상태가 알려진 후에만 완전히 초기화 된 것으로 간주됩니다.

>   In order for this rule to be satisfied, a designated initializer must make sure that all of its own properties are initialized before it hands off up the chain.
- 이 규칙을 충족하기 위해서는 지정 이니셜라이져가 연결을 넘겨주기 전에 자신의 모든 프로퍼티가 초기화 되었는지 확인해야 합니다.

>Safety check 2
A designated initializer must delegate up to a superclass initializer before assigning a value to an inherited property.
- 지정 이니셜라이져는 상속된 값을 할당하기 전에 상속받은 이니셜라이져까지 위임해야합니다.

>If it doesn’t, the new value the designated initializer assigns will be overwritten by the superclass as part of its own initialization.
- 그렇지 않은 경우 지정 이니셜라이져의 초기화 프로그램이 할당한 새로운 값은 자체 초기화의 일부로 슈퍼클래스가 덮어씁니다.

>Safety check 3
A convenience initializer must delegate to another initializer before assigning a value to any property (including properties defined by the same class).
- 편의 이니셜라이져는 프로퍼티(동일한 클래스에서 정의한 프로퍼티 포함)에 값을 할당하기 전에 다른 이니셜라이져에 위임해야 합니다.

>If it doesn’t, the new value the convenience initializer assigns will be overwritten by its own class’s designated initializer.
- 그렇지 않은경우 편의 이니셜라이져가 할당하는 새로운 값은 자체 클래스의 지정된 이니셜라이져가 덮어 씁니다.

>Safety check 4
An initializer can’t call any instance methods, read the values of any instance properties, or refer to self as a value until after the first phase of initialization is complete.
- self초기화는 초기화의 첫번째 단계가 완료될 때까지 인스턴스 메서드를 호출하거나 인스턴스 프로퍼티의 값을 읽거나 참조 할 수 없습니다.

>The class instance isn’t fully valid until the first phase ends.
- 클래스 인스턴스는 첫 번째 단계가 끝날 때까지 완전히 유효하지는 않습니다.

>Properties can only be accessed, and methods can only be called, once the class instance is known to be valid at the end of the first phase.
- 프로퍼티는 접근만 가능하고 첫번째 단계가 끝날때 까지 인스턴스가 유효한 것으로 알려진 경우에만 호출할 수 있습니다.

>Here’s how two-phase initialization plays out, based on the four safety checks above:
- 위의 네가지 안전검사를 기반으로 2단계 초기화가 실행되는 방식은 다음과 같습니다.

>Phase 1
- 1단계
>A designated or convenience initializer is called on a class.
- 클래스에서 지정 또는 편의 이니셜라이져가 호출됩니다.

>Memory for a new instance of that class is allocated. The memory isn’t yet initialized.
- 해당 클래스의 새 인스턴스에 대한 메모리가 할당됩니다. 메모리가 아직 초기화 되지 않았습니다.

>A designated initializer for that class confirms that all stored properties introduced by that class have a value. The memory for these stored properties is now initialized.
- 해당 클래스의 지정된 이니셜라이져는 해당 클래스에 의해 도입된 모든 저장 프로퍼티에 값이 있음을 확인합니다. 이제 이러한 저장 프로퍼티에 대한 메모리가 초기화 됩니다.

>The designated initializer hands off to a superclass initializer to perform the same task for its own stored properties.
- 지정 이니셜라이져는 자신의 저장 프로퍼티에 대해 동일한 작업을 수행하기 위해 슈퍼클래스 이니셜라이져에 전달합니다.

> This continues up the class inheritance chain until the top of the chain is reached.
- 이것은 체인의 맨 위에 도달할 때까지 클래스 상속체인을 계속합니다.

Once the top of the chain is reached, and the final class in the chain has ensured that all of its stored properties have a value, the instance’s memory is considered to be fully initialized, and phase 1 is complete.
- 체인의 맨 위에 도달하고 체인의 최종 클래스가 모든 저장 프로퍼티에 값이 있음을 확인하면 인스턴스의 메모리가 완전히 초기화 된것으로 간주되고 1단계가 완료됩니다.

>Phase 2
- 2단계
Working back down from the top of the chain, each designated initializer in the chain has the option to customize the instance further.
- 체인의 맨 위에서 다시 아래로 작업하면 체인의 지정 이니셜라이져에는 인스턴스를 추가로 사용자 정의할 수 있는 옵션이 있습니다.

Initializers are now able to access self and can modify its properties, call its instance methods, and so on.
- 이니셜라이져는 이제 해당 프로퍼티의 self에 접근하고 프로퍼티를 수정하고 인스턴스 메서드를 호출하는 등의 작업을 수행할 수 있습니다.

> Finally, any convenience initializers in the chain have the option to customize the instance and to work with self.
- 마지막으로 체인의 모든 편의 이니셜라이져는 인스턴스를 사용자 정의 하고 self로 작업을 선택할 수 있다.

>Here’s how phase 1 looks for an initialization call for a hypothetical subclass and superclass:
- 다음은 1단계에서 가상의 하위 클래스와 상위클래스에 대한 초기화 호출을 찾는 방법입니다.

![](https://i.imgur.com/jeip4bh.png)
>In this example, initialization begins with a call to a convenience initializer on the subclass.
- 이 예제에서 초기화는 서브클래스의 편의 이니셜라이저에 대한 호출로 시작됩니다.
 
>This convenience initializer can’t yet modify any properties. It delegates across to a designated initializer from the same class.
- 이 편의 이니셜라이저는 아직 프로퍼티를 수정할 수 없습니다. 동일한 클래스의 지정 이니셜라이저에 위임 합니다.

>The designated initializer makes sure that all of the subclass’s properties have a value, as per safety check 1.
- 지정 이니셜라이저는 안전 검사 1에 따라 모든 하위 클래스 속성에 값이 있는지 확인합니다.

>   It then calls a designated initializer on its superclass to continue the initialization up the chain.
- 그런 다음 상위 클래스에서 지정된 이니셜라이저를 호출하여 체인위로 초기화를 계속합니다.

>The superclass’s designated initializer makes sure that all of the superclass properties have a value.
- 슈퍼클래스의 지정 이니셜라이저는 모든 슈퍼클래스 프로퍼티에 값이 있는지 확인합니다.

>There are no further superclasses to initialize, and so no further delegation is needed.
- 더이상 초기화할 슈퍼클래스의 프로퍼티가 없으므로 더 이상 위임이 필요하지 않습니다.

>As soon as all properties of the superclass have an initial value, its memory is considered fully initialized, and phase 1 is complete.
- 슈퍼클래스의 모든 프로퍼티가 초기값을 갖자마자 메모리가 완전히 초기화 된것으로 간주되고 1단계가 완료됩니다.

>Here’s how phase 2 looks for the same initialization call:
- 2단계에서 동일한 초기화 호출을 찾는 방법은 다음과 같습니다.

![](https://i.imgur.com/1e5NwxG.png)
The superclass’s designated initializer now has an opportunity to customize the instance further (although it doesn’t have to).
- 슈퍼클래스의 지정된 이니셜라이져는 이제 인스턴스를 추가로 커스터마이징 할 수 있는 기회가 있습니다.(선택사항)

>Once the superclass’s designated initializer is finished, the subclass’s designated initializer can perform additional customization (although again, it doesn’t have to).
- 슈퍼클래스의 지정 이니셜라이저가 완료되면 서브클래스의 지정 이니셜라이저가 추가 사용자 정의를 수행할 수 있습니다.(선택사항입니다.)

>Finally, once the subclass’s designated initializer is finished, the convenience initializer that was originally called can perform additional customization.
- 마지막으로, 서브 클래스의 지정된 이니셜라이저가 완료되면 원래 호출된 편의 이니셜라이저가 추가 사용자 정의를 수행할 수 있습니다.

https://velog.io/@wansook0316/Two-Phase-Initialization-2%EB%8B%A8%EA%B3%84-%EC%B4%88%EA%B8%B0%ED%99%94