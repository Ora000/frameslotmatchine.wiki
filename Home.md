[text](url)## **猿でもわからないframeslotmatchineプラグインの使い方講座**
**注意:この使い方講座にあるプラグインは非公開です 欲しいなら上げません**

たぶんここ見に来た人はこういう風に思ったはず

**むずい。**


いや、わかる。分かるよ？自分でもスロット作ってる時にだるいしなんなら使い方忘れたことあるよ？

だけど欲しい部分追加したらこうなっちゃったんだよ   ゆるして

まあいいや とりあえず使い方

# **1.基本設定**

ハイリスクハイリターンテンプレート（例）

high_risk:

    symbols:

      nether_star:

        material: NETHER_STAR

        natural: false

      diamond:

        material: DIAMOND

        natural: false

      emerald:

        material: EMERALD

        natural: true

      gold_ingot:

        material: GOLD_INGOT

        natural: true

        custom-model-data: 24

こういうスロットを作ったとしよう(wikiの使い方不慣れで空白多いしなんか変だけど許して

high_risk:  スロットの名前 high_riskの部分を変えれる(日本語不可)

symbols:    絵柄の部分

nether_star:ただのシンボルの名前 適当でok

material: GOLD_INGOT絵柄 これはすべて大文字じゃないとダメ

natural: true  演出とかなしで揃うかどうか(だがしかし機能しないからどうでもいい)

custom-model-data: 24 たぶん一番重要 テクスチャパックのカスタムモデルデータ