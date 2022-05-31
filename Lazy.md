## Lazy 키워드 사용에 대한 고민

```swift
private lazy var entireStackView: UIStackView = {
        let stackView = UIStackView(arrangedSubviews: [titleLabel, totalCountLabel, spacerView])
        stackView.axis = .horizontal
        stackView.alignment = .center
        stackView.distribution = .fill
        stackView.spacing = Design.entireStackViewSpacing
        stackView.translatesAutoresizingMaskIntoConstraints = false
        return stackView
    }()
```

Lazy 키워드의 사용 용도는 처음부터 메모리에 올리지 않고, 호출시 메모리에 올리기 위해 사용하는 것이다.

Lazy 키워드를 사용시 주의할 점에 대해서 고민해보았다. 

### 메모리 누수

첫번째로 변수에 클로저의 실행 결과를 할당하는 경우는 메모리 누수의 위험이 없다.

두번째로 변수의 타입을 클로저로 설정하여 클로저 실행의 결과가 아닌 클로저 자체를 담고 있는 변수라면 메모리 누수의 위험성이 있어서 [weak self]로 메모리 누수를 방지해줘야한다.

```swift
lazy var greeting: String = {
    return "Hello my name is \((self.name))"
}()
```

```swift
lazy var greeting: () -> String = { [weak self] in
    return "Hello my name is \(((self?.name))!)"
}
```

사용시 주의할 점은 만일 해당 클로저에서 self를 참조할 시 메모리 누수가 발생할 수 있다는 점이 있다.

또한 swift 코드는 기본적으로 thread-safe 하지 않기 때문에 여러 스레드가 동시에 해당 lazy var 변수에 접근한다면 해당 lazy 변수가 여러번 생성될 위험이 있으므로 lazy var 는 멀티 스레드 환경에서 접근하면 안된다. 

위 사항들에 대해 고민해본 결과 해당 코드는 메모리 누수될 일이 없음을 확인하였고, lazy의 용도와 달리 stackView는 처음부터 메모리에 올려야되는 뷰이므로 쓸 필요가 없어보여 제거하였음

```swift
private let entireStackView: UIStackView = {
        let stackView = UIStackView()
        stackView.axis = .horizontal
        stackView.alignment = .center
        stackView.distribution = .fill
        stackView.spacing = Design.entireStackViewSpacing
        stackView.translatesAutoresizingMaskIntoConstraints = false
        return stackView
    }()
```