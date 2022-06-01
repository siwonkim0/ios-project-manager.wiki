### 앱 실행시 ListVC에 서버 데이터 불러오기

```swift
# ListViewModel
private var projects: [Project] = [] {
    didSet {
	onUpdated?()
    }
}

func fetchAll() {
    projects = useCase.fetchAll()
}
```

```swift
# ListViewController
viewModel?.onUpdated = {
    self.tableViews.forEach 
        $0.reloadData()
    }
}
```

```swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let state = ((tableView as? ProjectListTableView)?.state)
    let cell = tableView.dequeueReusableCell(withClass: ProjectListTableViewCell.self)
    let project = retrieveSelectedData(indexPath: indexPath, state: state)
    let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: Date())

    if (project?.date) < yesterday {
        cell.populateDataWithDate(title: project?.title ?? "", body: project?.body ?? "", date: project?.date ?? Date())
    } else {
        cell.populateData(title: project?.title ?? "", body: project?.body ?? "", date: project?.date ?? Date())
    }

    return cell
}
```

기존 클로저 방식을 통해  viewModel이 가진 프로젝트가 정상적으로 네트워킹하여 데이터를 가져와 `projects`에 저장할 경우 tableView를 Reload하도록 구현하였음

이를 RxSwift를 적용해 정상적으로 네트워킹하여 데이터를 가져왔을 때 변경되는 output의 프로퍼티를 `subscribe` 하고 `tableView` 에 데이터를 바인딩하도록 변경하였음

```swift
let input = ProjectListViewModel.Input()
let output = self.viewModel?.transform(input: input)

output?.todoProjects
    .do(onNext: { [weak self] in
        (self?.todoTableView.tableHeaderView as? ProjectListTableHeaderView)?.populateData(title: $0.first?.state.title ?? "TODO",  count: $0.count)
    })
    .asDriver(onErrorJustReturn: [])
    .drive(
        todoTableView.rx.items(
            cellIdentifier: String(describing: ProjectListTableViewCell.self),
            cellType: ProjectListTableViewCell.self)
    ) { _, item, cell in
        guard let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: Date()) else { 
	    return 
	}
        if item.date < yesterday {
            cell.populateDataWithDate(title: item.title, body: item.body, date: item.date)
        } else {
            cell.populateData(title: item.title, body: item.body, date: item.date)
        }
    }.disposed(by: disposeBag)
```
- ListVC에서 할일 터치시 EditDetailVC로 데이터 전달 : Delegate
- EditDetailVC에서 할일 수정 : RxSwift

### Input/Output Modeling

뷰모델에 Input과 Output을 정의했습니다.
뷰, 뷰컨트롤러에서 들어오는 입력 값을 Input으로 정의하고 Input과 데이터를 가공하여 뷰에 보여질 데이터를 Output으로 바인딩했습니다.