## **猿でもわからないframeslotmatchineプラグインの使い方講座**
**注意:この使い方講座にあるプラグインは非公開です 欲しいなら上げません**

たぶんここ見に来た人はこういう風に思ったはず

**むずい。**


いや、わかる。分かるよ？自分でもスロット作ってる時にだるいしなんなら使い方忘れたことあるよ？

だけど欲しい部分追加したらこうなっちゃったんだよ   ゆるして

まあいいや とりあえず使い方

# **1.基本設定**

`  # ハイリスクハイリターンテンプレート（例）`
  `high_risk:`
    `symbols:`
      `nether_star:`
        `material: NETHER_STAR`
        `natural: false`
      `diamond:`
        `material: DIAMOND`
        `natural: false`
      `emerald:`
        `material: EMERALD`
        `natural: true`
      `gold_ingot:`
        `material: GOLD_INGOT`
        `natural: true`
    
    `cost: 1000.0`
    `default-mode: "normal"`
    
    `effect:`
      `duration: 100`
      `change-interval: 4`
      `sound: "BLOCK_PORTAL_AMBIENT"`
      `win-sound: "UI_TOAST_CHALLENGE_COMPLETE"`
    
    `custom-effects:`
      `ultra_premium:`
        `description: "超プレミア演出 - ネザースター確定の超激レア演出"`
        `chance: 2.0`
        `broadcast: "§c§l★★★ %player%さんに超プレミア演出！ ★★★"`
        `steps:`
          `step1:`
            `delay: 10`
            `sound: "ENTITY_ENDER_DRAGON_GROWL"`
            `items: [NETHER_STAR, NETHER_STAR, NETHER_STAR]`
          `step2:`
            `delay: 15`
            `sound: "ENTITY_WITHER_SPAWN"`
            `items: [DIAMOND, NETHER_STAR, DIAMOND]`
          `step3:`
            `delay: 20`
            `sound: "ENTITY_PLAYER_LEVELUP"`
            `items: [NETHER_STAR, NETHER_STAR, NETHER_STAR]`
    
    `modes:`
      `normal:`
        `cost-multiplier: 1.0`
        `prize-multiplier: 1.0`
        `message: "§c[ハイリスクモード]"`
      
      `jackpot:`
        `cost-multiplier: 1.0`
        `prize-multiplier: 100.0`
        `message: "§5§l[★★★ ジャックポット ★★★] 配当100倍！"`
    
    `prizes:`
      `"NETHER_STAR-NETHER_STAR-NETHER_STAR":`
        `money: 100000.0`
        `message: "§d§l超ジャックポット！！！"`
        `mode-change: "jackpot"`
      
      `"DIAMOND-DIAMOND-DIAMOND":`
        `money: 50000.0`
        `message: "§b§lダイヤ3つ！大当たり！"`
        `mode-change: null`