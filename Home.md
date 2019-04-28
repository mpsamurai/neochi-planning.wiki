



# Neochi Solver資料

## Neochi Solverを構成するアプリ一覧

| アプリ名 | 説明 |
|--|--|
| [clap-detector](https://github.com/mpsamurai/clap-detector/)| ラズパイ上で動作する、マイクから音声を取得して拍手を検出するアプリ。Pythonでの作成を予定。|
| [eye](https://github.com/mpsamurai/eye/)| ラズパイ上で動作する、カメラから画像を取得してRedisに格納するアプリ。Pythonでの作成を予定。|
| [ir-sender](https://github.com/mpsamurai/ir-sender/)|ラズパイ上で動作する、赤外線の送信を行うアプリ。学習した赤外線リモコンの信号を発信したりする。Pythonでの作成を予定。|
| [ir-receiver](https://github.com/mpsamurai/ir-receiver/)|ラズパイ上で動作する、赤外線の受信を行うアプリ。赤外線リモコンの信号を学習したりする。Pythonでの作成を予定。|
| [brain](https://github.com/mpsamurai/brain/)|ラズパイ上で動作する、eyeからの画像と、neochi-appが生成した学習済みモデルで、リアルタイムで寝落ちを検出するアプリ。neochi-appに対して、機械学習をするための学習アルゴリズムの提供も行う。Pythonでの作成を予定。|
| [kinesis](https://github.com/mpsamurai/kinesis/)|ラズパイ上で動作する、寝落ちや拍手の検出を受けてデバイスを操作するアプリ。brainやclap-detectorの検出結果を受けて、ir-transceiverに信号発信させる。Pythonでの作成を予定。|
| [brain-trained-model-uploader](https://github.com/mpsamurai/brain-trained-model-uploader/) |ラズパイ上のWebサーバー上で動作する、neochi-appから機械学習の学習済みモデルを受け取るWebアプリ。Pythonでの作成を予定。|
| [neochi-app](https://github.com/mpsamurai/neochi-app/)|スマホ上で動作する、Neochi Solverコントロール用アプリ。eyeからの画像を表示したり、brainからの学習アルゴリズムを用いてeyeからの画像をもとに寝落ち検出のための機械学習をしたり、ir-transceiverと連携して赤外線リモコンの信号を学習したりする。Ionicでの作成を予定。|
| [cordova-plugin-ml](https://github.com/mpsamurai/cordova-plugin-ml/)|スマホ上で動作する、neochi-appでの機械学習に使うCordovaプラグイン。Swift、Javaでの作成を予定。|
| [cordova-plugin-redis](https://github.com/mpsamurai/cordova-plugin-redis/)|スマホ上で動作する、neochi-appでのRedisアクセスに使うCordovaプラグイン。Swift、Javaでの作成を予定。|
| [neochi-core](https://github.com/mpsamurai/neochi-core)|共通モジュール|
| [neochi-docker-dev-base](https://github.com/mpsamurai/neochi-docker-dev-base)|開発用Dockerイメージ|


## 開発に役立つ情報

* [The Little Redis Book 日本語訳](https://github.com/craftgear/the-little-redis-book)


## ----以下作成中----


## Redisデータ


| キー | フィールド | データ構造|値|備考|
|--|--|--|--|--|
| captured-images |  | リスト | (画像のバイト列) | カメラから取得した画像 |
| clap-detection | state | ハッシュ | 別途記載 | |
| ir-receiving | state | ハッシュ | 別途記載 | |
| sleep-detection | lying-possibility | ハッシュ | 0～1 | |
| sleep-detection | is-moving | ハッシュ | 0, 1 | |
| sleep-detection | sleeping-possibility | ハッシュ | 0～1 | |
| sleep-detection | is-sleeping | ハッシュ | 0, 1 | |
| trained-model-receiving | state | ハッシュ | 別途記載 | |
| trained-model-receiving | last-receiving-time | ハッシュ | (時刻) | |
| ir-sending | state | ハッシュ | 別途記載 | |




## プロセス間通信の仕組み

Redisのpub/subを用いて行う。メッセージにはjsonを使う。

参考
https://thomasboyt.github.io/2012/09/26/interprocess-redis.html


## 赤外線受信

### ir-receiving state の値

| state | 備考|
|--|--|
|booting|起動中|
|ready|受信開始待ち|
|receiving|受信中。信号が来ているとは限らない。信号受付状態。|
|received|受信完了。保存する信号を持っている状態。|
|(saving)|receivedの信号の保存中。実装を楽にするためstateの値としては用意しない|
|(discarding)|receivedの信号の破棄中。実装を楽にするためstateの値としては用意しない|
|dead|回復不能なエラー状態|

### Redis pub/sub チャネル
```
ir-receiving
```

### Redis pub/sub メッセージフォーマット

``` json
{
    "message": "started_receiving",
    "parameter": null
}
```

### Redis pub/sub メッセージ

以下の理由でstateの始まりと終わりのタイミングでメッセージを発する。
そこでわかりやすくメッセージは「started_<state名>」「stopped_<state名>」を基本とする。
あるstateの終わりは別のstateの始まりなのでstartedかstoppedの一方によせることもできるはずだが、startedとstoppedを使い分けた方がメッセージの意味がつかみやすい名前にできると感じたのでそのようにした。

* メッセージを介した命令を受け付けたことや、赤外線受信でのイベント発生を知らせるためにstateが始まるタイミングでメッセージを発する必要がある。
* stateの変化を知らせるためにstateが終わるタイミングでメッセージを発する必要がある。

#### ir-transceiverからのメッセージ

| message | parameter | 備考 |
|--|--|--|
|(started_booting)|null|省略しても問題なさそう|
|(stopped_booting)|null|省略しても問題なさそう|
|(stopped_booting_error)|(エラーメッセージ)|エラーによる起動停止。deadのstateへ。省略しても問題なさそう|
|started_receiving|(何度目の受信か?1～)|start_receibingのメッセージを受けての開始|
|stopped_receiving_no_signal|null|受信開始から一定時間信号がないままだった。タイムアウト。|
|stopped_receiving_invalid_signal|null|不正な信号|
|stopped_receiving_valid_signal|null|信号の受信完了|
|stopped_receiving_stop_message|null|stop_receivingのメッセージを受けての終了|
|stopped_receiving_more_signal|null|同じ信号の再受信を求めての終了。再度receivingのstateへ。|
|(started_received)|null|省略しても問題なさそう|
|(stopped_received_discard_message)|null|省略しても問題なさそう|
|(stopped_received_save_message)|null|省略しても問題なさそう|
|(started_saving)|null|省略しても問題なさそう|
|stopped_saving|null||
|stopped_saving_error|(エラーメッセージ)||
|(started_discarding)|null|省略しても問題なさそう|
|stopped_discarding|null||
|stopped_discarding_error|(エラーメッセージ)||

#### neochi-appからのメッセージ

| message | parameter | 備考 |
|--|--|--|
|start_receiving|null|受信開始の命令|
|stop_receiving|null|受信終了の命令。受信を中止するときに使う。|
|save|(表示名)|信号の保存|
|discard|null|信号の破棄|




## 拍手検出

### clap-detection state の値

| state | 備考|
|--|--|
|booting|起動中|
|ready|検出中|
|dead|回復不能なエラー状態|



### Redis pub/sub チャネル
```
ir-receiving
```

### Redis pub/sub メッセージフォーマット

``` json
{
    "message": "detected",
    "parameter": "2017-02-01T03:15:45.000Z"
}
```

### Redis pub/sub メッセージ

#### clap-detectorからのメッセージ

| message | parameter | 備考 |
|--|--|--|
|detected|(検出時刻)||






## ir-transceiver概要

* 信号を入力してから一定時間入力がなければそこまでを入力として保存の対象にする

## neochi-app概要

* 赤外線受信画面では、はじめに ir-receiving state を確認する。deadならあきらめ。他の場合はreadyを待つ。その後、ユーザーからの記録開始ボタン押下を受けて、赤外線信号をユーザーに入力してもらい、表示名を入力してもらい、保存。



## メモ
* clap-detection, trained-model-receiving についてもpub-subで行うならば clap-detection last-detection-time と trained-model-receiving last-receiving-time は不要なように見える例えばclap-detection の方を書いてみたがどうだろうか？
* 各赤外線信号のID, アプリ上での表示名, 赤外線信号ファイルのファイルパスもRedisで持ったほうが良さそう
* 信号セットのID, アプリ上での表示名, 信号セットの内容(赤外線信号のIDとスリープ時間のリスト)もRedisで持ったほうが良さそう
* 寝た、拍手した、に割り当てる信号セットのIDもRedisで持ったほうが良さそう

