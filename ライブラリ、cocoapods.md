## ライブラリ、フレームワーク

ライブラリとは、よく使うプログラムをひとまとめにしたり、0から作ると大変な機能を簡単に扱えるようにしたもの。
ライブラリとフレームワークはだいたい同じ意味だが、大きめのライブラリはフレームワークと呼ばれるイメージ。

- Appleが提供しているもの
 - UIKit：ボタンやラベルなど、標準のUIパーツを提供
 - StoreKit：アプリ内の課金機能を提供
 - HealthKit：健康関連の情報にアクセスするための機能を提供
 - etc...
- Apple以外が提供しているもの
 - [AFNetworking/AFNetworking](https://github.com/AFNetworking/AFNetworking)
 - [alexdrone/ios-fontawesome](https://github.com/alexdrone/ios-fontawesome)
 - etc... [多くの開発者が無償でライブラリを公開している](http://cocoapods.wantedly.com/)


## ライブラリ管理

[cocoapods](http://cocoapods.org/)を使う。

- [生産性ガチアゲなオープンソースiOSライブラリ（終）：iOSライブラリ管理の神ツール「CocoaPods」のインストールと使い方 (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1403/08/news008.html)
- [Objective-C - CocoaPodsでPodの利用＆作成のメモ - Qiita](http://qiita.com/makoto_kw/items/edf758a67bd4c2ba5b7a)

**```pod install```したら、それ以降は```.xcodeproj```のファイルではなく、```.xcworkspace```のファイルを使うこと。**
cocoapodsでインストールしたライブラリは別プロジェクト扱いになるため、複数のプロジェクトを１つで開けるワークスペースを利用する。

ただし、cocoapodsはobjective-cで書かれたライブラリを管理するためのものなので、[swiftのプロジェクトから使う場合は、Bridging-Header.h をおいてimportする。](http://qiita.com/skatata/items/1facd024d239b9545031)

あとで書く：swfitで書かれたライブラリを管理するほうほう