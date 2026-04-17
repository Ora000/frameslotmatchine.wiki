# **猿でもわからないframeslotmatchineプラグインの使い方講座**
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

    基本料金

    cost: 1000.0
    
    デフォルトモード

    default-mode: "normal"

    effect:

      duration: 40

      change-interval: 2

      sound: "BLOCK_NOTE_BLOCK_HARP"

      win-sound: "ENTITY_PLAYER_LEVELUP"

      reel-speed: [1.5, 1.5, 1.5]

      reel-stop-ticks: [20, 30, 40]

こういうスロットを作ったとしよう(wikiの使い方不慣れで空白多いしなんか変だけど許して)

high_risk:  スロットの名前 high_riskの部分を変えれる(日本語不可)

symbols:    絵柄の部分

nether_star:ただのシンボルの名前 適当でok

material: GOLD_INGOT絵柄 これはすべて大文字じゃないとダメ

natural: true  演出とかなしで揃うかどうか(だがしかし機能しないからどうでもいい)

custom-model-data: 24 たぶん一番重要 テクスチャパックのカスタムモデルデータ

cost: 1000.0   1回転の値段(vault連携しないと反応なし)

default-mode: "normal" 通常のモード(モードは下に記載)

effect:    なんて説明したらいいんだろこれ

duration: 40  おぼえてない 確か通常時スロットが回る時間(単位はtick)

change-interval: 2   なにこれ

sound: "BLOCK_NOTE_BLOCK_HARP"   通常時に回ったときになる音

win-sound: "ENTITY_PLAYER_LEVELUP"   勝ったときになる音

reel-speed: [1.5, 1.5, 1.5]   通常時にリールが回るスピード(単位はtick)

reel-stop-ticks: [20, 30, 40]  通常時にリールが止まるとき(単位はtick)

# **2.カスタム演出設定**

      csbb3:
        description: "チャレンジ開始 水"
        chance: 25.0
        modes: [re]
        broadcast: "§6§l何か落ちている..."
        steps:
          step1:
            delay: 10
            repeat: 10
            sound: "BLOCK_NOTE_BLOCK_HARP"
            items: [empty, random, random]
          step2:
            delay: 10
            repeat: 2
            sound: "BLOCK_NOTE_BLOCK_HARP"
            items: [random, DIAMOND:5, random]
          step3:
            delay: 10
            repeat: 2
            sound: "BLOCK_NOTE_BLOCK_HARP"
            items: [DIAMOND, DIAMOND, random]
          step4:
            delay: 10
            sound: "minecraft:slot_ooatari1"
            items: [DIAMOND, DIAMOND, DIAMOND]

これは別の自分が作ったスロットから持ってきたやつ

これができたらかなり面白くなる

csbb3:   演出名 なんでもok(日本語no)

description: "チャレンジ開始 水"   演出名 なんでもok(日本語ok)

chance: 25.0  演出が出る確率  たしか小数点以下5桁くらいまで設定可能 たぶん！！！

modes: [re]   この演出が出るモード(モード(以下省略))

broadcast: "§6§l何か落ちている..."  全体チャットに表示させる文字  カラコ使用可能

**steps:   演出を設定する場所（この下から演出関係）**

step1:   演出のステップ数(この場合は1回目)

delay: 10   ステップが表示される間隔(単位はtick)

repeat: 10   ステップが表示される回数

sound: "BLOCK_NOTE_BLOCK_HARP"   ステップが表示されるときに出る音

## **ここ！！！重要！！！！**

items: [empty, random, random]  

ステップが表示されてる時に入る絵柄

アイテム名を指定してもok((例:DIAMOND:25)みたいに:25と入力するとカスタムモデルデータも設定可能)

random  ランダムに絵柄を表示する

empty  何も絵柄を表示しない

copy:0  特定の額縁の絵柄と同じにする(0or1or2が入力可能)

keep　前の絵柄と同じ

# **3.モード設定**

    modes:
      normal:
        cost-multiplier: 1.0
        prize-multiplier: 1.0
        message: "§c[ハイリスクモード]"
      
      jackpot:
        cost-multiplier: 1.0
        prize-multiplier: 100.0
        message: "§5§l[★★★ ジャックポット ★★★] 配当100倍！"

...うん、明らかに配当100倍がおかしい気がするけど気のせいだよ？気のせいだからね？

modes:　　説明不要

normal:　 モードの名前(日本語不可)

cost-multiplier: 1.0　モード中に1回転にかかる金額(倍率)

prize-multiplier: 1.0　モード中に当選時にもらえる金額(倍率)

message: "§5§l[★★★ ジャックポット ★★★] 配当100倍！"  モードに突入したときに全体表示される文字

なーんだ、簡単じゃん

そう思ったそこのお前、頭ヒルチャールになるな

変数来たら一気に複雑になるぞ

# **4.報酬設定**

    prizes:
      "NETHER_STAR-NETHER_STAR-NETHER_STAR":
        money: 100000.0
        message: "§d§l超ジャックポット！！！"
        mode-change: "jackpot"
      
      "DIAMOND-DIAMOND-DIAMOND":
        money: 50000.0
        message: "§b§lダイヤ3つ！大当たり！"
        mode-change: null

...もう何も言わないぞ。

prizes:   (ry

"NETHER_STAR-NETHER_STAR-NETHER_STAR":   絵柄設定(もちろん:25みたいにカスタムモデルデータ対応)

money: 100000.0   もらえる金額

message: "§d§l超ジャックポット！！！"  当たったときに全体に表示させる文字

mode-change: "jackpot"   当たったときに変わるモード



...さて、これで一通りの紹介は終わった...



**残念 まだ変数がある**