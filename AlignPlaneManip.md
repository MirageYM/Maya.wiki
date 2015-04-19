# AlignPlaneManip
選択した頂点やフェイスを平面上に投影するプラグインです。
マニピュレーターを介して操作することが出来ます。
![](https://raw.githubusercontent.com/MirageYM/Maya/master/AlignPlaneManip/AlignPlaneManip1.jpg)
[YouTube preview](https://www.youtube.com/watch?v=e6WFADfKEuQ&hd=1) 
-----

## 対応情報
* 現在の版はWindowsでのみ、動作確認とビルドを行っています。

## 起動方法
* 使いたいMayaのバージョンのプラグインをダウンロードして、プラグインフォルダに入れてください。
https://github.com/MirageYM/Maya/tree/master/AlignPlaneManip/plugin
* コンポーネントモードで頂点またはフェイスを選択後、コマンド
> AlignPlaneCmd;
を実行して下さい。

## マニピュレータの説明
![Fig1](https://raw.githubusercontent.com/MirageYM/Maya/master/AlignPlaneManip/AlignPlaneManip2.jpg)
１．投影したい平面が半透明の平面として描画されます
２．平面の位置を指定します
３．投影したい向きを指定します
４．投影面までのスケールを指定します。

## 制限事項等
* 現在のバージョンではViewport2.0ではマニピュレーターが正しく描画されません。レガシービューポートを使用して下さい。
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

The views and conclusions contained in the software and documentation are those
of the authors and should not be interpreted as representing official policies,
either expressed or implied, of the FreeBSD Project.