# 箱庭ドローン Quest 3 導入手順（model1.apk をインストールして起動するまで）

## 1. はじめに

この手順書のゴールは、Meta Quest 3 に箱庭ドローンのアプリ（model1.apk）をインストールし、起動するところまでです。ドローンの操縦は次のマニュアルで扱います。

- 対象: Quest 3 本体の初期設定（Metaアカウント作成、スマホとのペアリング）が済んでいる初学者
- 所要時間の目安: 初回は60〜90分（開発者登録を含む）。2回目以降は10分程度
- 配布ファイル: [model1.apk（v3.1.2）](https://github.com/hakoniwalab/hakoniwa-unity-drone/releases/download/v3.1.2/model1.apk)、サイズは約77.5MB（77,499,141バイト）
- 重要: Quest 3 は標準ではMetaのストア以外のアプリを実行できません。APKを入れるには「開発者モード」の有効化が必要です

### 1.1 全体の流れ

1.1.1 開発者チームを作成し、アカウントを認証する（PCまたはスマホ）

1.1.2 スマホのMeta Horizonアプリで、Quest 3 の開発者モードをオンにする

1.1.3 PCで model1.apk をダウンロードする

1.1.4 Meta Quest Developer Hub（MQDH）で APK を Quest 3 にインストールする

1.1.5 Quest 3 のライブラリから起動する

### 1.2 用意するもの

| 物 | 条件・メモ |
| --- | --- |
| Quest 3 本体 | 充電済み。初期設定とスマホとのペアリングが完了していること |
| スマホ | Meta Horizonアプリを導入済み。Quest 3 と同じMetaアカウントでサインイン |
| PC | Windows、Mac、Linux のいずれか。MQDHを導入する |
| USB-Cケーブル | データ通信に対応したもの。充電専用ケーブルでは認識されない |
| Wi-Fi | APKのダウンロード用 |
| Metaアカウント | 18歳以上で、開発者として認証できること。作成方法は[Meta公式ガイド](https://www.meta.com/ja-jp/blog/quest/getting-started-with-meta-accounts/) |

## 2. 事前準備: 開発者モードを有効にする

Quest 3 は初期状態ではMetaのストアからインストールしたアプリしか実行しません。ストア以外のAPKを動かすには、開発者チームへの所属、本人確認、開発者モードの3つが必要です。いずれも1回だけ行えば済みます。手順はMeta公式の[デバイス設定ガイド](https://developers.meta.com/vr/documentation/native/android/mobile-device-setup/)に沿っています。

### 2.1 開発者チームを作る

2.1.1 PCまたはスマホのブラウザで、Meta Horizon Developer Dashboard の[Create New Team ページ](https://developers.meta.com/vr/manage/organizations/create/)を開く

2.1.2 Quest 3 に使っているMetaアカウントでログインする

2.1.3 チーム名を入力して「Submit」を押す。名前はストアで配布するアプリに表示されるため慎重に決める（個人利用なら自分の名前などで問題ない）

2.1.4 開発者向けNDA（秘密保持契約）が表示されたら「I Agree」を選び、もう一度「Submit」を押す。「My Apps」ページが開けば完了

画面の表記は「Team」と「Organization」が混在しますが、同じものです。スマホ専用のアプリはなく、PCと同じWebページをスマホのブラウザで開きます。画面の見え方は機種で異なる場合があります。

### 2.2 アカウントを認証する

2.2.1 [認証ページ](https://developers.meta.com/vr/manage/verify/)（Developer Dashboard の「Verification」タブ）を開き、必要ならMetaアカウントでログインする

2.2.2 次のどちらかで本人確認を行う。携帯電話番号を登録してSMSの二段階認証を設定するか、支払い方法を追加する（PayPalは対象外）。スマホなら電話番号の登録が手軽ですが、SMSに対応した国・携帯会社である必要があります

開発者モードを有効にする前に、チームへの所属と認証の両方が必要です。

### 2.3 開発者モードをオンにする

2.3.1 スマホでMeta Horizonアプリを開く

2.3.2 画面下部の「ヘッドセット」アイコン（メニュー内の「デバイス」の場合もあります）から、ペアリング済みの Quest 3 を選ぶ

2.3.3 ヘッドセット設定（Headset Settings）の「Developer Mode」をオンにする

2.3.4 Quest 3 を装着し、画面の案内に従って設定を完了する

開発者モードの切り替えはスマホで行い、PCは使いません。「Developer Mode」の項目が見当たらないときは、チーム作成と認証が済んでいるかを確認してください。

> メニューの名称や位置はアプリの更新で変わります。画面と食い違う場合は、Meta公式ガイドの最新版を優先します。

## 3. 手順A（推奨）: PCとMQDHでAPKをインストールする

初学者はこの手順で進めます。Meta公式の開発者ツール「Meta Quest Developer Hub（MQDH）」を使い、APKのファイルをドラッグして落とすだけでインストールできます。公式の[デプロイ手順](https://developers.meta.com/horizon/documentation/native/android/ts-mqdh-deploy-build/)もあわせてご確認ください。

### 3.1 インストール手順

**3.1.1 APKをPCにダウンロードする**: PCのブラウザで次のURLを開く。クリックすると model1.apk が自動で保存される。

```text
https://github.com/hakoniwalab/hakoniwa-unity-drone/releases/download/v3.1.2/model1.apk
```

**3.1.2 MQDHを入れる**: 「Meta Quest Developer Hub」をMetaの開発者サイトからダウンロードし、PCにインストールする。Windowsでは、Quest を認識させるためにOculus ADBドライバーも必要になる。

**3.1.3 MQDHにサインインする**: 事前準備で使ったMetaアカウント（開発者アカウント）でログインする。

**3.1.4 Quest 3 をPCにつなぐ**: USB-Cデータケーブルで接続する。

**3.1.5 USBデバッグを許可する**: Quest 3 を装着すると「USBデバッグを許可しますか？」という確認が出る。「許可」を選ぶ。

**3.1.6 接続を確認する**: MQDHの「Device Manager」を開くと、「Connected Device: Meta Quest 3」として表示される。

**3.1.7 APKをインストールする**: 3.1.1で保存した model1.apk をMQDHのウィンドウにドラッグし、「Connected Device」の欄にドロップする。「Add Build」ボタンからファイルを選んでもよい。同じアプリが入っている場合は上書きされる。

**3.1.8 完了を確認する**: MQDHのアプリ一覧（Apps）にmodel1が表示されれば完了。USBケーブルを抜いてよい。

### 3.2 MQDHを使わない場合（adbコマンド）

コマンド操作に慣れている人向けです。手順3.1.1・3.1.4・3.1.5 の後で、model1.apk のあるフォルダで次を実行します。

```bash
adb devices
adb install -r model1.apk
```

`adb devices` で Quest 3 が `device` と表示されていれば接続成功です。`unauthorized` と表示されたときは、Quest 3 の「USBデバッグを許可」の確認に答えてからやり直します。

## 4. 手順B（一部確認済み）: Quest 3 単体でダウンロードからインストールまで行う

Quest 3 だけで、ダウンロードから実行、ドローンの飛行までできることを実機で確認済みです。ダウンロードは本体のブラウザで行え、事前に開発者モード（2章）の有効化が必要です。APKを開いてインストールするアプリと操作は未記録のため、分かり次第この節に追記します。

| 方法 | 状況 | 備考 |
| --- | --- | --- |
| ストア配布のファイル管理アプリ（VR Android File Manager） | 使えない | 2025年8月にストアへ登場したが、メタにより削除された。[UploadVRの記事](https://www.uploadvr.com/meta-delists-quest-app-let-you-install-apks-without-pc/)を参照 |
| その他のファイル管理アプリ（AnExplorer など） | 要検証 | 公式ページに、初回導入はPCのADBやSideQuest経由とも説明があり、PCなしで完結するとは言い切れない |
| Quest 3 のブラウザでAPKをダウンロード | 確認済み | ダウンロードできることを確認。保存先は未記録 |

開発者モードの有効化はスマホだけで完了します。ブラウザでのダウンロードは実機で確認済みですが、APKを開いてインストールするアプリと操作は記録できていません。

### 4.1 実機で確かめること

- [ ] Quest 3 のブラウザで model1.apk のURLを開くと、ダウンロードが始まる（確認済み）
- [ ] ダウンロード後、ファイルを開ける場所が Quest 3 内にあるか
- [ ] APKをタップしたとき、インストールの確認画面が出るか
- [ ] 結果に関わらず、なぜそうなったかをスクリーンショットで記録する

### 4.2 URL入力を減らすアイデア（未検証）

VR内で長いURLを打つのはつらいため、次の方法を試してみる価値があります。

- 短縮 URL を作り、手順書に載せる
- マニュアルを公開するGitHubのREADMEにリンクを置き、Quest 3 のブラウザでブックマークする

こちらも実機で増える手間を確かめてから、本編に取り込むか決めます。

## 5. 起動確認とトラブルシューティング

インストールしたアプリは、Quest 3 のライブラリの「Unknown Sources」に入ります。ストアのアプリ一覧には出てこない点に注意してください。

### 5.1 起動する

5.1.1 Quest 3 を装着し、コントローラーのMetaボタン（メニューボタン）を押してメニューを開く

5.1.2 「ライブラリ」を開く

5.1.3 左の一覧（あるいはフィルター）から「Unknown Sources」を選ぶ。表示名は言語設定で異なる場合がある

5.1.4 model1（アプリ名は実機で確認）を開く

### 5.2 操作の前提

- 箱庭ドローンはハンドトラッキングでは動かせません。操作には Quest 3 のコントローラーを使います
- プレイエリア（ガーディアン）を設定し、周りに物がない場所で開始する
- コントローラーでの浮上・旋回などの操作方法は、次のマニュアルで解説する

### 5.3 うまくいかないとき

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| 「Developer Mode」の項目がスマホに出ない | 開発者チームの未作成、アカウントの未認証、または18歳未満 | 2.1、2.2を確認する |
| MQDHにQuest 3 が表示されない | 充電専用ケーブル、開発者モードがオフ、USBデバッグを許可していない | データ通信対応ケーブルに変え、装着して「許可」を選ぶ。WindowsではOculus ADBドライバーを確認する |
| インストールしたのにアプリが見つからない | ストアではなく「Unknown Sources」に入っている | ライブラリのフィルターを「Unknown Sources」に切り替える |
| APKのダウンロードに失敗する | URLのバージョンやファイル名の入力ミス | [リリースページ](https://github.com/hakoniwalab/hakoniwa-unity-drone/releases/tag/v3.1.2)を開いて、ファイル名を確認する |

## 6. この手順書の確認状況

- 確認済み: APKのURLが有効で、ファイル名が model1.apk、サイズが77,499,141バイトであること（2026年12月13日時点）
- 公式ドキュメントと照合: 開発者モードの有効化、MQDHへのドラッグアンドドロップ、Unknown Sourcesからの起動
- 実機で確認済み: Quest 3 単体でAPKをダウンロードして実行し、ドローンを飛ばせること（作成者による確認、2026年12月13日）
- 未確認: 手順Bの具体的な操作と各画面の記録、起動直後の画面とアプリ名、リリースページのアセット一覧（読み込み制限により確認できず）

実機で条件を試したら、起動直後の画面とアプリ名をここに追記してください。

## 7. 参考資料

- [Meta: デバイスの設定（開発者チーム、認証、開発者モード）](https://developers.meta.com/vr/documentation/native/android/mobile-device-setup/)
- [Meta: デバイスでアプリをテストする（必要なもの、ケーブル）](https://developers.meta.com/horizon/documentation/android-apps/enable-developer-mode)
- [Meta: MQDHでビルドをデプロイする](https://developers.meta.com/horizon/documentation/native/android/ts-mqdh-deploy-build/)
- [Meta: Unity開発向けのデバイス設定（ADBによるインストール）](https://developers.meta.com/horizon/documentation/unity/unity-req/)
- [UploadVR: VR Android File Managerが削除された記事](https://www.uploadvr.com/meta-delists-quest-app-let-you-install-apks-without-pc/)
- [hakoniwa-unity-drone リリース v3.1.2](https://github.com/hakoniwalab/hakoniwa-unity-drone/releases/tag/v3.1.2)
- [Meta: チームの作成とメンバー管理](https://developers.meta.com/vr/resources/publish-large-organizations/)
