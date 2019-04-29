### メソッドチェーンのように書ける
メソッドチェーン: メソッドを実行してその結果に対して更にメソッドを実行するような書き方。

```swift:buttonイベントの購読
button
  .rx // Rx化(Reactive<UIButton>)
  .tap // ControlEvent<Void>
  .subscribe(onNext: { /* 処理 */ }) // Disposable
  .disposed(by: disposeBag) // Void
```

1. ストリームを購読(subscribe)
2. ストリームにイベントが流れてきた時にどうするかを定義
3. クラスが破棄されると同時に購読を破棄させるように設定


```
import UIKit
import RxSwift
import RxCocoa

class ViewController: UIViewController {
    
    private let disposeBag = DisposeBag()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        let helloWorldSubject = PublishSubject<String>()
        
        helloWorldSubject.subscribe(onNext: { message in
            print("onNext: \(message)")
        }, onError: { error in
            print("onError: \(error)")
        },
           onCompleted: {
            print("onCompleted")
        },
           onDisposed: {
            print("onDisposed")
        })
            .disposed(by: disposeBag)
        
        helloWorldSubject.onNext("Hello World!")
        helloWorldSubject.onNext("Hello World!!")
        helloWorldSubject.onNext("Hello World!!!")
        helloWorldSubject.onCompleted()
    }

}
/*
onNext: Hello World!
onNext: Hello World!!
onNext: Hello World!!!
onCompleted
onDisposed
*/
```


