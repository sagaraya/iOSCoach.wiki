## dataSource
複数のデータを扱うクラスには、dataSourceという仕組みがある。

例）
- UIPageViewControllerは複数のページを扱う
- UITableViewControllerやUICollectionViewControllerは複数のセルを扱う

複数のデータの振る舞いを管理するのがdataSource。
dataSourceは複数のメソッドをもつ。


### UIPageViewControllerを例に説明

UIPageViewControllerのdataSourceは、UIPageViewControllerDataSourceというプロトコル（メソッドの集合）に従う。

#### UIPageViewControllerDataSourceがもつメソッド
- ```pageViewController:viewControllerBeforeViewController:```
 - １つ前のページのViewControllerを返す
- ```pageViewController:viewControllerAfterViewController:```
 - １つ後のページのViewControllerを返す
- ```presentationCountForPageViewController:```
 - pageControlに表示するページ（小さい丸）の数を返す
 - pageConrolとは、小さい丸が並んでいて今どのページにいるか表すもの
- ```presentationIndexForPageViewController:```
 - pageControlで選択状態になっているページ（小さい丸）のインデックスを返す
 - インデックスとは、そのページが何番目にあるかを表す数（０からはじまる）

[UIPageViewControllerDataSource Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPageViewControllerDataSourceProtocolRef/index.html#//apple_ref/swift/intf/UIPageViewControllerDataSource)

これらのメソッドを開発者が実装することで、オリジナルのPageViewControllerがつくれる。


### サンプルコード

RootViewController.swift
```swift
// pageViewControllerのdataSource にModelControllerを指定
self.pageViewController!.dataSource = self.modelController
```

ModelController.swift
```swift
// ModelControllerはUIPageViewControllerDataSourceを使うことを指定
class ModelController: NSObject, UIPageViewControllerDataSource {

（中略）

// ModelControllerの中で、dataSourceのメソッドを実装
// pageControlに表示するpage数を指定
func presentationCountForPageViewController(pageViewController: UIPageViewController) -> Int {
    return self.pageData.count
}
```

dataSourceを指定し、dataSourceに含まれるメソッドを実装しておけば、自動的にそのメソッドが呼ばれる。
メソッドが返す値に応じて、UIPageViewControllerがアプリに表示するデータを変えてくれる。

サンプルコード全体はここにおいています。
https://github.com/sagaraya/iOSCoach/tree/master/PageBasedAppSample/PageBasedAppSample



## delegate
delegateとは、あるクラスの処理を別のクラスに委譲すること。
１つ１つのクラスには役割があるので、別のクラスに任せたほうが適切な場合は、delegateする。

例えば、あるページAを閉じた後に、閉じた後のページBの中にメッセージを表示したい場合、メッセージの表示はページBで行うべきである。
しかし、メッセージを表示するタイミング（＝ページAを閉じるタイミング）を知っているのはページAである。
そのとき、ページAはメッセージの表示をページBに委譲する。


### UICollectionViewControllerを例に説明
ユーザーがセルをタップしたかどうかを感知するのはUICollection**View**である。
しかし、タップしたときに、セル内のテキストを変えたい場合、Viewの中に処理を書くのではなく、**Controller**の中に処理を書くのが正しい。
なぜなら、一般的にViewの役割は何かを表示するのみで、プログラムによってViewを変更するのはControllerの役割だからである。

次の例では、CollectionViewがCollectionViewControllerに処理を委譲している。