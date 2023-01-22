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

# RPC を使ってリモートのメソッドを呼び出す

# Event を使って他のクライアントに通知を送る

# ターン制ネットワークゲームを作る

# ターン制ゲームをデザインするのは難しい

# カスタム プロパティ

