前回の最後に紹介した Photon Unity Networking 2 (PUN2) について扱う。これは NCMB とは異なる機能を提供する。

# 参考資料/学習リソース

- [Photon Unity Networking 2 ドキュメント](https://doc-api.photonengine.com/ja-jp/pun/v2/)
  - 公式のマニュアル
  - "Modules", "Classes" のセクションはリファレンスとなっているので必要になるが、それ以外の説明は必ずしも良いものではないので要注意
- [PUN2（Photon Unity Networking 2）で始めるオンラインゲーム開発入門](https://zenn.dev/o8que/books/bdcb9af27bdd7d)
  - 公式のものではありませんが、無料で見られる PUN2 の記事ではボリューム・内容で一番よいと思います。


# Photon Unity Networking 2 (PUN2) のセットアップ

## PUN2 に含まれるサンプルゲームを動かしてみる

やることは大まかに以下になります。

1. Photon のユーザー登録をする
2. Photon のサイトでアプリケーションを作り、アプリケーション ID を取得する
3. （SDK + サンプル）のアセットをプロジェクトにインポートする
4. インポートしたプロジェクトが動くようにセットアップし、ビルドして動かす

## ユーザー登録と SDK のインポート

[初期設定とチュートリアル](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/c04ad5#%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97) ページの「初期設定」の作業をして下さい。「チュートリアル」の部分をやる必要はありません。

## サンプル (demo) を動かす

サンプルを動かすために、メニューから Window > Photon Unity Networking > Configure Demos (Build Setup) を選びましょう。これをすることで、Build Settings - Scenes In Build に必要なシーンが追加されます。

次にビルドをするのですが、その前にウインドウサイズを設定しましょう。なぜならネットワークゲームでは複数のゲームアプリを起動する必要があるので、ウインドウサイズが大きいと一台の PC で複数のアプリを起動した時に両方を同時に見られなくなります。

この設定は、Project Setting の以下の項目を設定します。

![](https://user-images.githubusercontent.com/4126881/213917332-3974f588-2597-40d6-8b01-60df01cb8891.png)

そうしたらビルドをしましょう。ビルドするフォルダはプロジェクトフォルダの直下（Assets や Library フォルダと同じ階層）に Builds というフォルダを作り、そこにビルドしてください。

ビルドできたら、アプリを２回起動します。同じウインドウが２つ開くので、両方のウインドウで Basic Tutorial > Load Demo の順にクリックしてあとは画面の指示に従ってください。これで２つのアプリが同期できます。

複数人いて PC が複数ある場合は、Photon の App Id を共有して全員で同じ App Id を設定して実行してみましょう。App Id は PhotonServerSettings アセットに記録されています。探す時は Window > Photon Unity Networking > Highlight Server Setting をクリックすると Project ウインドウで該当のアセットを見つけてくれます。

複数人で共有する場合は、ビルドする必要はありません。Editor から DemoHub-Scene を実行すればよいです。

# 準備: 教材パッケージをインポートする

[GameDev1-4-5.unitypackage](https://github.com/dsuz/unity-game-dev1-3d-2022/raw/master/UnityPackages/GameDev1-4-5.unitypackage) をダウンロードしてプロジェクトにインポートして次に進んでください。

# Transform と Animator を同期する

**/4-5 PUN2/1 Sync Transform, Animation/Sync Transform, Animation** シーンを Build Settings から Scenes In Build に追加し、ビルドして実行してみましょう。また、Unity Editor でそのシーンを開き、実行してみましょう。

ここでのポイントは以下のとおりです。

1. System オブジェクトに追加されている NetworkManager コンポーネントでサーバーへの接続、ルームの処理、プレイヤーインスタンスの生成を行っている。
2. FistController コンポーネントでプレイヤーの操作を処理している。PhotonView.IsMine == true の時しか操作を受け付けず、そうでない時は同期に任せている。

参照:

- [PUN2の予備知識](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/3305df)
- [プレイヤーとネットワークオブジェクト](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/e3765a)
- [同期1 : オブジェクト同期](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/272c0d)

# Rigidbody(2D) を同期する

先程と同様に、**/4-5 PUN2/2 Sync Rigidbody/Sync Rigidbody** シーンを Build Settings から Scenes In Build に追加し、ビルドして実行してみましょう。また、Unity Editor でそのシーンを開き、実行してみましょう。

個々でのポイントは以下の通りです。

1. BallController コンポーネントでプレイヤーの操作を処理している。PhotonView.IsMine == true の時しか操作を受け付けず、そうでない時は同期に任せている。

参照:

- [同期1 : オブジェクト同期](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/272c0d)

# ネットワークゲームには様々な面倒や制限がある

一台のコンピュータで完結するスタンドアローンのゲームと違って、ネットワークゲームを作るには様々な面倒や制限があり、ゲームの仕組みづくりが異なる。例えば以下のような違いがある。

1. 通信には必ず遅延がある
   - レースゲームの順位判定などは正確ではない
2. ネットワーク上を流れるデータは小さくするように工夫する必要がある
   - PUN2 では同期は一方向のみに制限されている（Owner → その他の一方向のみ）
   - Animator の同期ではパラメーターしか同期されない（Animator.Play() による直接のステート変更は同期されない）

# ここまでの流れ～最低限知っておくこと～

Photon を使ってネットワークゲームを作る最低限の知識として、以下を知っておかなければならない。

1. PUN2 の API を適切に呼んで、ルームに入室する

   - ルームを作ったユーザーをそのルームの「マスタークライアント」と呼ぶ

2. PhotonNetwork.Instantiate() メソッド（名前空間は Photon.Pun）を使って、クライアント間で同期したいオブジェクトを生成する（これで、入室中の全てのクライアント間でそのオブジェクトはインスタンス化される）

   - この時、生成するオブジェクトには PhotonView コンポーネントがアタッチされていなければならない
   - プレハブから生成する場合は、プレハブを Resources フォルダに入れて、PhotonNetwork.Instantiate() メソッドにはプレハブ名を文字列で指定する
   - PhotonView コンポーネントがアタッチされているオブジェクトには、同期したい項目によって適切な Photon〇〇View コンポーネントをアタッチし、設定しておく
   - いつも使っている Object.Instantiate() メソッドでインスタンス化した場合は、それを呼んだクライアント上にのみオブジェクトが生成される

3. クライアント間で同期しているオブジェクトを破棄する時は、PhotonNetwork.Destroy(), DestroyAll(), DestroyPlayerObject() を使って破棄することで、そのオブジェクトは全てのクライアントから破棄される

   - ただし呼び方に注意が必要で、例えば PhotonNetwork.Destroy() はそのオブジェクトの Owner からしか呼べない
   - その他のメソッドはヘルプテキストに使い方が説明されている

   

# PUN2 で何ができるのか

これまでは同期のみを扱ってきたが、PUN2 の機能には以下のようなものがある。

1. 同期（Transform, Rigidbody(2D), Animator）
2. RPC (Remote Procedure Call) を使ってリモートコンピュータのメソッドを呼び出す
   - 例えば、オブジェクトの破棄は Owner からしかできない。敵を破壊するなどの処理は Owner ではない自分ではできず、Owner 側で処理しなければならない。そのような場合にリモートの処理を呼び出す必要がある。
3. コンピュータをまたがってイベント通知を送る
   1. 例えば全員が揃ったらゲームを開始したり、決着がついた時など、一台のコンピュータで判定してその結果を他のコンピュータに送ることができる
4. ネットワークのターン制ゲームを作るためのコンポーネントが用意されている
5. ルームやオブジェクトにカスタム プロパティを追加することができる
   1. このカスタム プロパティは更新したら随時同期される
6. ロビーやルームを管理する API が用意されている
   1. 一般的なルームシステムは大抵作ることができる

# ActorNumber を使ってユーザーを区別する

**4-5 PUN2/4 ActorNumber/ActorNumber** シーンを開いて実行する。実行出来たらビルドして複数のクライアントを起動する。

すると、入室順に番号が振られる。この番号は Photon の機能で ActorNumber というルームに入室順に振られる番号を表示している。

ポイントは CicleController.Start() 内で ActorNumber（プレイヤーのルーム内 ID）を取得するところです。

プレイヤーが途中で抜けた場合はその ActorNumber は欠番となる。（例: プレイヤー 1, 2, 3, 4 が居て、2 が抜けた後、その次に参加したプレイヤーには 5 が振られる）

ActorNumber は入室した時に振られるので、それ以前に取得しようとしても -1 が返ってくる。

２人プレイの場合は、２人のプレイヤーを区別するためには「マスタークライアント」と「マスターではないクライアント」を区別するだけでよかった。しかし、３人以上になるとそれは使えない。ActorNumber というルーム内でプレイヤーを区別する ID を使って識別しなければならなくなる。

参照:

- [プレイヤーとネットワークオブジェクト](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/e3765a) - ActorNumber でページ内を検索してみるとよい

# Event を使って他のクライアントに通知を送る

## Event の動作を確認する

1. **4-5 PUN2/5 Event/Event** シーンを開いて実行する
2. 入室したら Raise Event ボタンをクリックする
3. ボタンを押すたびに Console と画面に２つのログが追加されていれば正しく動作している
4. ビルドして 2つ（以上）クライアントを起動し、片方のクライアントで発生したイベントを他方のクライアントで受け取れることを確認する
   - [ログを調べる](https://github.com/dsuz/network-game-dev-1st-term-2020/wiki/1st-term-3rd-week#ログを調べる) を参照して、Tail でログをウォッチしてもよい

## Event の実装方法

全体的に namespace があちこちに飛んでいるのでコーディング時には注意が必要である。基本的には Photon.Realtime, ExitGames.Client.Photon, Photon.Pun の３つを参照するとよい。詳細は以下の通り。

### Event を起こす (Raise/Fire)

RaiseEvent.cs に実装されている。イベントを起こすのに必要なことは以下の通り。

1. [Photon.Pun.PhotonNetwork.RaiseEvent()](https://doc-api.photonengine.com/ja-jp/pun/v2/class_photon_1_1_pun_1_1_photon_network.html#af05461cb7a83c79bbd206bb2ed2a07b8) メソッドを呼び出すことでイベントを起こせる
2. PhotonNetwork.RaiseEvent のパラメータの型は以下になる
   - [Photon.Realtime.RaiseEventOptions](https://doc-api.photonengine.com/ja-jp/pun/v2/class_photon_1_1_realtime_1_1_raise_event_options.html) （誰に送るかはここで指定する）
   - ExitGames.Client.Photon.SendOptions（リファレンスは見つからなかった）

その他の注意事項は以下の通り。

- イベントコードは 0~199 の範囲で指定できる
- RaiseEventOptions.Receiver に [ReceiverGroup](https://doc-api.photonengine.com/ja-jp/pun/v2/namespace_photon_1_1_realtime.html#a8058430b43015a65b81946afb4017e41) を指定することで、All, Others, MasterClient から誰がイベントを受け取るのか指定できる
- イベントコード 200 以降は Photon のシステムが利用している
  - そのため 200 以降のイベントコードは指定できない（指定すると警告が出力され、イベントは発生しない）
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない
  - シンプルに PhotonNetwork.RaiseEvent を呼び出せばよい

### Event を受け取る (Receive)

イベントを受け取る方法は以下の２通りのやり方がある。

#### IOnEventCallback インターフェイスでコールバックを受ける

ReceiveEventA.cs に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. MonoBehaviour の代わりに Photon.Pun.MonoBehaviourPunCallbacks クラスを継承する
2. [Photon.Realtime.IOnEventCallback](https://doc-api.photonengine.com/ja-jp/pun/v2/interface_photon_1_1_realtime_1_1_i_on_event_callback.html) インターフェイスも継承し、クラスに IOnEventCallback.OnEvent(ExitGames.Client.Photon.EventData) を実装する
3. イベントが Raise されると OnEvent メソッドが呼ばれる

注）イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい

#### PhotonNetwork.NetworkingClient.EventReceived に「呼び出されるメソッド」を登録する

ReceiveEventB.cs に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. ExitGames.Client.Photon.EventData 型の変数をパラメータとして受け取るメソッドを定義する
2. 定義したメソッドを [PhotonNetwork](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_network.html).NetworkingClient.[EventReceived](https://doc-api.photonengine.com/ja-jp/pun/v2/class_photon_1_1_realtime_1_1_load_balancing_client.html#afd506174aa1879a27668ca1252913619) イベントに登録する
3. イベントが Raise されると「登録したメソッド」が呼ばれるので、呼ばれた時の処理を実装する

注）

- イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない

参照: 

- [RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)
  - 公式のドキュメントだが、あまりわかりやすくない
  - 「PUN2 で始めるオンラインゲーム開発入門」の方にはイベントについての記述がない

# RPC を使ってリモートのメソッドを呼び出す

RPC を使うと、リモートコンピュータのメソッドを呼び出すことができる。こちらについては簡単な仕組みであるし、参考資料に詳しいのでそちらを参照されたし。

参照:

- [同期2 : RPC](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/2e3520)

# カスタム プロパティ

カスタム プロパティを使うと、ルームやプレイヤーのオブジェクトにプロパティを追加することができる。このカスタム プロパティは以下の特徴がある。

1. 一つのクライアントでプロパティを更新した時、全てのクライアントは誰が更新したのか通知（コールバック）を受け取ることができる
2. カスタム プロパティはネットワーク越しに取得することができる

参照:

- [同期3 : カスタムプロパティ](https://zenn.dev/o8que/books/bdcb9af27bdd7d/viewer/18e958)
  - 一つのルームで複数のプレイヤーがスコアを競う時の順位表の作り方がカスタム プロパティの使用例として詳しく説明されています

## サンプルを試す

**4-5 PUN2/6 Custom Properties/Custom Properties** シーンを開いて実行する。実行出来たらビルドして複数のクライアントを起動する。このサンプルでは以下のようにして、クライアント間でのライフの表示を同期している。

1. プレイヤー (Tank) の上にライフを表示している。これは弾 (Bullet) に当たる度に1ずつ減る。0になるとプレイヤーは消える。プレイヤーを破棄する操作はオーナーから行っている。
2. ライフの管理は TankLife コンポーネントにより行っている。ライフの数値はオーナーのみで管理している。
3. ライフの数値が減ると、オーナーはカスタム プロパティ "Life" の値を更新する。
4. カスタム プロパティを更新すると、その通知は TankLifeUI で受け取る。TankLifeUI では、更新されたカスタム プロパティの値でプレイヤー上部に表示された残りライフの値を更新する。

# ターン制ネットワークゲームを作る

## サンプルを試す

**4-5 PUN2/7 TurnBased/TicTacToe** シーンを開いて実行する。実行出来たらビルドして複数のクライアントを起動する。画面に表示された説明通りにゲームが動くことを確認して下さい。

## 仕組み・用語について

1. ターンベースのゲームを作るために、以下のクラス・インターフェイスを使う

   - [Photon.Pun.UtilityScripts.PunTurnManager クラス](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html)（コンポーネント）
   - [Photon.Pun.UtilityScripts.IPunTurnManagerCallbacks インターフェイス](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_pun_1_1_utility_scripts_1_1_i_pun_turn_manager_callbacks.html)

2. 上記のクラス・インターフェイスで提供する「ターン」の機能とは、「１ターンですべてのプレイヤーの行動が終わったら、次のターンになり、ターン２となる」という意味である

   - 従って、単に「ターン」という場合は、「すべてのプレイヤーが１回行動することができるフェーズ」を表す
   - 今回は「プレイヤーを交互に行動させる」タイプのターンベースゲームであるが、「ターン」という言葉と区別するために、「各プレイヤーが一回行動するフェーズ」の事は「自分のターン」と呼ぶ
   - ![](https://user-images.githubusercontent.com/4126881/68190975-d3600f80-fff1-11e9-8492-de9d41d1f006.png)

   

## ターンベースゲームの作り方

ターンベースゲームに必要な機能を作るには、以下を行う必要がある。

### 「自分のターン」は終了せずにメッセージを送る

各プレイヤーは [PunTurnManager.SendMove(object move, bool finished)](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#a375e2bed300efd55ea86ca8829b13327) メソッドを呼ぶことで各クライアントにメッセージを送ることができる。この時、送りたいメッセージを引数 move に渡す。引数 finished に false を渡すことで、「自分のターン」は終了せずにメッセージのみを送ることができる。

今回の TicTacToe では、「自分のターン」が終了するまでは〇/×を置く位置を何度も変えることができるが、これは「自分のターン」を終了せずにメッセージを送って実現している。サンプルでは TicTacToeManager.Move() でそれをやっている。

PunTurnManager.SendMove() を呼ぶと、コールバック関数 IPunTurnManagerCallbacks.OnPlayerMove() が呼ばれ、引数としてメッセージを受け取ることができる。コールバック関数は自分自身を含む全てのクライアントで呼ばれることに留意すること。

なお、引数 move は object 型であるが、基本的な型のオブジェクトは入れることができる。しかし、自分で作ったクラスを入れたい場合はシリアル化・逆シリアル化の処理を自分で作らなくてはならない。（大抵は json にシリアライズしてメッセージを送受信するでしょう）

### 「自分のターン」の終了を通知する

各プレイヤーは、そのターンでの自分の行動を終了する時、[PunTurnManager.SendMove(object move, bool finished)](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#a375e2bed300efd55ea86ca8829b13327) に引数 finished に true を渡すことで、自分のターンの終了を知らせることができる。

サンプルでは TicTacToeManager.EndTurn() でそれをしている。

### ターン関連のコールバック関数を実装する

[IPunTurnManagerCallbacks インターフェイス](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_pun_1_1_utility_scripts_1_1_i_pun_turn_manager_callbacks.html)には、以下の「イベント発生時に呼び出されるコールバック関数」が定義されているので、それを実装する。

- OnTurnBegins(int turn)
  - ターンが始まった時に呼ばれる
  - turn でターン番号が渡される
  - ターン番号は 1 から始まり、2, 3, 4, ... とターン毎にインクリメントする
- OnPlayerFinished(Photon.Realtime.Player player, int turn, object move)
  - プレイヤーがそのターンでの自分の行動（自分のターン）を終了した時に呼ばれる
  - プレイヤーは自分のターンを終了する時、PunTurnManager.SendMove 関数の第二引数に true を渡して呼び出す
  - player には行動を終了したプレイヤーの情報が渡されてくる
  - move には PunTurnManager.SendMove 関数の第一引数に渡した値が渡されてくる
- OnPlayerMove(Photon.Realtime.Player player, int turn, object move)
  - プレイヤーが PunTurnManager.SendMove を「自分のターンを終了せずに」呼んだ時に呼ばれる
- OnTurnCompleted(int turn)
  - 全てのプレイヤーが「自分のターン」を終了し、「ターン」が終了した時に呼ばれる
- OnTurnTimeEnds(int turn)
  - PunTurnManager.TurnDuration に設定した「ターンの制限時間（秒）」が経過した時に呼ばれる
  - PunTurnManager.TurnDuration に 0 を設定して無制限にすることはできない

サンプルでは TicTacToeManager に上記のメソッドを実装している。

### PunTurnManager コンポーネントを準備する

PunTurnManager はコンポーネントであるため、適当な GameObject に追加して準備しておく必要がある。また、自分のターン終了を通知する時にはコンポーネントのインスタンスに対して SendMove 関数を呼ぶ必要がある。

この時に注意することは以下の通り。

- PunTurnManager コンポーネントはルーム入室後に Active/enabled にすること
  - そうしないとエラーが出力される
  - そのためには以下のどちらかの方法をとる
    - PunTurnManager コンポーネントを GameObject に追加しておき、ルーム入室後にコンポーネントを enabled にする
    - ルーム入室後に GameObject.AddComponent 関数を使って PunTurnManager コンポーネントを追加する
  - サンプルでは前者の方法を取っていて、NetworkGameManagerTurnBased.SetupTurnManager() でそれをしている

### PunTurnManager のインスタンスに対してコールバックのリスナーを登録する

[PunTurnManager.TurnManagerListener](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_utility_scripts_1_1_pun_turn_manager.html#adc5120128eb528b2002bbe7031f81527) に、IPunTurnManagerCallbacks インターフェイスを継承したクラスのインスタンスを代入する。これにより、そのインスタンスでは先で実装したターン関連のコールバック関数が呼ばれるようになる。

今回は NetworkGameManagerTurnBased.SetupTurnManager() でそれをしている。

## まとめ

![](https://user-images.githubusercontent.com/4126881/68197214-31462480-fffd-11e9-8e24-baa3517b308f.png)

# ターン制ゲームをデザインするのは難しい

ターン制のコンピュータゲームを開発するのは難しいです。特に、ゲームのルールを作る際に、ゲームエンジンにはそれを楽にする機能がなく、すべてをプログラミングしなければなりません。物理エンジンを使ったアクションゲームなどはゲームエンジンの機能をうまく組み合わせることで比較的簡単に作ることができますが、ターン制ゲームについてはそういうわけにはいきません。また、いきなりプログラミングし始めても、そのゲームが面白いかどうかわかりません。

一つの案として、以下のような作り方をするとよいと思います。

1. コンピュータを使わずに実物のボードゲームやカードゲームを作る
2. 遊びながらルールを改善する
3. ルールの中にコンピュータでプログラミングしづらいものがあったら、プログラミングしやすいルールに変更できないか検討する
4. 面白く、かつプログラミングできそうなゲームができたら、アプリ開発をスタートする

技術の学習を目的としているならば、既存のカードゲーム特にトランプゲームなどよいと思います。[アセット](https://assetstore.unity.com/packages/3d/props/tools/free-playing-cards-pack-154780)もあります。ポーカーやブラックジャックなど、多くの人がルールを知っていて、かつルールが単純なものがよいでしょう。またはオセロなどもよいでしょう。挑戦したいならチェスなどもよいと思います。将棋や麻雀はルールが難しいです。
