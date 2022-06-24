### Automatic Initializer Inheritance(자동 이니셜라이저 상속)

> As mentioned above, subclasses don’t inherit their superclass initializers by default. However, superclass initializers are automatically inherited if certain conditions are met.

위에서 언급했듯이 서브클래스는 기본적으로 슈퍼클래스 이니셜라이저를 상속하지 않습니다, 그러나 특정 조건이 충족되면 슈퍼클래스 이니셜라이저가 자동으로 상속 됩니다.

> In practice, this means that you don’t need to write initializer overrides in many common scenarios, and can inherit your superclass initializers with minimal effort whenever it’s safe to do so.

실제로 이것은 많은 일반적인 시나리오에서 이니셜라이저 재정의를 작성할 필요가 없으며 그렇게 하는 것이 안전할 때마다 최소한의 노력으로 슈퍼클래스 이니셜라이저를 상속할 수 있음을 의미 합니다.

> Assuming that you provide default values for any new properties you introduce in a subclass, the following two rules apply:

하위 클래스에 도입하는 모든 새 속성에 대한 기본값을 제공한다고 가정하면 다음 두 가지 규칙이 적용됩니다.

> Rule 1
If your subclass doesn’t define any designated initializers, it automatically inherits all of its superclass designated initializers.

규칙1
서브 클래스가 지정된 이니셜라이저를 정의하지면 자동으로 모든 슈퍼클래스 지정 이니셜라이저를 상속 합니다.


> Rule 2
If your subclass provides an implementation of all of its superclass designated initializers—either by inheriting them as per rule 1 or by providing a custom implementation as part of its definition—then it automatically inherits all of the superclass convenience initializers.

규칙2
하위 클래스가 모든 상위 클래스 지정 이니셜라이저의 구현을 제공하는 경우 - 규칙 1에 따라 상속을 통해 또는 정의의 일부로 사용자 정의 구현을 제공하면 자동으로 모든 상위 클래스 편의 이니셜라이저를 상속 합니다.

> These rules apply even if your subclass adds further convenience initializers.

이러한 규칙은 하위 클래스가 편의 이니셜라이저를 추가하는 경우에도 적용 됩니다.

>💡 NOTE<br/>
A subclass can implement a superclass designated initializer as a subclass convenience initializer as part of satisfying rule 2.

💡 노트<br/>
서브 클래스는 규칙 2를 만족하는 일부로 서브클래스 편의 이니셜라이저로서 슈퍼클래스 지정 이니셜라이저를 구현할 수 있습니다.

> Designated and Convenience Initializers in Action