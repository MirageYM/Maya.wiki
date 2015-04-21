#Spread Normal
選択した頂点やフェイスの法線を広げるプラグインです。
マニピュレーターを介して操作することが出来ます。
![](https://raw.githubusercontent.com/MirageYM/Maya/master/SpreadNormal/SpreadNormal_Fig1.jpg)
[YouTube preview](https://www.youtube.com/watch?v=wkbzJwmD6TU&hd=1) 
-----

## 対応情報
* 現在の版はWindowsでのみ、動作確認とビルドを行っています。

## 起動方法
* 使いたいMayaのバージョンのプラグインをダウンロードして、プラグインフォルダに入れてください。

リポジトリはこちら
https://github.com/MirageYM/Maya/tree/master/SpreadNormal/plugin
* コンポーネントモードで頂点またはフェイスを選択後、コマンド
`SpreadNormalCmd`
を実行して下さい。

## マニピュレータの説明
![Fig1](https://raw.githubusercontent.com/MirageYM/Maya/master/SpreadNormal/SpreadNormal_Fig2.jpg)

①法線を広げる中心を指定します

②元の法線とのブレンド率を指定します。マイナスのブレンド率の場合、法線がマニピュレータに向かって引き寄せられる様になります。

## ノードアトリビュートの説明
SharedVertexModeを切り替える事で、フェイス頂点の法線を独立して編集出来るようになります。
ただし法線のインデックスの再計算が起こるため、頂点数が多い場合、処理が遅くなります。
![Fig2](https://raw.githubusercontent.com/MirageYM/Maya/master/SpreadNormal/SpreadNormal_Fig3.jpg)


## 制限事項等
* 対応するオブジェクトは今のところ１つのみです。

## ビルド方法
premake5を使用しています。
> premake5 --mayalocation="Mayaのインストール先" --mayaversion="2016" --platform=x64 vs2012
でVisualStudioのプロジェクトファイルが生成されます。

## ライセンス
Copyright (c) 2015, yasutoshi Mori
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