# CircularizeVtx
選択した頂点やフェイスを円形に再配置するプラグインです。
マニピュレーターを介して操作することが出来ます。
![](https://github.com/MirageYM/Maya/blob/master/CircularizeVtx_1.jpg)
-----

## 対応情報
* 現在の版はWindowsでのみ、動作確認を行っています。

## ダウンロード、開発リポジトリ
* リリースダウンロード
https://github.com/MirageYM/Maya/releases

* 開発ツリー
https://github.com/MirageYM/Maya/tree/master/CircularizeVtx


## インストール方法
* `CircularizeVtxCmd.py` `CircularizeVtxPM.py` 
をプラグインフォルダに入れてください。
* scriptsフォルダ内の`AECircularizeVtxNodeTemplate.mel`
をスクリプトフォルダに入れてください。

## 起動方法
* プラグインマネージャーから `CircularizeVtxCmd.py` をロードしてください。

またはMELコマンド

`loadPlugin( "CircularizeVtxCmd" )`

を実行することでもロードできます。

* コンポーネントモードで頂点、エッジ、またはフェイスを選択後、コマンド
`CircularizeVtxCmd`
を実行して下さい。

## コマンド引数
* `-t -target` 文字列

対象コンポーネントを指定出来ます。 -t "sphere.f[0] shpere.f[10:15]" の様に使用します

* `-p -pivot` ベクトル要素1 ベクトル要素2 ベクトル要素3

ピボット位置を指定出来ます

* `-n -normal` ベクトル要素1 ベクトル要素2 ベクトル要素3

円の法線方向を指定出来ます

* `-r -radius` 半径

円の半径を指定できます

## ライセンス
Copyright (c) 2016, yasutoshi Mori
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.