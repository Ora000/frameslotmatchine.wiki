## **猿でもわからないframeslotmatchineプラグインの使い方講座**
**注意:この使い方講座にあるプラグインは非公開です 欲しいなら上げません**

たぶんここ見に来た人はこういう風に思ったはず

**むずい。**


いや、わかる。分かるよ？自分でもスロット作ってる時にだるいしなんなら使い方忘れたことあるよ？

だけど欲しい部分追加したらこうなっちゃったんだよ   ゆるして

まあいいや とりあえず使い方

# **1.基本設定**

`  MUGI:`
    `# シンボル設定`
    `symbols:`
      `hoe:`
        `material: WOODEN_HOE`
        `natural: false  # プレミア演出でのみ`
      `tane:`
        `material: WHEAT_SEEDS`
        `natural: false`
      `komugi:`
        `material: WHEAT`
        `natural: false`
      `pickaxe:`
        `material: WATER_BUCKET`
        `natural: false`
      `oak:`
        `material: OAK_LOG`
        `natural: false`

    `# 基本料金`
    `cost: 50.0`
    
    `# デフォルトモード`
    `default-mode: "normal"`

    `# 通常演出`
    `effect:`
      `duration: 80`
      `change-interval: 5`
      `sound: "ITEM_BONE_MEAL_USE"`
      `win-sound: "ENTITY_PLAYER_LEVELUP"`
      `reel-speed: [5, 5, 5]`
      `reel-stop-ticks: [40, 60, 80]`
    
    `# カスタム演出`
    `custom-effects:`
      `seeds:`
        `description: "a"`
        `chance: 10.0`
        `modes: [normal]`
        `steps:`
          `step1:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [random, random, random]`
          `step2:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT_SEEDS, random, random]`
          `step3:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT_SEEDS, WHEAT_SEEDS, random]`
          `step4:`
            `delay: 1`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT_SEEDS, WHEAT_SEEDS, WHEAT_SEEDS]`

      `hoe:`
        `description: "b"`
        `chance: 2.5`
        `modes: [normal]`
        `steps:`
          `step1:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [random, random, random]`
          `step2:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WOODEN_HOE, random, random]`
          `step3:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WOODEN_HOE, WOODEN_HOE, random]`
          `step4:`
            `delay: 1`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WOODEN_HOE, WOODEN_HOE, WOODEN_HOE]`

      `weat:`
        `description: "c"`
        `chance: 1.5`
        `modes: [normal]`
        `steps:`
          `step1:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [random, random, random]`
          `step2:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT, random, random]`
          `step3:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT, WHEAT, random]`
          `step4:`
            `delay: 1`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WHEAT, WHEAT, WHEAT]`

      `water:`
        `description: "d"`
        `chance: 1.5`
        `modes: [normal]`
        `steps:`
          `step1:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [random, random, random]`
          `step2:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WATER_BUCKET, random, random]`
          `step3:`
            `delay: 5`
            `repeat: 5`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WATER_BUCKET, WATER_BUCKET, random]`
          `step4:`
            `delay: 1`
            `sound: "ITEM_BONE_MEAL_USE"`
            `items: [WATER_BUCKET, WATER_BUCKET, WATER_BUCKET]`

    `modes:`
      `normal:`
        `cost-multiplier: 1.0`
        `prize-multiplier: 1.0`
        `message: "§7[通常モード]"`

    `prizes:`
      `"WOODEN_HOE-WOODEN_HOE-WOODEN_HOE":`
        `money: 500.0`
        `message: "§6§lクワ揃い！"`
        `mode-change: "normal"`
      
      `"WHEAT_SEEDS-WHEAT_SEEDS-WHEAT_SEEDS":`
        `money: 350.0`
        `message: "§a§l種揃い！"`
        `mode-change: "normal"`
      
      `"WHEAT-WHEAT-WHEAT":`
        `money: 100.0`
        `message: "§e§l小麦揃い！"`
        `mode-change: "normal"`
      
      `"WATER_BUCKET-WATER_BUCKET-WATER_BUCKET":`
        `money: 100.0`
        `message: "§b§l水バケツ揃い！"`
        `mode-change: "normal"`