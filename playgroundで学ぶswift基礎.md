https://github.com/sagaraya/iOSCoach/wiki/%5BWIP%5Dswiftで学ぶプログラミング基礎 とあわせて御覧ください。

playgroundに以下のコードをコピペしてください。
上から読んでいってください。
途中に課題があるので、実際にプログラミングしてみてください。

```swift
// # コメント
// プログラムとは関係ないコメントを書くことができます。
// 一行コメントと
/*
複数行コメント
の2種類があります。
*/


// # 変数
// var 変数名: 型名 = 値
// 型名は省略可能。
// ただし、プログラミングのコツとして変数の型は常に意識した方がよいので、省略しないこと。
var number1: Int = 3 //Intは整数型（integerのInt）
var number2 = 4

// ## 練習課題
// 整数型のyearという変数を宣言し、2015という値を代入してください。

// # 定数
// let 定数名: 型名 = 値
// 変数と同様に型名は省略可能だが、練習のため省略しないこと。
let number3: Int = 100


// ## 練習課題
// 整数型のmonthという定数を宣言し、1という値を代入してください。

// ------------------------------------

// # データ型１
// ## 数値（整数以外）

// ### 小数
// 大きくfloatとdoubleの2種類があります。
// 違いは結構難しいので割愛します。2種類あるということを覚えといて下さい。
let floatValue: Float = 10.0
let doubleValue: Double = 111.0

// 数値の演算
println(floatValue + 20.5) //足し算
println(floatValue - 20.5) //引き算
println(3 * floatValue)    //掛け算
println(3 / floatValue)    //割り算
println(floatValue % 3)    //割ったときの余り

// #### 練習課題
// 1. Float型のheightという定数を宣言し、身長（適当でいいので）を代入してください。
// 2. Float型のweightという定数を宣言し、体重（適当でいいので）を代入してください。
// 3. BMIという定数を宣言し、体重 / 身長の2乗 という式の計算結果を代入してください。(BMIの型は自分で考えてみてください）

// ## 文字列
let name: String = "shigeta"
println(name + " keisei")

// ### 練習課題
// 1. String型の変数を宣言し、自分の苗字を代入してください。
// 2. String型の変数を宣言し、自分の名前を代入してください。
// 3. 1,2で宣言した変数を使ってコンソールに「I am keisei shigeta」のような文章を表示してください。

// ## 真偽値
// 真か偽のどちらかを表します。後述のif文でよく使います。
let isHoliday: Bool = false
let isWeekday: Bool = true


// ------------------------------------

// ## 配列
// 各要素が文字列型の配列を変数として宣言
var array: [String]

// 各要素が文字列型の配列を変数として宣言し、空の配列を代入
var array2: [String] = []
var array3 = [String]() //別の書き方

// 各要素が文字列型の配列を変数として宣言し、同時に初期化（値を代入）
var months: [String] = ["January", "February", "March"]
println(months[0]) //コンソールにJanuaryを出力
println(months.count) //配列の要素数を出力

months.append("April") //配列の最後にAprilを追加
println(months.count) //配列の要素数を出力

months += ["May", "June"] //months = months + ["May", "June"]と同義
println(months.count)


// ### 練習課題
// 1. 各要素が整数型の配列numbersを変数として宣言してください。
// 2. 1で宣言した配列に、1, 10, 100, 1000を代入してください。
// 3. 2の配列から、10, 1000をとりだしコンソールに出力してください。
// 4. 2の配列の先頭に0, 最後に10000, 1000000を追加してください。
// 4. 配列の要素数をcount of array is ?? のような文でコンソールに出力してください


// ## 辞書
// 配列と違って、順番はコントロールできない
var stocks: [String:Int] = ["orange":3, "apple":10]
println(stocks["orange"])
println(stocks.keys.first)
println(stocks.values.first)

// ### 練習課題
// 1. appleの値を10から15に書き換えてください
// 2. appleの値をコンソールに出力してください
// 3. stocksの要素数をコンソールに出力してください

// ------------------------------------

// # 制御構文
// ## if文
if (isHoliday) {
    println("holiday!");
} else if (isWeekday) {
    println("weekday...");
} else {
    println("??");
}

/*
### 練習課題
0~100の値を取る変数scoreに応じて、rankをコンソールに出力してください。
80以上ならA, 70以上ならB, 60以上ならC, それ以下ならDとします。
scoreの比較は、score >= 80 のような形でできます。
*/



// ## for文
for month:String in months {
    println(month)
}

for (name:String, count:Int) in stocks {
    //String(count)でIntからStringに型を変換している
    println(name + " : " + String(count))
}

/*
### 練習課題
配列numbersに入ってる要素をfor文で１つずつとりだし、numbersの合計を計算してください
（まずはじめに、合計を保存しておく変数を定義します）
*/

// ------------------------------------

// # 関数
// func 関数名(引数名1: 引数の型, 引数名2: 引数の型) -> 返り値の型
func createMessage(firstName: String, lastName: String) -> String {
    // return 返り値
    return "I am \(firstName) \(lastName)"
}
createMessage("keisei", "shigeta")

// これまで出てきた、println()やappend()も関数です。
// ()をつけて呼び出すものは全て関数です。

/*
### 練習課題
if文の課題を改良します。
scoreを引数にとってrankを返す関数をつくってください。
そして、引数を変えて何回か関数を呼び出してみてください。
*/

// ------------------------------------

// # class
class Person {
    //プロパティ（クラスが持つ変数）
    var firstName: String
    var lastName: String

    //イニシャライザ（インスタンスを生成するときに呼ばれる関数）
    init(firstName: String, lastName: String) {
        self.firstName = firstName
        self.lastName = lastName
    }

    //メソッド（クラスが持つ関数）
    func fullName() -> String {
        return self.firstName + " " + self.lastName
    }
}

// インスタンスの生成
var personA = Person(firstName: "keisei", lastName: "shigeta")
personA.fullName()

class FootballPlayer: Person {
    var positionName: String?

    override init(firstName: String, lastName: String) {
        super.init(firstName: firstName, lastName: lastName)
    }

    func printInfo() -> () {
        println("name : " + super.fullName())
        if (positionName != nil) {
            println("position : " + self.positionName!)
        }
    }
}

var playerB = FootballPlayer(firstName: "keisuke", lastName: "honda")
playerB.positionName = "FW"
playerB.printInfo()


/*
## 課題
Personクラスを継承して、新しくクラスをつくってください。
新しいクラスには、最低１つずつ新しいプロパティとメソッドを定義してください。
作成したクラスのインスタンスを生成し、プロパティにアクセスしたりメソッドを呼び出したりしてください。
*/


// ------------------------------------


// # プログラムによるViewの作成
// 目標：既存クラスの使い方を理解する
import UIKit

var view:UIView = UIView()
var frame:CGRect = CGRectMake(0, 0, 400, 400) //x, y, width, height

var bgcolor:UIColor = UIColor.lightGrayColor()
view.backgroundColor = bgcolor
view.frame = frame

//red view
var redViewFrame: CGRect = CGRectMake(33, 30 , 60, 60)
var redView: UIView = UIView(frame: redViewFrame)
var redColor: UIColor = UIColor.redColor()
redView.backgroundColor = redColor
view.addSubview(redView)

//blue view
var blueViewFrame: CGRect = CGRectMake(120, 30 , 60, 60)
var blueView: UIView = UIView(frame: blueViewFrame)
var blueColor: UIColor = UIColor.blueColor()
blueView.backgroundColor = blueColor
view.addSubview(blueView)

//label
var label:UILabel = UILabel()
label.text = "hello world"
label.font = UIFont.systemFontOfSize(21)
label.textColor = UIColor.whiteColor()
label.sizeToFit()
view.addSubview(label)


/*
## 課題
1. 各viewのx,y座標や幅、高さを変えて、結果を確認してみてください。
2. redViewの下に黄色のViewを追加してください。
3. red view追加の処理を関数化して、関数を呼び出すだけで、赤いViewを複数表示してください。
*/


//--------------------------------------

// # 既存クラスを継承して、オリジナルのクラスをつくる

/*
## 課題
アプリのアイコンとその下にあるラベルをイメージした、AppIconViewクラスを作成してください。
- UIViewクラスを継承してください。
- イニシャライザ
 - アイコンの色とラベルに表示する文字列を引数として受け取って、プロパティに代入する
- プロパティ
 - let viewFrame：view全体のframe (0, 0, 80, 100)とする
 - let iconFrame：iconのframe (10, 10, 60, 60)とする
 - let labelFrame：labelのframe (10, 75, 60, 20)とする
 - var iconColor：アイコンの色
 - var labelText：ラベルに表示する文字列
- メソッド
 - createView：アプリアイコンをイメージしたViewを生成する。返り値はなし。
 - createIconView：iconViewを生成して、返す
 - createLabel：labelを生成して、返す

クラスを作成したら、次のようにviewを生成してください。
var appIconView:AppIconView = AppIconView()
appIconView.createView(color: UIColor.purpleColor(), labelText: "purple")

完成図：http://i.gyazo.com/0a7c68859cb84cda7da7b7c1fec61011.png
*/


// ### ヒント
// 角丸を実現するコード
blueView.layer.cornerRadius = 10
blueView.clipsToBounds = true

// UIViewを継承する場合、イニシャライザは３つ必要
/*
    required init(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    override init(frame: CGRect) {
        super.init(frame: viewFrame)
    }

    override init() {
        super.init()
    }
*/

```

## 参考
- [Swift日本語チュートリアル ~ 前編（Apple公式ドキュメントSwift Tour±α） - こんにゃくマガジン](http://xavier.hateblo.jp/entry/2014/06/12/223346)
- [超初心者向けSwift解説、勉強会レポート【スライド付】 | 株式会社LIG](http://liginc.co.jp/web/programming/129504)