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

default-mode: "normal" 通常のモード([モードは下に記載](https://github.com/Ora000/frameslotmatchine/wiki#3%E3%83%A2%E3%83%BC%E3%83%89%E8%A8%AD%E5%AE%9A))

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

modes: [re]   この演出が出るモード([モードは以下省略](https://github.com/Ora000/frameslotmatchine/wiki#3%E3%83%A2%E3%83%BC%E3%83%89%E8%A8%AD%E5%AE%9A))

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

# **5.変数**

説明めんどいからここからちょっと雑になる sry

    variables:
      昇格チャンス: 0
      回数: 0
      チャンスタイム: -1

最初に書かないといけないやつ(high_risk:(スロットの名前)の次)

variables:　最初に設定される変数(変数名は日本語可能)

        guaranteed-results:
          # 順序が重要!厳しい条件を上に
          finish:
            condition: "回数 <= 0"
            results: [COBBLESTONE, COBBLESTONE, COBBLESTONE]
        variable-changes:
          昇格チャンス:
            operation: set
            value: 0
        spin-end-variable-changes:
          チャンスタイム:
            operation: subtract
            value: 1

これはmodeの部分

guaranteed-results:  if文みたいなやつ  もし特定の変数の文字が...なら...みたいなかんじ

finish:   名前 なんでも(日本語不可)

condition: "回数 <= 0"   ifの部分  "回数"は変数名 

results: [COBBLESTONE, COBBLESTONE, COBBLESTONE]  成功時に揃わせる絵柄(カスタムモデルデータ可能)

variable-changes:  モードに突入したときに変更する変数

set add subtractが可能だったはず

spin-end-variable-changes:   そのモードで1回転回した時に変更する変数

        variable-changes:
          回数:
            operation: subtract    # 演算方法
            value: 1
        end-player-message: "§b§l残り: ${回数} 回"
        conditional-mode-changes:
          why:
            condition: "チャンスタイム >= 0"
            mode: "why"

これはpriceの部分

variable-changes:   揃ったときに変更させる変数(variable-changes:と使い方は同じ)

end-player-message:  揃った後にプレイヤーに表示させる文字( ${回数} これで変数の数が表示可能)

conditional-mode-changes:   guaranteed-results:のオルタネイティブバージョン 使い方は同じ

mode: "why"  成功したときに変更するモード

変数の説明終わったぞ おい

# **さいごに**

ひとまず一通りのおおまかな設定はこれだけ

ただここに書かれてない設定とかがかなりあるからそれは暇なときに編集しておく

それじゃ  良きスロットライフを！

# **ちょっと深い設定**
面白いスロットを作るときにぜひ
## **1.カスタム演出**

Itemの指定の部分では

random, copy:(数値), empty, keepのほかに、sequential, symbol:(数値), offset:(数値):(数値2):randomも可能

### **randomとsequentialの違い**
random: 完全にランダム 順番とか関係なし

sequential: 順番にランダム 

randomはハズレとして、sequentialは回転中の演出として使える！

他

symbol:(数値)  : symbolの部分

offset:(数値):(数値2):random : randomの部分の(数値)の絵柄から(数値2)分前(後ろ)の絵柄にする

## **2.モード設定**
        normal-results:
          pattern1:
            weight: 10.0  # 50%
            pattern: [IRON_NUGGET:31, IRON_NUGGET:26, IRON_NUGGET:27]

normal-results: 通常時に揃う絵柄

pattern1: パターン(数字は1,2,3...)

weight: 10.0 絵柄が出る確率
pattern: 出てくる絵柄

## **3.報酬設定**
製作中...