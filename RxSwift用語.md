|用語|意味|
|:--|:--|
|Observable|(観測可能)イベント発生元|
|Observer|(観察する)イベント処理|
|Dispose|(処分する)購読破棄|
|Disposable|(使い捨て)|
|Subject/Relay|(件名/リレー)イベントの検知に加えて、イベントの発生もできるクラス|
|||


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



