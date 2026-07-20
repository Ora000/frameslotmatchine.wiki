# **猿でもわからないframeslotmatchineプラグインの使い方講座**
**注意:この使い方講座にあるプラグインは非公開です 欲しいなら上げません**

たぶんここ見に来た人はこういう風に思ったはず

**むずい。**


いや、わかる。分かるよ？自分でもスロット作ってる時にだるいしなんなら使い方忘れたことあるよ？

だけど欲しい部分追加したらこうなっちゃったんだよ   ゆるして

まあいいや とりあえず使い方(from AI)

## 1. 自分用（プレイヤー向け）

### スロットの使い方

1. スロット横の椅子に座る（Gsit連携）
2. レバー右クリック → 料金が引かれて回転開始
3. 絵柄が揃ったら賞金が入る
4. ボタン演出が出たら表示されているアイテム入り額縁をクリック

### 看板の見方

| 行 | 内容 |
|---|---|
| 1行目 | `大当: N` — 大当たりの累計回数（大当たり中は赤↔黄色で点滅） |
| 2行目 | `★★★V★★★` — 当選直後 / `継続:N` — 大当たり継続中 / `前回:N` — 前回の継続数 |
| 3行目 | `スタート: N` — 大当たり後から回した回数 |

---

## 2. 開発者向け — テンプレート設定

テンプレートは `config.yml` の `templates:` 以下に書く。
スロット作成時に `/vframeslot create` → テンプレート名を指定して使う。

> **v2.0.0の変更点**: プラグイン名を `FrameSlotMatchinePlugin` から **`VFrameSlotPlugin`** に変更。
> メインコマンドも `/frameslot` から **`/vframeslot`** に変更した（`/frameslot` `/fs` `/slot` `/vfs` は引き続きエイリアスとして使用可能）。
> 通常の3リール1列に加えて、**液晶リール(vリール)** を並行して持てるようになった。液晶リールは通常リールとは独立した額縁グループで、通常のリールと同時に回転する。

```yaml
templates:
  テンプレート名:
    display-name: "&6スロット名"   # 看板2行目などに表示
    cost: 100.0                    # 1回のベット額（Vault経由）
    default-mode: "normal"         # 起動時のモード名
    prevent-match-in-normal: false # trueにするとnormalモードで揃い防止（後述のprevent-matchより古い設定）
    stock-multiplier: 10           # ストック放出時の倍率

    # prizesとvprizesの当選が重複してよいかどうか（後述）
    prize-overlap: true
    prize-overlap-priority: normal

    symbols: ...
    random-display-symbols: ...
    symbol-groups: ...
    vsymbols: ...                  # ← 追加：液晶リール専用の絵柄
    vrandom-display-symbols: ...   # ← 追加：液晶リール回転中の表示絵柄
    variables: ...
    effect: ...
    custom-effects: ...
    modes: ...
    prizes: ...
    vprizes: ...                   # ← 追加：液晶リール専用の報酬
    sign: ...
```

---

### symbols

スロットの結果として使われる絵柄の定義。

```yaml
symbols:
  キー名:           # 任意の識別名
    material: DIAMOND          # マテリアル名（大文字）
    natural: true              # true=通常抽選で出る / false=カスタム演出専用
    weight: 1.0                # 出現重み（大きいほど出やすい、デフォルト1.0）
    custom-model-data: 0       # カスタムモデルデータ（省略可、デフォルト0）
    reel-positions: [0, 1]     # 出現可能なリール番号（0始まり、省略で全リール可）
```

**reel-positions の例:**

```yaml
symbols:
  left_only:
    material: DIAMOND
    reel-positions: [0]        # 左リールのみに出現
  center_only:
    material: GOLD_INGOT
    reel-positions: [1]        # 中央リールのみ
  right_two:
    material: IRON_INGOT
    reel-positions: [1, 2]     # 中央・右リールのみ
  any:
    material: COAL
                               # reel-positions省略 → 全リールに出現
```

---

### random-display-symbols

回転中に表示される絵柄（results判定には使われない）。省略するとsymbolsを使う。

```yaml
random-display-symbols:
  キー名:
    material: IRON_NUGGET
    custom-model-data: 8
    weight: 1.0
```

回転中の表示は `reel-positions` の影響を受けない（常に全リールで使われる）。

---

### symbol-groups

カスタム演出の `group:` / `group-seq:` で使うグループ定義。

```yaml
symbol-groups:
  グループ名:
    - DIAMOND
    - GOLD_INGOT
    - IRON_NUGGET:16    # カスタムモデルデータ付きはMATERIAL:CMD形式
```

---

### vsymbols・vrandom-display-symbols （★液晶リール専用・追加）

液晶リール(vリール)は通常リールとは別の額縁グループとして独立している。
書式は `symbols` / `random-display-symbols` と全く同じで、キー名の頭に `v` が付くだけ。

```yaml
vsymbols:
  v_star:
    material: NETHER_STAR
    weight: 1.0
  v_apple:
    material: APPLE
    weight: 5.0
  v_gold:
    material: GOLD_INGOT
    weight: 8.0

# 液晶リールの回転中に流れる絵柄（省略するとvsymbolsを使う）
vrandom-display-symbols:
  v_star:  { material: NETHER_STAR, weight: 1.0 }
  v_apple: { material: APPLE,       weight: 5.0 }
  v_gold:  { material: GOLD_INGOT,  weight: 8.0 }
```

`vsymbols` / `vrandom-display-symbols` を両方とも省略した場合は、通常の `symbols` / `random-display-symbols` がフォールバックとして使われる。

`reel-positions` も同様に使える（液晶リールのインデックスは0始まりで左から順）。

---

### effect

通常回転（カスタム演出なし）の動作設定。

```yaml
effect:
  duration: 60             # 回転tick数（20tick = 1秒）
  change-interval: 2       # 絵柄切り替え間隔（tick）
  reel-speed: [2, 3, 4]   # リールごとの速度（省略可、デフォルトはchange-interval）
  reel-stop-ticks: [40, 60, 80]  # リールごとの停止タイミング（省略可）

  sound: BLOCK_NOTE_BLOCK_PLING     # 回転中の効果音（BukkitSound名 or カスタムキー）
  sound-volume: 1.0
  sound-pitch: 1.0
  win-sound: ENTITY_PLAYER_LEVELUP  # 当選時の音（省略可、各prizeで上書きも可）
  win-sound-volume: 1.0
  win-sound-pitch: 1.0
  start-sound: ENTITY_EXPERIENCE_ORB_PICKUP  # 回転開始時の音（省略可）
  start-sound-volume: 1.0
  start-sound-pitch: 1.0
```

カスタムサウンドキー（リソースパック）は小文字で書く。
例: `minecraft:slot.start`

> **液晶リールの回転速度・停止タイミングについて**: `reel-speed` / `reel-stop-ticks` は
> 「通常リール3つ + 液晶リール分」を並べて最大6要素まで指定できる（通常1,2,3, 液晶1,2,3の順）。
> 液晶側の値を省略すると、末尾の値やデフォルト値が使い回される。

---

### custom-effects

カスタム演出の定義。チャンス演出・プレミア演出など。

```yaml
custom-effects:
  演出名:
    description: "説明文"
    chance: 5.0            # 発生確率（%）。変数で動的指定も可: "${変数名} * 2"
    broadcast: "&6演出発動！"   # 全体チャット（省略可、リスト形式も可）
    modes: [normal, bonus]  # この演出が出るモード（省略で全モード）
    
    # ステップループ（省略可）
    step-loops:
      1:
        start: 0           # ループ開始ステップ番号（0始まり）
        end: 2             # ループ終了ステップ番号
        count: 3           # ループ回数

    # 連鎖演出（この演出終了後に別演出を発動）
    chains:
      1:
        effect: "別演出名"
        chance: 50.0       # 連鎖確率（%）

    steps:
      step1:
        delay: 10          # 前のステップからのtick遅延
        repeat: 1          # このステップを繰り返す回数（省略で1）
        wait-for-button: false  # trueにするとボタン入力待ち（省略でfalse）
        
        sound: BLOCK_NOTE_BLOCK_HARP   # 効果音（省略可）
        sound-volume: 1.0
        sound-pitch: 1.0
        
        broadcast: "&e演出中！"        # 全体チャット（省略可）
        player-message: "&a当たりそう！" # 本人のみ（省略可）

        # リール絵柄の指定（通常リール）
        items:
          - DIAMOND           # 固定絵柄（MATERIAL or MATERIAL:CMD）
          - random            # 完全ランダム（randomDisplaySymbolsからランダム）
          - sequential        # 順番ランダム（randomDisplaySymbolsを順番に）
          - keep              # 前ステップのまま変えない
          - copy:0            # リール0の現在の絵柄をコピー
          - offset:0:1        # リール0の次の絵柄
          - offset:0:-1:symbol # リール0の前の絵柄（symbolsリストから）
          - group:グループ名  # グループからランダム
          - group-seq:グループ名  # グループから順番に
          - symbol:0          # symbolsリストの0番目
          - prev:0            # 前回スピンのリール0の絵柄
          - empty             # 額縁を空にする
          - null              # 変更しない

        # 液晶リール(vリール)絵柄の指定（★追加）
        # 書式・キーワードはitemsと全く同じ。vsymbols/vrandom-display-symbolsを参照する
        v-items:
          - v_star
          - random
          - keep

        # 演出用額縁の操作
        display-items:
          - "額縁名=DIAMOND"         # 指定マテリアルをセット
          - "額縁名=DIAMOND:16"      # カスタムモデルデータ付き
          - "額縁名=empty"           # 空にする
          - "額縁名=null"            # 変更しない
          - "額縁名=${変数名}"       # 変数で動的指定

        # 変更ブロックの操作（★追加、後述）
        block-changes:
          - "ブロック名=GLOWSTONE"   # 指定マテリアルに変更
          - "ブロック名=null"        # 変更しない
```

**guaranteed-results（確定出目）:**

モードの条件を満たすと、カスタム演出なしでこの結果が確定する。

```yaml
modes:
  bonus:
    guaranteed-results:
      1:
        condition: "${count} >= 10"
        results:
          - DIAMOND
          - DIAMOND
          - DIAMOND
```

> guaranteed-results / normal-results は現状**通常リールのみ対応**。液晶リールは常に
> vsymbols/vrandom-display-symbolsからの重み付きランダム抽選（＋揃い・リーチ防止）のみとなる。

---

### modes

モードごとの挙動設定。

```yaml
modes:
  モード名:
    cost-multiplier: 1.0       # ベット倍率
    prize-multiplier: 1.0      # 配当倍率
    message: "&7[通常モード]"  # モード表示メッセージ（省略可）

    # シンボル出現重みの上書き（省略可）
    symbol-weights:
      DIAMOND: 2.0
      COAL: 0.5

    # 通常回転の設定上書き（省略で effect: の値を使う）
    spin-duration: 60
    change-interval: 2
    reel-speed: [2, 3, 4]
    reel-stop-ticks: [40, 60, 80]

    # 揃い・リーチ防止（通常リール）
    prevent-match: false       # trueで全揃い防止（prizeパターンも含む）
    prevent-reach: false       # trueでリーチ防止

    # 液晶リール(vリール)専用の揃い・リーチ防止（★追加）
    # 省略した場合は上のprevent-match/prevent-reachをそのまま流用する
    v-prevent-match: false
    v-prevent-reach: false

    # 液晶リールを回す確率（★追加）
    # 0〜100の数値。100(デフォルト)なら毎回回す。50なら50%の確率でしか回さない
    v-spin-chance: 100.0

    # 液晶リールを回さなかった場合に絵柄をどうするか（★追加）
    # false(デフォルト): 前回止まった絵柄を表示したままにする
    # true: 絵柄を消して空の状態にする
    v-empty-when-not-spinning: false

    # モードに入った瞬間の変更ブロック操作（★追加、後述）
    block-changes:
      - "ブロック名=STONE"

    # モード変更時の通知
    change-player-message: "&6ボーナス突入！"   # 本人のみ（リスト可）
    change-broadcast: "&6%player%がボーナス突入！"  # 全体（リスト可）

    # モード変更時の効果音
    stop-spin-sound-on-change: false    # trueで全音停止
    enter-sound: ENTITY_PLAYER_LEVELUP  # 入場効果音
    enter-sound-volume: 1.0
    enter-sound-pitch: 1.0

    # モード中のBGM
    mode-music: "minecraft:slot.bgm"   # ループ再生（省略可）
    mode-music-volume: 1.0
    mode-music-pitch: 1.0

    # スピン開始時の変数変更
    variable-changes:
      count:
        operation: add
        value: -1

    # スピン終了後の変数変更
    spin-end-variable-changes:
      count:
        operation: add
        value: 1

    # スピン終了後のメッセージ
    spin-end-player-message: "&7残り${count}回"
    spin-end-broadcast: "&e%player%がスピン！"

    # 確定出目（条件が合うとカスタム演出なしで指定の目が揃う）
    guaranteed-results:
      1:
        condition: "${count} >= 5"
        results:
          - DIAMOND
          - DIAMOND
          - DIAMOND

    # 通常回転の結果パターン固定（weightで重み付け）
    normal-results:
      1:
        weight: 3.0
        pattern:
          - IRON_NUGGET:11
          - IRON_NUGGET:12
          - IRON_NUGGET:13
```

**液晶リール設定の組み合わせ例:**

```yaml
modes:
  normal:
    v-spin-chance: 50.0             # 通常時は50%でしか液晶リールを回さない
    v-empty-when-not-spinning: false
    v-prevent-match: true           # 液晶側は揃い防止（通常側の演出に集中させたい時など）
  bonus:
    v-spin-chance: 100.0            # ボーナス中は必ず回す
    v-prevent-match: false          # 揃い防止を切って当たりやすくする
    v-prevent-reach: false
```

---

### prizes

絵柄が揃ったときの設定。

```yaml
prizes:
  "DIAMOND-DIAMOND-DIAMOND":   # パターン（MATERIAL or MATERIAL:CMD をハイフン区切り）
    money: 10000.0             # 賞金

    # ワイルドカード（その位置は何でも当選）
    # "DIAMOND-random-random" → 左がダイヤなら当選
    # "random-*-random"       # * も同じ意味

    message: "&6大当たり！"      # 本人のみ（リスト可、省略可）
    broadcast: "&6%player%が大当たり！"   # 全体チャット（リスト可、省略可）
    player-message: "&e賞金: %prize%円"  # 本人のみ追加メッセージ（省略可）
    end-broadcast: "&b終了！"            # 結果確定後の全体チャット（省略可）
    end-player-message: "&b終了！"       # 結果確定後の本人メッセージ（省略可）

    win-sound: ENTITY_PLAYER_LEVELUP     # 当選音（省略でeffect:のwin-sound）
    win-sound-volume: 1.0
    win-sound-pitch: 1.0

    win-effect: "diamond_win"   # win_effects.ymlの演出名（省略可）

    # 全体タイトル通知（省略可）
    title: "&6&l★ JACKPOT ★"
    subtitle: "&e%player%が大当たり！"
    title-fade-in: 10
    title-stay: 70
    title-fade-out: 20

    mode-change: "bonus"        # 移行先モード（省略可）
    mode-change: [bonus, super] # リストで複数指定→ランダムに選択

    # 条件付きモード移行
    mode-change-condition: "${count} >= 10"   # 条件が真なら mode-change を使う
    conditional-mode-changes:
      1:
        condition: "${count} >= 10"
        mode: "super_bonus"
      2:
        condition: "${count} < 10"
        mode: "bonus"

    variable-changes:
      count:
        operation: set
        value: 10

    stock-add: 5          # ストック追加数
    stock-consume: 1      # ストック消費数
    stock-payout: false   # trueでストックを全放出して賞金に加算

    # 当選時の変更ブロック操作（★追加、後述）
    block-changes:
      - "ブロック名=DIAMOND_BLOCK"

    # モードごとの上書き
    mode-prizes:
      bonus:
        money: 50000.0          # bonusモードでは5万円
        mode-change: "jackpot"
        message: "&6ボーナス中大当たり！"
        broadcast: "&c%player%がボーナス中に当たった！"
        miss: false             # trueにするとこのモードではずれ扱い
        block-changes:          # ★mode-prizes内でも指定可能
          - "ブロック名=EMERALD_BLOCK"
      normal:
        miss: true              # normalモードではこのパターンでも外れ

    # 揃い後の確率出目（演出で止まった後にさらに出目を変える）
    post-spin-results:
      1:
        weight: 3.0
        condition: "${count} > 0"
        pattern: [DIAMOND, DIAMOND, DIAMOND]
        mode-change: "bonus"
        message: "&6変化！"
        broadcast: "&e変化演出！"
        money: 1000
        variable-changes:
          count:
            operation: add
            value: -1
        block-changes:           # ★post-spin-results内でも指定可能
          - "ブロック名=SEA_LANTERN"
```

**プレースホルダー:**

| プレースホルダー | 内容 |
|---|---|
| `%player%` | プレイヤー名 |
| `%prize%` | 獲得金額 |
| `%multiplier%` | モード倍率 |
| `${変数名}` | スロット変数の値 |

---

### vprizes （★液晶リール専用の報酬・追加）

液晶リール(vリール)の絵柄が揃ったときの設定。書式は `prizes` と全く同じで、
`money` / `broadcast` / `mode-change` / `variable-changes` / `win-effect` / `block-changes` など
`prizes` で使える項目はそのまま `vprizes` でも使える。

```yaml
vprizes:
  "v_star-v_star-v_star":
    money: 3000
    broadcast: "&b&l%player%が液晶リールで大当たり！"
    win-effect: sample_win
    block-changes:
      - "ブロック名=SEA_LANTERN"
  "v_gold-v_gold-v_gold":
    money: 800
    broadcast: "&a%player%が液晶リールでゴールドを揃えた！"
```

> `mode-prizes` / `post-spin-results` の入れ子構造も `vprizes` の各エントリでそのまま使える。
> ただし `vprizes` はテンプレートの `tables.*.payouts`（テーブル外部化）には未対応で、
> テンプレート直下の `vprizes:` セクションのみで定義する。

**prizesとvprizesの重複可否設定**（テンプレート直下）:

```yaml
prize-overlap: true             # true(デフォルト): 通常・液晶は独立して判定（同時当選もあり得る）
                                  # false: 重複を許可しない
prize-overlap-priority: normal  # "normal"(デフォルト): 通常リール優先。重複不可時、通常が当選したら液晶側はスキップ
                                  # "v": 液晶リール優先。重複不可時、液晶が当選したら通常側はスキップ
```

---

### 変更ブロック （★新機能）

液晶リールの枠・土台などに使う「絵柄以外のブロック」を、名前を付けて登録しておき、
`custom-effects` / `modes` / `prizes` / `vprizes` のいずれからでも材質を変更できる仕組み。

**設定できる場所と書式:**

| 設定場所 | キー | 説明 |
|---|---|---|
| `custom-effects.演出名.steps.ステップ名` | `block-changes:` | 演出のそのステップで変更 |
| `modes.モード名` | `block-changes:` | そのモードに入った瞬間に変更 |
| `prizes.パターン` | `block-changes:` | 当選時に変更 |
| `prizes.パターン.mode-prizes.モード名` | `block-changes:` | モード別の当選上書き時に変更 |
| `prizes.パターン.post-spin-results.N` | `block-changes:` | 揃い後の確率出目が選ばれた時に変更 |
| `vprizes.パターン` （とその入れ子） | `block-changes:` | 液晶リール当選時に変更（prizesと同様） |

書式はどこでも共通:

```yaml
block-changes:
  - "ブロック名=マテリアル名"   # 指定した名前の変更ブロックをそのマテリアルに変える
  - "ブロック名=${変数名}"      # 変数で動的指定も可
  - "ブロック名=null"           # 変更しない（何もしない）
```

`ブロック名` はスロット作成時（`/vframeslot create`）に設置して名付けたものを指定する（後述）。
複数の`block-changes`が同時に発火した場合は、後に評価された方が反映される
（例: `prizes`本体→`mode-prizes`の順で、`mode-prizes`側が優先的に後勝ちする）。

---

### sign

看板の表示設定。テンプレート内に書く。

```yaml
sign:
  big-win-mode: "bonus"       # 大当たりと判定するモード名（複数可）
  big-win-mode:               # リスト形式でも可
    - "bonus"
    - "super_bonus"
  win-reset-mode: "normal"    # このモードに移行したら2行目リセット（複数可）
```

**看板レイアウト:**

| 行 | 色 | 内容 |
|---|---|---|
| 1行目 | 赤太文字 | `大当: N` — 大当たり累計。big-win-mode中は赤↔黄点滅 |
| 2行目 | 金太文字 | 当選直後: `★★★V★★★` / 継続中: `継続:N` / リセット後: `前回:N` |
| 3行目 | 緑太文字 | `スタート: N` — win-reset-mode後に回した回数 |

> 現状、看板は通常リールの当選・大当たり回数のみを集計する。液晶リール(vprizes)側の
> 当選回数は看板の集計には反映されない。

---

### win_effects.yml

当選時のパーティクル・アイテム飛来演出。プラグインフォルダに自動生成される。

```yaml
effects:
  演出名:
    steps:
      1:
        delay: 0               # この演出開始からのtick遅延

        # パーティクル（省略可）
        particles:
          1:
            type: FIREWORKS_SPARK   # Particleの種類（大文字）
            count: 30
            spread: 0.5             # 拡散範囲

        # アイテム飛来（省略可）
        item-throw:
          material: DIAMOND
          count: 5
          custom-model-data: 0      # 省略可
          throw-delay: 3            # アイテム間のtick遅延（0または省略で同時）
          lifetime: 60              # 消えるまでのtick（デフォルト60=3秒）

          # 発射元オフセット（額縁中心からのずれ）
          offset-x: 0.0
          offset-y: 0.5
          offset-z: 0.0

          # 飛来先オフセット（椅子/プレイヤー座標からのずれ）
          target-offset-x: 0.0
          target-offset-y: 0.5
          target-offset-z: 0.0

          # ランダム方向モード（trueにすると椅子へ誘導しない）
          random-direction: true
          direction-spread-min: 0.0    # 水平拡散角度の最小値（度）
          direction-spread-max: 360.0  # 水平拡散角度の最大値（度）
          # direction-spread: 360.0    # 固定角度でも可
          speed-min: 0.3               # 水平速度の最小値
          speed-max: 0.8               # 水平速度の最大値
          vy-min: 0.2                  # 上方向速度の最小値
          vy-max: 0.6                  # 上方向速度の最大値

          # 誘導モード（random-direction: false）の設定
          arc-height: 0.5             # 放物線の高さ
          arc-height-random: 0.2      # 高さのランダム幅
          speed-multiplier: 1.0       # 速度倍率
```

使用するには prizes（または vprizes）の `win-effect:` に演出名を指定する。

```yaml
prizes:
  "DIAMOND-DIAMOND-DIAMOND":
    win-effect: "演出名"

vprizes:
  "v_star-v_star-v_star":
    win-effect: "演出名"   # vprizesでも同様に使える
```

---

## slots.yml

スロット配置データ。`/vframeslot create` で自動生成。手動編集も可能。

```yaml
slots:
  スロットID:
    button:              # レバー（スタートボタン）の座標
      world: world
      x: 100
      y: 64
      z: 100
    frames:              # 絵柄を表示する額縁の座標（0番目から順に左→右）
      '0':
        world: world
        x: 101
        y: 64
        z: 100
      '1': ...
      '2': ...
    v-frames:             # ★追加：液晶リール(vリール)の額縁座標（0番目から順に左→右）
      '0':
        world: world
        x: 101
        y: 66
        z: 100
      '1': ...
      '2': ...
    seat:                # 椅子の座標（Gsit連携、省略可）
      world: world
      x: 100
      y: 64
      z: 98
    sign:                # 看板の座標（省略可）
      world: world
      x: 102
      y: 64
      z: 100
    push-buttons:        # ボタン演出用額縁の座標（省略可）
      '0': ...
    display-frames:      # 演出用額縁（省略可）
      '0':
        name: df1        # display-itemsで参照する名前
        world: world
        x: 103
        y: 64
        z: 100
        glow: false      # trueにすると輝く額縁を使用
    change-blocks:        # ★追加：変更ブロック（省略可）
      '0':
        name: v-frame-base  # block-changesで参照する名前
        world: world
        x: 101
        y: 65
        z: 100
    template: default    # 使用するテンプレート名
```

---

## コマンド一覧

**権限: `frameslot.admin`**

**メインコマンドは `/vframeslot`。旧名 `/frameslot`（および `/fs` `/slot` `/vfs`）は
互換のためエイリアスとして引き続き使用できる。**

| コマンド | 内容 |
|---|---|
| `/vframeslot create <ID> <テンプレート> [--no-stair] [--no-button] [--with-vreels]` | スロット作成開始（`--with-vreels`で液晶リールも設置） |
| `/vframeslot done` | 作成ステップを次へ進める・完了 |
| `/vframeslot cancel` | 作成キャンセル |
| `/vframeslot vskip` | ★追加：液晶リールの設置をスキップしてレバー設置へ進む |
| `/vframeslot dfname <名前>` | 演出用額縁に名前をつける |
| `/vframeslot dfskip` | 演出用額縁の設置をスキップ（変更ブロックの設置へ進む） |
| `/vframeslot cbname <名前>` | ★追加：変更ブロックに名前をつける |
| `/vframeslot cbskip` | ★追加：変更ブロックの設置をスキップして作成完了 |
| `/vframeslot remove <ID>` | スロット削除 |
| `/vframeslot list` | スロット一覧 |
| `/vframeslot info <ID>` | スロット情報表示 |
| `/vframeslot reload` | 設定リロード（win_effects.ymlも含む） |
| `/vframeslot simulate <ID> <回数>` | シミュレーション実行（液晶リール(vprizes)の還元率・当選内訳も表示） |
| `/vframeslot effects` | カスタム演出一覧 |
| `/vframeslot templates` | テンプレート一覧 |

**作成フロー（`/vframeslot create` 後）:**

1. リール額縁1つ目を右クリック
2. リール額縁2つ目を右クリック
3. リール額縁3つ目を右クリック（`/vframeslot done` でスキップ可）
4. **（★追加）** `--with-vreels` を付けた場合、続けて液晶リールの額縁を左→中→右の順に右クリック
   （`/vframeslot vskip` で液晶リールなしのままレバー設置へ進める）
5. レバーを右クリック
6. 椅子（階段ブロック）を右クリック（`/vframeslot done` でスキップ可）
7. ボタン演出用額縁を右クリック（`/vframeslot done` で完了）
8. 看板を右クリック（`/vframeslot dfskip` でスキップ）
9. 演出用額縁を右クリックして `/vframeslot dfname 名前` で命名（`/vframeslot done` で完了、
   `/vframeslot dfskip` で変更ブロックの設置へ進む）
10. **（★追加）** 変更ブロックを設置して `/vframeslot cbname 名前` で命名
    （`/vframeslot done` で作成完了、`/vframeslot cbskip` で変更ブロックなしのまま完了）

通常額縁・輝く額縁(GlowItemFrame)のどちらでも、リール・液晶リール・演出用額縁として設置できる。


いやー....AIってすごいね()