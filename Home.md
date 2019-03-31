



# 寝落ち資料

## アプリ一覧

| アプリ名 | リポジトリー | 説明 |
|--|--|--|
| clap-detector| | マイクから拍手を検出するアプリ |
| eye | | カメラから画像を取得してRedisに格納するアプリ|
| ir-transceiver | | 赤外線の送受信を行うアプリ|
| brain | | 寝落ちを検出するアプリ |
| neochi-app | | 寝落ちコントロール用スマホアプリ|
| cordova-plugin-ml | | neochi-app で機械学習に使うCordovaプラグイン|
| cordova-plugin-redis| | neochi-app でRedisアクセスに使うCordovaプラグイン |
| peripheral-controller | | 寝落ちや拍手の検出を受けてデバイスを操作するアプリ |
| brain-trained-model-uploader | |neochi-appから学習済みモデルを受け取るWebサーバー上で動作するアプリ |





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

