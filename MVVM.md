- View와 Model의 관계를 끊고, View를 추상화한 ViewModel를 구현하였습니다.

  ### View

  - UI 요소들을 의미합니다.
  - View는 자신의 State를 사용자에게 표현할 뿐 아니라, 사용자가 명령을 내릴 수단을 제공합니다.

  ```swift
  struct LandmarkList : View {
      @ObjectBinding
      var viewModel: LandmarkListViewModel
     
      var body: some View {
        ...
            	// $viewModel.showFavoritesOnly : ViewModel의 State와 Binding
              Toggle(isOn: $viewModel.showFavoritesOnly) {
                  Text("Favorites only")
              }
              ForEach(viewModel.cellViewModels) { cellViewModel in
                  NavigationButton(destination: LandmarkDetailView(viewModel: cellViewModel.detailViewModel)) {
                      LandmarkRow(viewModel: cellViewModel)
                  }
              }.onDelete {
                	// ViewModel의 Command를 이용하여 사용자의 명령을 수행합니다.
                  self.viewModel.preformRemoveLandmark(indexes: $0.map { $0 })
              }
          }.navigationBarTitle(Text("Landmarks"))
      }
  }
  ```

  ### ViewModel

  - 추상화된 뷰를 의미합니다.
  - **View의 State를 유지**합니다.
  - Model의 값을 View에 보여줄 때, 값의 변환을 위한 **Value Converter** 역할을 수행합니다.
  - 사용자의 명령을 위하여 **Command** 를 갖습니다.

  ```swift
  final class LandmarkListViewModel: BindableObject {
      var didChange = PassthroughSubject<LandmarkListViewModel, Never>()
    
    	// View의 State
      var showFavoritesOnly: Bool = false {
          didSet {
              didChange.send(self)
          }
      }
      ...
    	// Command
      func preformRemoveLandmark(indexes: [Int]) {
          indexes.forEach { index in
              repository.delete(item: displayLandmarks[index])
          }
      }
  }
  ```

  ### Model

  - 데이터, 비지니스 로직, 서비스 클라이언트 등으로 구성됩니다.