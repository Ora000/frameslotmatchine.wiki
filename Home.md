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

### variables （スロットの内部変数と variable-changes の書き方）

スロットが持つ内部変数。プレイヤーごとではなく**スロット機体ごと**に保持され、条件式・演出メッセージ・
モード判定など、あらゆる箇所で参照できる。テンプレート直下に初期値を書く。

```yaml
variables:
  count: 0          # 数値
  chance_meter: 0
  greeting: "はじめまして"   # 文字列も可
```

**変数の参照:**

- メッセージ内: `${変数名}` と書くとその値に置換される（例: `"残り${count}回"`）
- 条件式: `"${count} >= 10"` のように比較式の中で使う（変数同士の比較・AND/OR条件も可、後述の`variable-mode-changes`を参照）

**変数の変更（`variable-changes` の書き方）:**

`prizes`・`modes`・`variable-mode-changes`・`custom-effects`（`post-spin-results`等）など、
変数を変更できる箇所はどこも共通してこの書式を使う。

```yaml
variable-changes:
  変数名:
    operation: add       # 演算の種類（下表を参照）
    value: 1              # 演算に使う値
```

**operation の種類:**

| operation | 意味 | value の書き方 |
|---|---|---|
| `set` | 値をそのまま代入する（省略時のデフォルト） | 数値または文字列 |
| `add` （`+`でも可） | 現在値に加算する | 数値 |
| `subtract` （`-`でも可） | 現在値から減算する | 数値 |
| `multiply` （`*`でも可） | 現在値に乗算する | 数値 |
| `divide` （`/`でも可） | 現在値を除算する（0除算は無視される） | 数値 |
| `random` | **指定した範囲内のランダムな整数を代入する** | `"最小値-最大値"` の文字列（例: `"1-10"`） |

**`operation: random` の使用例:**

```yaml
variable-changes:
  chance_meter:
    operation: random
    value: "1-10"        # 1〜10のランダムな整数を chance_meter に代入する
  bonus_gauge:
    operation: random
    value: "50-100"      # 50〜100のランダムな整数を bonus_gauge に代入する
```

- `value` は文字列で `"最小値-最大値"` の形式（ハイフン区切り）。両端を含む範囲でランダムな**整数**が選ばれる
- 小数のランダム範囲や、負の値を含む範囲（例: `"-10--1"`）には対応していない。負の範囲を扱いたい場合は
  正の範囲でランダム値を出してから`subtract`で調整するなどの工夫が必要
- `set`のように固定値ではなく、スピンごとに変数の中身を変えたい時（ゲージのランダム増減、抽選確率の
  揺らぎなど）に使う。`add`/`subtract`と組み合わせて「ランダムな量だけ増減させる」設計もできる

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

        # このステップでモードを変更する（★新機能）
        # 絵柄が揃ったか・当選したかに関係なく、演出がこのステップに到達した瞬間に発動する
        mode-change: "bonus"                        # 単一モード名を直接指定
        # mode-change: ["bonus", "super_bonus"]      # リストで複数指定するとランダムに1つ選ばれる
        # mode-change-condition: "${count} >= 10"    # mode-changeを使う条件（省略時は無条件で移行）
        # conditional-mode-changes:                  # 条件付きモード移行（複数条件、最優先で評価される）
        #   1:
        #     condition: "${count} >= 10"
        #     mode: "super_bonus"
        #   2:
        #     condition: "${count} < 10"
        #     mode: "bonus"
```

**custom-effectsでのモード変更について:**

- `conditional-mode-changes` → `mode-change`(+`mode-change-condition`) → `mode-change`のリスト、の優先順位で評価される（`prizes`と同じロジック）
- モード変更時には、通常のモード変更（`prizes`の`mode-change`や`variable-mode-changes`）と同様に、
  移行先モードの`variable-changes`・`change-player-message`・`change-broadcast`・入場サウンド・`mode-music`の
  切り替え・`block-changes`が全て適用される
- ステップの実行タイミング（`delay`で指定した時刻）でモード変更が発動するため、演出の途中で
  段階的にモードを切り替える、といった使い方ができる

---

### ボタン演出（wait-for-button）の使い方

演出の途中でプレイヤーに額縁を押させて（または一定時間待って）続きを進める「ボタン演出」の作り方。

**1. 前提: スロット作成時に押しボタン用の額縁を設置しておく**

`/vframeslot create` の対話式作成で、押しボタン設置のステップ（手順6）で額縁を最低1つ設置する。
`/vframeslot done` でこのステップをスキップした場合、押しボタンが存在しないためボタン演出は使えない。

**2. （任意）押しボタンの見た目をテンプレートで設定する**

省略すると、緑色のガラス板＋「押せ!」という表示になる。テンプレート直下に書く。

```yaml
push-buttons:
  button1:
    material: LIME_STAINED_GLASS_PANE
    custom-model-data: 0     # 省略可
    name: "&a&l押せ!"
  button2:
    material: YELLOW_STAINED_GLASS_PANE
    name: "&e&lチャンス!"
```

**3. custom-effectsのステップに `wait-for-button: true` を書く**

```yaml
custom-effects:
  reach_effect:
    chance: 20.0
    steps:
      1:
        delay: 10
        broadcast: "&c&lリーチ！"
        items: ["seven", "seven", "random"]
      2:
        delay: 5
        player-message: "&e&lボタンを押してチャンスを掴め！"
        wait-for-button: true    # ← ここでプレイヤーの入力を待つ
      3:
        # ボタンが押される（またはタイムアウトする）とここから再開される
        delay: 10
        items: ["seven", "seven", "seven"]
        broadcast: "&6&l大当たり演出発動！"
```

**動作の仕組み:**

1. `wait-for-button: true` のステップに到達すると、設置済みの押しボタン額縁が**全て**表示され、
   プレイヤーに「>>> ボタンを押してください! <<<」と通知される
2. それ以降のステップ（`3`以降）は、ボタンが押されるかタイムアウトするまで一切実行されない
   （時間差で自動的に進んでしまうことはない）
3. プレイヤーが押しボタン額縁のいずれか1つを右クリックすると、押しボタンは全て非表示に戻り、
   演出は次のステップから再開される
4. どの押しボタンを押しても同じ動作（演出を先に進めるだけ）で、押した額縁ごとに違う分岐は
   現状できない
5. **30秒間**誰も押さなかった場合、「タイムアウト! 自動的に続行します。」と表示され、
   自動的に次のステップへ進む
6. スロットを回しているプレイヤー以外が押しボタンをクリックしても反応しない
   （「このスロットは別のプレイヤーが使用中です!」と表示される）

**注意点:**

- `wait-for-button: true` を複数のステップに設定した場合、それぞれのステップで独立してボタン入力待ちが発生する
- ボタン演出中に`step-loops`でループさせている場合、ループの各回でボタン入力待ちが発生する

---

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

> **★不具合修正**: 同じマテリアルを複数のリールに `reel-positions` で個別定義している構成
> （例: 左リール専用の`DIAMOND`と右リール専用の`DIAMOND`を別エントリとして持つ場合）で、
> `guaranteed-results` / `normal-results`（およびv版）の3リール目（右端）が意図した絵柄で
> 表示されないことがあった。リール番号を考慮してシンボル定義を検索するよう修正済み。

> `guaranteed-results` / `normal-results` は液晶リール(vリール)にも対応している。
> 液晶リール専用に `v-guaranteed-results` / `v-normal-results` を同じ書式で指定できる
> （後述）。指定がない場合、液晶リールは常にvsymbols/vrandom-display-symbolsからの
> 重み付きランダム抽選（＋揃い・リーチ防止）になる。

---

### jingles （custom-effectsで指定して鳴らす、一定確率の追加サウンド）

`custom-effects` の特定の演出が発動した時だけ、決まった確率でランダムなタイミングに鳴らす
「おまけの効果音」を設定する機能。**`jingles:` はテンプレート直下にジングルの「定義集」を書き、
実際にどの演出でどのジングルを使うかは `custom-effects.演出名.jingles:` でジングル名を指定する。**
指定しなかった演出ではジングルは一切鳴らない。

`custom-effects` の `sound:`（そのステップに来たら必ず鳴る音）とは別物で、`jingles` は
指定した演出が発動するたびに独立して抽選され、鳴るかどうか・どのタイミングで鳴るか・
どのジングルが選ばれるかが毎回変わる。

**1. ジングルを定義する（テンプレート直下）**

```yaml
jingles:
  chance_jingle:
    sound: "BLOCK_NOTE_BLOCK_CHIME"    # BukkitのSound名、またはリソースパックのカスタムサウンドキー（小文字）
    volume: 0.8
    pitch: 1.3
    chance: 15.0                       # このジングルが「候補」になる確率（0〜100%）。省略時100%
    weight: 50.0                       # 複数のジングルが同時に候補になった場合の抽選ウェイト（省略時1.0）
    from-sec: 1.5                      # 演出開始から何秒後以降に鳴らすか（省略可）
    to-sec: 3.0                        # 演出開始から何秒後以内に鳴らすか（省略可、from-secと組み合わせて範囲指定）
    display-frame-changes:             # 鳴ると同時に演出用額縁を変更する（省略可）
      - "額縁名=DIAMOND"
    player-message: "&#00CED1&l予感がする…"          # 鳴ると同時に本人だけに送るメッセージ（省略可）
    broadcast: "&#00CED1%player%に何かが起きようとしている！"  # 鳴ると同時に全員に送るメッセージ（省略可）
  rare_jingle:
    sound: "ENTITY_ENDER_DRAGON_FLAP"
    volume: 0.6
    pitch: 1.5
    chance: 3.0                        # レアな音は低確率に設定
    weight: 50.0
    player-message: "&#FF1493&l激レア演出！？"
```

**2. custom-effectsの演出でジングル名を指定する（複数指定可）**

```yaml
custom-effects:
  reach_effect:
    chance: 20.0
    broadcast: "&c&lリーチ！"
    # この演出が発動した時だけ、以下のジングルの中から抽選して鳴らす
    jingles: ["chance_jingle", "rare_jingle"]
    # jingles: "chance_jingle"  # 1つだけならリストにせず文字列で書いてもよい
    steps:
      1:
        delay: 10
        items: ["seven", "seven", "random"]
```

**動作の仕組み:**

1. 対象の`custom-effects`が発動すると、その演出の`jingles:`で指定された名前のジングルだけを対象にする
2. 対象ジングルそれぞれについて`chance`（0〜100%）の抽選を行い、「今回鳴る候補」を選ぶ
   （`chance: 20.0`なら20%の確率でこのエントリが候補になる。省略時は100%＝毎回候補になる）
3. 候補が複数あれば、`weight`（重み）で重み付き抽選をして最終的に鳴らす1つを選ぶ
4. 候補が1つもなければ、その演出では何も鳴らない
5. 選ばれたジングルは、`from-sec`〜`to-sec`の範囲内でランダムな時刻に1回だけ再生される
   - `from-sec`のみ指定 → その秒数ちょうどに再生
   - `to-sec`のみ指定 → 0秒〜to-secの間でランダムな時刻に再生
   - 両方指定 → from-sec〜to-secの間でランダムな時刻に再生
   - 両方省略 → ほぼ即時（1tick後）に再生
6. `display-frame-changes`を指定すると、ジングル再生と同時に演出用額縁の絵柄も変更できる
   （書式は`custom-effects`の`display-items`と同じ）
7. `player-message`（★新機能）・`broadcast`（★新機能）を指定すると、ジングル再生と同時にメッセージも送れる
   （`%player%`・`${変数名}`・`&#RRGGBB`のHEXカラーも使用可能）
8. 音はスロットを回している本人にも他のプレイヤーにも聞こえる（位置ベースの再生）
9. 新しい演出が発動すると、前回スケジュール済みだった未再生のジングルは自動的にキャンセルされる
10. `custom-effects`の`jingles:`で指定した名前が`jingles:`定義集に見つからない場合は、
    コンソールに警告が出て、その名前は無視される

**用途の例:**

- リーチ演出の途中でランダムなタイミングに「お、当たるかも」という煽り音を時々鳴らす（`chance`を低めに設定）
- 大当たり確定演出でだけ、決まった時間帯に特別なジングルを混ぜる（`from-sec`/`to-sec`で範囲を絞る）
- 複数の煽り音をランダムに使い分ける（`weight`で出現比率を調整）
- 演出ごとに異なるジングル集を割り当てる（`reach_effect`には煽り音、`jackpot_effect`には歓喜の音、など）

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

    # このモード中、スピンを開始するたびに変更ブロックを元の材質に戻すか（★追加）
    # false(デフォルト): 前回の演出等で変更されたままにする
    # true: スピン開始時に必ず「設置/読み込み時点の元の材質」へリセットする
    revert-block-changes-on-spin: false

    # モード変更時の通知
    change-player-message: "&6ボーナス突入！"   # 本人のみ（リスト可）
    change-broadcast: "&6%player%がボーナス突入！"  # 全体（リスト可）

    # モード変更時の効果音
    stop-spin-sound-on-change: false    # trueで全音停止
    enter-sound: ENTITY_PLAYER_LEVELUP  # 入場効果音
    enter-sound-volume: 1.0
    enter-sound-pitch: 1.0

    # モード中のBGM（★スロットを回している本人にのみ聞こえる。周囲のプレイヤーには聞こえない）
    mode-music: "minecraft:slot.bgm"   # ループ再生（省略可）
    mode-music-volume: 1.0
    mode-music-pitch: 1.0

    # このモードに入った瞬間にのみ適用される変数変更（★毎スピンではなく、モード変更時の1回だけ）
    variable-changes:
      count:
        operation: add
        value: -1
      chance_meter:
        operation: random     # ランダムな値を代入する（後述）
        value: "1-10"         # 1〜10のランダムな整数

    # スピン終了後の変数変更（こちらは毎スピン、そのモード中は常に適用される）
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

    # 液晶リール(vリール)専用の確定出目（★追加、書式はguaranteed-resultsと同じ）
    # 未設定なら液晶リールはこの機能を使わず、通常のランダム抽選になる
    v-guaranteed-results:
      1:
        condition: "${count} >= 5"
        results:
          - v_star
          - v_star
          - v_star

    # 通常回転の結果パターン固定（weightで重み付け）
    normal-results:
      1:
        weight: 3.0
        pattern:
          - IRON_NUGGET:11
          - IRON_NUGGET:12
          - IRON_NUGGET:13

    # 液晶リール(vリール)専用の結果パターン固定（★追加、書式はnormal-resultsと同じ）
    # weightの合計が100未満の場合、残りは通常のランダム抽選に流れる（normal-resultsと同じ挙動）
    v-normal-results:
      1:
        weight: 3.0
        pattern:
          - v_gold
          - v_gold
          - random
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

### variable-mode-changes （★新機能）

絵柄が揃ったかどうかに関係なく、**変数の値だけを条件にしてモードを自動的に切り替える**設定。
テンプレート直下（`modes:` と同じ階層）に書く。

```yaml
variable-mode-changes:
  1:
    condition: "${count} <= 0"      # 変数条件式（prizesのmode-change-conditionと同じ書式）
    mode: "normal"                  # 条件が真になった時の移行先モード
    player-message: "&7通常モードに戻りました"   # 本人のみ（省略可）
    broadcast: "&7%player%が通常モードに戻った"  # 全体（省略可）
    variable-changes:               # モード移行時に適用する変数変更（省略可）
      count:
        operation: set
        value: 0
  2:
    condition: "${chance_meter} >= 100"
    mode: "bonus"
    player-message: "&6&lチャンスゲージMAX！ボーナス突入！"
    broadcast: "&6%player%がボーナスに突入した！"
    variable-changes:
      chance_meter:
        operation: set
        value: 0
  3:
    # 変数同士の比較 + AND条件の例
    condition: "${total_win} >= ${total_bet} && ${spin_count} >= 10"
    mode: "bonus"
    player-message: "&6収支プラス達成でボーナス突入！"
```

**condition の書き方（★複合条件・変数同士の比較に対応）:**

| 書き方 | 意味 |
|---|---|
| `"${count} >= 10"` | 変数 vs 数値 |
| `"${a} >= ${b}"` | 変数 vs 変数 |
| `"a >= b"` | `${}`を省略した書き方も可（変数名がそのまま書ける） |
| `"${a} >= 10 && ${b} < 5"` | AND条件（両方の条件を満たす） |
| `"${a} >= 10 \|\| ${b} >= 10"` | OR条件（どちらかの条件を満たす） |
| `"${a} >= 10 && ${b} < 5 \|\| ${c} == 1"` | AND/ORの組み合わせ（`\|\|`で分割してから、各グループ内を`&&`で判定） |

使える比較演算子は `>=` `<=` `>` `<` `==` `!=`。この書式は `variable-mode-changes` だけでなく、
`mode-change-condition`、`conditional-mode-changes`、`guaranteed-results`/`v-guaranteed-results` の
`condition:` でも共通して使える。

**動作の仕組み:**

- エントリは**上から順に**評価され、条件が最初に真になったエントリのモードへ移行する（それ以降のエントリは評価しない）
- 既に条件を満たすモードに入っている場合は何もしない（無限ループ防止）
- チェックのタイミングは以下の2箇所：
  1. **スピン開始時** — 回転が始まる直前（料金徴収の後）
  2. **スピン終了時** — 絵柄判定・`spin-end-variable-changes` が適用された直後（通常スピン・カスタム演出どちらでも）
- `mode-change`（prizesベース、および後述の custom-effects の `mode-change`）と併用可能。両方の条件が
  同時に成立する場合、スピン終了時は絵柄判定側（prizesのmode-change）が先に処理され、その後で
  `variable-mode-changes`が評価される
- モードの `variable-changes`（モードに入った瞬間の変数変更）は `variable-mode-changes` によるモード移行時にも
  同様に適用される（`performModeChange` を経由するため）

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
        # 当選音もモードごとに上書きできる（★追加）。省略時はprizes本体のwin-sound→effectのwin-soundの順でフォールバック
        win-sound: ENTITY_ENDER_DRAGON_GROWL
        win-sound-volume: 1.0
        win-sound-pitch: 0.8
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

**カラーコードについて（★新機能）:**

チャットメッセージ・ブロードキャスト・タイトル表示など、色を指定できる箇所（`message`、`broadcast`、
`player-message`、`title`、`subtitle`、`jingles`の`player-message`/`broadcast`など）では、
従来の `&a` `&6` `&l` のようなレガシーカラーコードに加えて、**`&#RRGGBB` 形式のHEXカラーコードも使える。**

```yaml
broadcast: "&#FFD700&l大当たり！"          # 金色（HEX指定）
player-message: "&#FF69B4ピンク色のテキスト"  # レガシーコードと混在も可能
message: "&a緑色のテキスト &#00CED1ここだけHEX指定"
```

- `#` の後は6桁の16進数（`RRGGBB`）で指定する（大文字・小文字どちらでも可）
- レガシーカラーコード（`&a`〜`&f`、`&0`〜`&9`、`&l`太字、`&k`ランダム文字化けなど）と自由に混在できる
- 看板（`sign`）の表示は対象外（Minecraftの看板はレガシーカラーコードのみ対応のため）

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

**次のスピンでブロックを戻すかどうか（★追加）**

`modes.モード名` に `revert-block-changes-on-spin: true` を設定すると、そのモード中に
プレイヤーがスピンを開始するたび、それまでの演出等で変更された変更ブロック全てを
「スロット作成時（サーバー起動/リロード時点）に設置されていた元の材質」へ自動的にリセットする。

```yaml
modes:
  normal:
    revert-block-changes-on-spin: true   # 通常時は毎回リセットして、演出のたびにきれいな状態から始める
  bonus:
    revert-block-changes-on-spin: false  # ボーナス中は演出の変化を維持したい（デフォルトと同じ）
```

- デフォルトは `false`（戻さない・前回の変更を維持する）
- 「元の材質」は各変更ブロックについて一度だけ記録される（プラグイン起動時・`/vframeslot reload`時点のブロック）ため、
  手動でブロックを置き換えた場合はリロードするまで「元の材質」は更新されない
- リセットはスピン**開始時**に行われるため、直前のスピンの演出結果が一瞬だけ見えたあとリセットされる動きになる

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

**権限: `vframeslot.admin`**

> VFrameSlotPluginは旧FrameSlotMatchinePluginとは**完全に別プラグイン**として動作する
> （パッケージ・パーミッション・コマンドエイリアスを分離済み）。両方を同時に導入して
> 併用できる。設定ファイルも `plugins/VFrameSlotPlugin/` 以下に独立して生成されるため、
> 旧プラグインの `plugins/FrameSlotMatchinePlugin/` とは混ざらない。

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