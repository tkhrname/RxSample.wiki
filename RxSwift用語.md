|用語|意味|
|:--|:--|
|Observable|(観測可能)イベント発生元|
|Observer|(観察する)イベント処理|
|Dispose|(処分する)購読破棄|
|Disposable|(使い捨て)|
|Subject/Relay|(件名/リレー)イベントの検知に加えて、イベントの発生もできるクラス|
|bind|指定したものにイベントストリームを接続(subscribeして値をセットすることとほぼ同じ)|
|Operator|Observableに対してイベントの値の加工を施して、新たにObservableを生成する仕組み|


### Subject / Relay
Observable: イベントを検知

Subject/Relay: イベント検知 & イベントを発生させる

Behavior: (バッファ)subscribe時に一つ過去のイベントを受け取ることができる。

||流せるイベント|バッファ|
|:--|:--|:--|
|PublishSubject|onNext, onError, onComplete|持たない|
|BehaviorSubject|onNext, onError, onComplete|持つ|
|PublishRelay|onNext|持たない|
|BehaviorRelay|onNext|持つ|

#### 使い分け
- Subject: 「通信処理やDB処理など」エラーが発生した時にその内容によって処理を分岐させたい場合
- Relay: UIに値をバインドする

＊ UIにBindしているObservable(イベント発生元)でonErrorやonCompleteが発生すると購読(Subscribe)が止まってしまって、その先のタップイベントや入力イベントを拾えなくなってしまうのでonNextだけが流れることが保証されているRelayを使う

＊ SubjectやRelayはpublicで定義してしまうとクラス外からもイベントを発生させることができてしまうためSubject/Relayはprivateで定義してObservableを外部公開にする。

### Bind
Observable/Observerに対してbindメソッドを使うと、指定したものにイベントストリームを接続できる。
RxSwiftのbindは単方向データバインディング

```
// 以下のコードは同じ動作をする
// bindを利用
self.nameTextField.rx.text
    .bind(to: self.nameLabel.rx.text)
    .disposed(by: self.disposeBag)

// subscribeを利用
self.nameTextField.rx.text.subscribe(onNext: { text in
    self.nameLabel.text = text
}).disposed(by: self.disposeBag)
```

### Operator
- Observavleに対してイベントの値の変換・絞り込みなどの加工を施して、新たにObservableを生成する仕組み。
- 二つのObservableのイベントを合成・結合できる。

#### よく使われるOperator
- 変換
  - map: 通常の高階関数と同じ働き
  - flatMap:
  - reduce:
  - scan: reduceと似ている。途中結果もイベントを発行できる
  - debounce: 指定時間イベントが発生しなかったら、最後に流されたイベントを流す
- 絞り込み
  - filter:
  - take: 指定時間の間だけイベントを通知してonCompletedする
  - skip: 指定時間の間はイベントを無視する
  - distinct: 重複イベントを除外する
- 組み合わせ
  - zip: 複数のObservableを組み合わせる(異なる型でも可能)
  - merge: 複数のObservableを組み合わせる(異なる型では不可能)
  - combineLatest: 複数のObservableの最新値を組み合わせる(異なる型でも可能)
  - sample: 引数に渡したObservableのイベントが発生されたら、元のObservableの最新イベントを通知
  - concat: 複数のObservableのイベントを順番に組み合わせる（異なる型で不可能）










