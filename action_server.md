## Overview
action_serverには、アクションサーバーノードが収納されています。以下に各アクションサーバーの仕様を記します。

## approach_person
approach_personは、人の近くまで移動するためのアクションサーバーです。


|種類|型|名前|
|:-:|:-:|:-:|
|goal|string|data|
|result|bool|data|
|feedback|string|data|

## enter_the_room
enter_the_roomは、ドアオープンスタート処理を纏めたアクションサーバーです。ドアオープンスタートとは、ドアが開いたことを検出した後、入場して競技を開始する競技開始方法の一種です。<br>ここで行っている大まかな処理は以下の通りです。
- ドアが開いたか検出する
- ドアが開いたら前進する

前進する距離は、開く前のドアとの距離＋goalで送られてきた距離となっています。

アクションメッセージの仕様は以下の通りです。

|種類|型|名前|
|:-:|:-:|:-:|
|goal|float32|data|
|result|bool|data|
|feedback|string|data|

## localize_object