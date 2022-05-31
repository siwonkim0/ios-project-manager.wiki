## TableView HeaderView 공백 제거

![image](https://user-images.githubusercontent.com/70251136/157048130-3fc6a2c8-8fac-4ab8-bde9-1a8b73d2beaa.png)

![image](https://user-images.githubusercontent.com/70251136/157048192-37629794-1f23-4ff6-86db-5e0269b83875.png)


iOS 15부터 tableView의 HeaderView 윗부분에 공백이 생겼다.

iOS 15부터 생긴 `sectionHeaderTopPadding`을 설정하여 공벡을 없애 위 문제를 해결하였다.

[https://medium.com/@GalvinLi/fix-the-table-header-gap-in-ios-15-197debb92608](https://medium.com/@GalvinLi/fix-the-table-header-gap-in-ios-15-197debb92608)

```swift
if #available(iOS 15, *) {
    todoTableView.sectionHeaderTopPadding = 1
}
```