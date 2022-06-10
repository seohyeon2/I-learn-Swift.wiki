# Overriding

- 재정의

> A subclass can provide its own custom implementation of an instance method, type method, instance property, type property, or subscript that it would otherwise inherit from a superclass. This is known as overriding.
> 
- 하위클래스는 인스턴스 메서드, 타입 메서드, 인스턴스 프로퍼티, 타입 프로퍼티 또는 서브스크립트의 실행을 사용자 정의 할 수 있습니다. 그게 아니라면 상위클래스에서 상속됩니다. 이를 재정의라고 합니다.

> To override a characteristic that would otherwise be inherited, you prefix your overriding definition with the override keyword.
> 
- 상속될 수 있는 특성을 재정의 하려면 다음과 같이 하십시오 재정의 하려는 값 앞에 overriding키워드를 붙입니다.

> Doing so clarifies that you intend to provide an override and haven’t provided a matching definition by mistake.
> 
- 이렇게 하면 실수로 일치하는 정의를 제공하지 않고 재정의를 해야하는 의도가 있음을 분명히 할 수 있습니다.

> Overriding by accident can cause unexpected behavior, and any overrides without the override keyword are diagnosed as an error when your code is compiled.
> 
- 실수로 재정의를 하게 되면 예기치 않은 동작이 발생할 수 있으며 override키워드가 없으면 코드가 컴파일 될때 에러를 판단하게 됩니다.

> The override keyword also prompts the Swift compiler to check that your overriding class’s superclass (or one of its parents) has a declaration that matches the one you provided for the override.
> 
- 이 override키워드는 슈퍼클래스에 재정의를 위해 재공받은 선언이 있는지 확인하도록 스위프트 컴파일러에 프롬포트를 표시합니다.

> This check ensures that your overriding definition is correct.
> 
- 이 검사는 재정의가 올바른지 확인합니다.

## Accessing Superclass Methods, Properties, and Subscripts

- 슈퍼클래스 매서드, 프로퍼티 및 서브스크립트 접근하기

> When you provide a method, property, or subscript override for a subclass, it’s sometimes useful to use the existing superclass implementation as part of your override.
> 
- 메서드, 프로퍼티, 또는 서브스크립트는 슈퍼클래스의 구현중 일부분을 재정의 하는것이 유용한 경우가 있습니다.

> For example, you can refine the behavior of that existing implementation, or store a modified value in an existing inherited variable.
> 
- 예를 들면, 기존 구현의 동작을 구체화하거나 기존의 상속된 변수에 수정된 값을 저장할 수 있습니다.

> Where this is appropriate, you access the superclass version of a method, property, or subscript by using the super prefix:
> 
- super접두사를 사용하여 매서드나 프로퍼티 또는 서브스크립트에 접근 할 수 있습니다.

> An overridden method named someMethod() can call the superclass version of someMethod() by calling super.someMethod() within the overriding method implementation.
> 
- 재정의 된 매서드 내에서 someMethod()는 super.somMethod()로 호출하여 메서드를 재정의 할 수 있습니다.

> An overridden property called someProperty can access the superclass version of someProperty as super.someProperty within the overriding getter or setter implementation.
> 
- someProperty라는 재정의된 프로퍼티는 super키워드를 사용해서 somePreperty에 접근할 수 있고 someProperty내에서 getter와 setter를 재정의 해줄 수 있습니다.

> An overridden subscript for someIndex can access the superclass version of the same subscript as super[someIndex] from within the overriding subscript implementation.
> 
- 재정의된 someIndex의 서브스크립트는 같은 서브 스크립트 재정의로 선언된 서브스크립트내에서 super[someIndex]를 사용하여서 슈퍼클래스 버전에 접근할 수 있습니다.

## Overriding Methods

- 재정의 메서드

> You can override an inherited instance or type method to provide a tailored or alternative implementation of the method within your subclass.
> 
- 상속된 인스턴스 또는 타입 메서드를 재정의 하여 서브클래스내의 메서드에서 맞춤형 또는 대체적으로 구현 할 수 있습니다.

> The following example defines a new subclass of Vehicle called Train, which overrides the makeNoise() method that Train inherits from Vehicle:
> 
- 다음 예제에서는 Vehicle의 서브클래스로 Train을 정의하고, makeNoise()메서드를 재정의 합니다.

```swift
class Train: Vehicle {
    override func makeNoise() {
        print("Choo Choo")
    }
}
```

> If you create a new instance of Train and call its makeNoise() method, you can see that the Train subclass version of the method is called:
> 
- Train의 makeNoise()메서드의 새 인스턴스를 만들고 해당 메서드를 호출하면 서브클래스 버전의 메서드가 호출되는 것을 볼 수 있습니다.
- 

```swift
let train = Train()
train.makeNoise()
// Prints "Choo Choo"
```