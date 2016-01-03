## 紹介

回帰入門書で指摘したように、機械学習には大抵のところ方法が３種類ある：①回帰 ②分類 ③クラスタリング

①回帰と②は分類は既存データが存在すると前提にされている方法だから教師あり学習と呼ばれる。クラスタリングは逆に既存データがないため教師なし学習と呼ばれる。

この度、②分類方法である決定木学習を説明していく。

## 決定木

決定木は機械学習の分類方法にしてはかなりわかりやすい、効果的なテクニックだ。名前の通り、特徴ベクトルx = (x1, x2, ..., xn)を受け取って、それぞれの特徴を処理して離散結果を出す。計算は行わず、最終アイテムにたどり着く。

CTRの場合、我々の目的は一番適当な広告を出すことだ。前回の入門書で説明した通り回帰方法では（広告、ユーザ）ペアごとにCTR予測関数を計算して一番高い広告を出す。分類方法では、CTR予測の計算はしない。逆に、一番適切な広告を直接出す。図を見ながら、決定木の説明に入ってみよう。

我々は決定木のコンセプトを可視化できるように実際の決定木を見よう。その前に、上記の通りユーザ特徴ベクトルが必要だから特徴ベクトルをx = (x_1,x_2) = (性別,教育レベル）に設定しよう。

![](http://i.imgur.com/hPQvggo.png)

ご覧の通り、図さえ出せば決定木のコンセプトがわかりやすくなる。ユーザ情報を入れて条件分岐で道を選びながら上から下に進む。例えば、院卒の男性であれば囲碁の広告を出す（なぜ？）。同様に高卒の女性には化粧の広告を出す。この例を考えるだけで決定木はなぜ速度が速いかがすぐわかる。（数学的に言えば、特徴がn個あるとしたらlog(n)の条件分岐で結果に着くからだ。）速度と簡単さの面では、決定木はCTRが高い広告を出す方法としてぴったりだ。Facebook等Silicon Valleyでよく使われて、CTRを最適化するには最も使われている方法だと言っても誇張ではない。Sparkの決定木ページにこの褒め言葉がある：

*決定木は解釈、カテゴリ機能の処理、多層クラス分類設定が容易で、機能のスケーリングを必要とせず、非線形性および機能の相互作用を捉えることができるため、広く使われています。ランダム森のような木構成アルゴリズムは分類および回帰タスクのために最高のパフォーマンスを持ちます。*

それでは、どうやって決定木を立てるのか？

我々の目的は決定木の速度を最適化することだ。つまり、木の根から葉までの距離を最小化したい。このコンセプトを明らかにしたいので、下記の決定木を見て上記の決定木との違いを分析してみよう。

![](http://i.imgur.com/ocBcJGJ.png)

この決定木は上の決定木と違うように見える。でも、結果に関しては全く同じ。どんなユーザ特徴が入っても同じ結果を出す。例えば、（男,院卒）の結果は上の木でも下の木でも囲碁になり、（女,高卒）は上の木でも下の木でも化粧になる。ただ、結果と関係ない違いがある：速度。上の決定木だと、（女,院卒）は結果に着くには２本の枝が必要。逆に下の決定だと、１本で十分。速度に関して、下の決定木がいい。

それでは、最も速度の速い木を作りたい。簡単な方法がある：条件分岐の順を選んでいる際、上から下に進むにつれて段階ごとに最も情報が入っている条件分岐を選ぶ。上の木を考えてみると、ノード順の選択肢が二つある：性別->教育、あるいは教育->性別。男女分けはあまり情報が入っていない：結果のセットが２個しかなくて、普段は男も女も50%だからこれらのセットは均質性が高い。逆に、教育レベルでは情報がもっと入っている。結果のセットが３つあって、不均質性が高い。高卒は30%、大卒は60%、院卒は10%は現実的な推定だ。このため、高卒と院卒の場合はもっと早く結果に着いて（なぜ？）、葉までの距離が最小化される。

このロジックだけで良いアルゴリズムが作りだされたので、数学のテクニックを使って簡単に決定木を作ることができる。

### 数学的説明

上記のアルゴリズムを動かせるには、情報量を測る関数が必要。こう言った関数は二つあるけど、一番広く使われるのはentropy関数だ：

![](http://i.imgur.com/VIbXbN8.png)

決定木の場合は、entropy関数は条件分岐後のセットの不均質性を測る。（つまり、entropy関数は情報量の少なさ、あるいは情報の不確定性を代表している。）例えば、公平なコインを投げてentropyを測ってみよう。結果セットが二つある：表と裏。それぞれのセットが起きる確率が50%になっているから、

![](http://i.imgur.com/vnuQKzx.png)

逆に不公平なコインを投げてみよう。表が起こる確率を90%、裏が起こる確率を10%に設定しよう：

![](http://i.imgur.com/EScGO9G.png)

ご覧の通り、不公平なコインの方がentropyが低い。即ち、不均質性が高くて情報量が大きい。

決定木を作る際には、我々の目的は、ノードを埋める時情報量が最大化されるように条件分岐を選ぶ。つまり、**entropy関数を最小化したい**。

entropy関数に加えて情報量を測る関数としてGini不純性関数もある：

![](http://i.imgur.com/EIAKYf9.png)

### Sparkによる実装

```
import org.apache.spark.mllib.tree.RandomForest
import org.apache.spark.mllib.tree.model.RandomForestModel
import org.apache.spark.mllib.util.MLUtils

// user_click_data.txtのデータを取り込む。
val data = MLUtils.loadLibSVMFile(sc, "user_click_data.txt")
// データを学習（トレーニング）用とテスト用のセットに分ける。
val splits = data.randomSplit(Array(0.7, 0.3))
val (trainingData, testData) = (splits(0), splits(1))

// 決定木モデルを学習する。
val numClasses = 10 // クラス数（この場合、選べる広告数ってこと）
val categoricalFeaturesInfo = Map[Int, Int]()　// 空であることはそれぞれの特徴が継続的であることを指す。
val impurity = "entropy" // 情報量を測る関数をentropyにする
val maxDepth = 2 // ノード数上限
val maxBins = 6 // 葉上限

val model = DecisionTree.trainClassifier(trainingData, numClasses, categoricalFeaturesInfo,
  impurity, maxDepth, maxBins)

// テスト用データを使ってエラーを計算する。
val labelAndPreds = testData.map { point =>
  val prediction = model.predict(point.features)
  (point.label, prediction)
}
val testErr = labelAndPreds.filter(r => r._1 != r._2).count.toDouble / testData.count()
println("Test Error = " + testErr)
println("Learned classification tree model:\n" + model.toDebugString)

// モデルを保存してロードする。
model.save(sc, "AdsDecisionTree")
val sameModel = DecisionTreeModel.load(sc, "AdsDecisionTree")
```

## バギング

上記のアプローチでは速度が速い決定木を作るアルゴリズムが見つかったが、このアルゴリズムには問題がある。最も速く結果に着かせるようにノードごとに最も情報が入っている分岐条件を選ぶために、回帰の場合と同じようにoverfitting（過学習）の恐れがある。すごく具体的なユーザ特徴があれば現実的でなくなる。（例えば、上の例では、院卒の人にはいつも囲碁の広告が出される。これは院卒のセットがかなり小さいからだ。このような状況を避けたい。）overfittingがないように、バギングというテクニックを使う。

バギングでは、木は一本に限らず、たくさんの木が生み出されるようにして分散を低める。ただ、学習用データが一緒であれば木を作るアルゴリズムが一緒なので違うデータを使わないといけない。復元抽出を使えばこれができる。データがn個あり、木をd本作りたいとしよう。元々のデータからn回復元抽出をして、違うデータセットを作る。（元々のデータも抽出後のデータもn個ある。この２つのセットはなんで違う？）これができたら、いつものアルゴリズムで決定木を立てる。これをd回行えばd本の違う木が立てられる。このような決定木の集合が「森」と呼ばれる。

以前の例を使ってバギングの実装を見てみよう。

![](http://i.imgur.com/LxOMkPT.png)

この例では、復元抽出は３回行って、木を３本立てた。ご覧の通り、木②と③のようにノード構造が違ったりすることもあるし、木①と②のように違わないこともある。データ自体が違うので、いろいろな構造と結果ができる。

それでは、ユーザ情報が入ってどうやって結果を選ぶ？（男、大卒）を特徴にしてみよう。決定木①の結果はサッカー、決定木②は漫画、決定木③もサッカー。決定木がいっぱいあって結果がそれぞれの場合は、採決を行うしかない。この場合は、サッカーは２票、漫画は１票だから、サッカーが勝つ。

## ランダム森

ランダム森はバギングと同様に決定木の集合（つまり、森）を作る方法。バギングでは復元抽出を使って森を作ることに対して、ランダム森方法では、特徴のランダムな部分集合を選んでノード数がより小さな決定木の集合を作る。

上の例の特徴を１個増やして、x = (x1, x2, x3) =（性別、教育レベル、職業）に設定しよう。この特徴セットから部分集合を取ることで新しい決定木を立てられる。例えば、（教育レベル、職業）の部分集合を取れば以下のような木が生み出される。

![](http://i.imgur.com/wfXf3cK.png)

森を作りたいので１個だけの部分集合は足りない。（教育レベル、職業）、（性別、教育レベル）、（性別、職業）の３つの部分集合を取って森を生み出してみよう。（実際のランダム森ではそれぞれの部分集合がランダムに選ばれることに留意しよう。）

![](http://i.imgur.com/MEKpArK.png)

バギングと同様に、結果に着くには採決を行う。例えば、ユーザ情報が（女、大卒、営業）であれば、決定木①の場合はサッカー、決定木②はドラマ、決定木③もドラマ。サッカーは１票でドラマは２票だから、ドラマを選ぶ。

名前通り、ランダム森方法ではランダムに部分集合を選んで森を作り出す。ランダム森方法は分散を低めるだけでなく、条件分岐の数を減らすことで速度を速める影響もある。

### Sparkによる実装

<pre>
import org.apache.spark.mllib.tree.RandomForest
import org.apache.spark.mllib.tree.model.RandomForestModel
import org.apache.spark.mllib.util.MLUtils

val data = MLUtils.loadLibSVMFile(sc, "user_click_data.txt")
val splits = data.randomSplit(Array(0.7, 0.3))
val (trainingData, testData) = (splits(0), splits(1))

// ランダム森モデルを学習する。
val numClasses = 10
val categoricalFeaturesInfo = Map[Int, Int]()
<b>val numTrees = 5</b> // 木を何本作るか選ぶ
<b>val featureSubsetStrategy = "auto"</b> // 特徴のランダム部分集合をアルゴリズム自体に選ばせる
val impurity = "entropy"
val maxDepth = 3
val maxBins = 18

<b>val model = RandomForest.trainClassifier(trainingData, numClasses, categoricalFeaturesInfo, numTrees, featureSubsetStrategy, impurity, maxDepth, maxBins)</b>

model.save(sc, "AdsRandomForest")
val sameModel = RandomForestModel.load(sc, "AdsRandomForest")
</pre>

ボールド体フォントは決定木の実装との違いを指す。