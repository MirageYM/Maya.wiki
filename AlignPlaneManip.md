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
Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.