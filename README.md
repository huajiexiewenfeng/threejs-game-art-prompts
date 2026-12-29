# 烬关 · Three.js 国风游戏美术提示词

[复制完整提示词](prompts/master.md)　·　[English prompt](prompts/master.en.md)　·　[20 张高清对比图](gallery/README.md)　·　[22 段录像](films/README.md)　·　[下载整套图文](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/jinguan-kit.zip)

**同一个首领，换一套盔甲之后，在一群怪物里还能一眼认出来吗？** 这是我们用 Codex 改《烬关》时，交给 AI 的一道验收题。

[![尸魔统领、恶灵尸王、金龙护体和白麟银焰，四组改版前后对照](assets/cover.jpg)](gallery/README.md)

每组左旧右新。上排用同样的布光和姿态展示模型，下排是战斗中的同一时刻。点开看[统领近景](assets/images/01-lord.png)，再看它[站进怪群之后](assets/images/09-lord-combat.png)。

## 先看三秒实战

![同一次击杀，左侧旧版、右侧新版。统领丢下双刀，装备名称移到两侧。](assets/previews/finale.webp)

看右边的统领。双刀先后落地，背棺里升起五道魂影，手镯和战盔的名字分到两侧。要是铭牌把手里的刀盖住了，就得把落物和死亡动画放到同一段录像里重新调。

[下载 52 秒原速对比](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/01-cave-compare.mp4)　·　[四分之一速看细节](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/02-cave-slow.mp4)　·　[手机竖版](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/05-cave-vertical.mp4)

## 把提示词用到自己的项目

打开已有的 Three.js 游戏工程，把[七节原文](prompts/master.md)交给 Codex 或 Claude Code。只想改一招，选下面一项，替换方括号中的角色和场景。每个分项都有可以直接复制的文本。

| 提示词 | 这轮要解决的问题 | 对照看哪里 |
| --- | --- | --- |
| [01 角色与怪物建模](prompts/01-modeling.md) | 缩到游戏尺寸后，靠什么认出敌人？ | [四将与小怪](gallery/models.md) |
| [02 骨骼与动作](prompts/02-motion.md) | 急停、转身、接翻滚时，手和脚有没有跳？ | [三职原速片](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/06-classes.mp4) |
| [03 技能与特效](prompts/03-skills.md) | 龙、雷、银焰从哪里来，何时消散？ | [五个技能瞬间](gallery/skills.md) |
| [04 受击与死亡](prompts/04-impact.md) | 受击、折膝、松手与刀落地能否连起来？ | [四将实战](gallery/combat.md) |
| [05 装备掉落](prompts/05-loot.md) | 龙消失后，玩家还能找到地上的装备吗？ | [从出刀到掉宝](gallery/finale.md) |
| [06 多 Agent 协作](prompts/06-team.md) | 各组单独通过，合起来会不会互相挡住？ | [同场对照方法](checks.md) |
| [07 视觉验收](prompts/07-review.md) | 怎样确认画面变了，命中和掉落没变？ | [三职业实测](checks.md) |

## 两种特效，两种退场方式

| 白麟第三口银焰 | 天阶完美传奇掉落 |
| --- | --- |
| [![白麟转头前银焰离口](assets/previews/ink.webp)](prompts/03-skills.md) | [![金龙从战甲上方升起，退场后留下宝光](assets/previews/loot.webp)](prompts/05-loot.md) |
| 白麟转头追敌时，余焰沿原来的扇面散开。[看三种方案](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/15-qilin-compare.mp4) | 金龙短暂标记稀有掉落，光丝留下，直到角色捡走战甲。[看实战掉落](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/12-hoard.mp4) |

## 离线看图与复制

下载[图文手册](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/jinguan-kit.zip)，完整解压后打开 `index.html`。按左右方向键切图，选「查看提示词」即可复制对应任务。图包里有 7 段动效预览，高清 MP4 按需单独下载。

## 素材与实测范围

- [高清图包](https://github.com/huajiexiewenfeng/threejs-game-art-prompts/releases/download/v1.0.0/jinguan-images.zip)包含 20 张 1920 × 1080 PNG。模型与首领实战对照 V18 和 V19，技能对照 V15 和 V19。
- [录像目录](films/README.md)标有版本、时长和观察重点。22 段静音 MP4 独立下载。第 22 段是七档品质定点演示，其他录像来自战斗回放。
- [实测记录](checks.md)覆盖战士、法师、道士各 20 波。两版对照了 63,410 步的战斗结果，另查拾取、穿戴和重载。

提示词根据《烬关》的迭代过程整理。这里分享的是提示词、展示图和录像，未附游戏源码、模型工程或玩家存档。
