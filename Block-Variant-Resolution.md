> **⚠️ 技術メモ**
> このページは [ブロックブラシ](Block-Brush) が「同じ形のブロック」を見つける仕組みを説明する開発者向けの資料です。使い方は [Block Brush](Block-Brush) を参照してください。

# ブロック派生の解決 (Block Variant Resolution)

ブロックブラシで **深層岩の丸石** を選び、**オークの階段** を塗ると、**深層岩の丸石の階段** になります。

このとき必要になるのが「ある素材ブロックの、ある形のバリアント（派生）はどのブロックか」を求める処理です。逆に、ピックや塗り戻しでは「このバリアントの素材ブロックはどれか」（深層岩の丸石の階段 → 深層岩の丸石）を求めます。

実装：`blockbrush/item/BlockBrushPainter`（`findVariant` / `findBase` / `createReplacement`）

## 用語

| 用語 | 意味 | 例 |
|---|---|---|
| 素材ブロック（ベース） | バリアントの元になる普通のブロック | `oak_planks`、`cobbled_deepslate`、`white_wool` |
| 形（シェイプ） | 下表のブロッククラス | 階段 = `StairBlock` |
| バリアント（派生） | 素材ブロックの、ある形のブロック | `cobbled_deepslate_stairs` |

## 対象の形

形はブロックの **クラス** で判定します。ID の名前ではなく `instanceof` で見るので、Mod のブロックでも、バニラのクラスを継承していれば同じ形として扱われます。

一覧は上から順に調べ、最初に当てはまった形をそのブロックの形とします。壁の松明（`WallTorchBlock`）は松明（`TorchBlock`）を継承しているので、子クラスを先に並べています。派生を探すときも「その形のクラスのインスタンスか」ではなく「そのブロックの形（最初に当てはまった形）が一致するか」で比べるので、松明を探して壁の松明を拾うことはありません。

| クラス | 形 | ID の接尾辞 |
|---|---|---|
| `StairBlock` | 階段 | `_stairs` |
| `SlabBlock` | ハーフブロック | `_slab` |
| `WallBlock` | 塀 | `_wall` |
| `FenceBlock` | フェンス | `_fence` |
| `FenceGateBlock` | フェンスゲート | `_fence_gate` |
| `TrapDoorBlock` | トラップドア | `_trapdoor` |
| `BasePressurePlateBlock` | 感圧板（重量感圧板を含む） | `_pressure_plate` |
| `ButtonBlock` | ボタン | `_button` |
| `IronBarsBlock` | 板ガラス・鉄格子 | `_pane`、`_bars` |
| `CarpetBlock`、`MossyCarpetBlock` | カーペット（淡いモスのカーペットを含む） | `_carpet` |
| `ShelfBlock` | 棚 | `_shelf` |
| `StandingSignBlock` | 看板 | `_sign` |
| `WallSignBlock` | 壁の看板 | `_wall_sign` |
| `CeilingHangingSignBlock` | 吊り看板 | `_hanging_sign` |
| `WallHangingSignBlock` | 壁の吊り看板 | `_wall_hanging_sign` |
| `WallTorchBlock` | 壁の松明 | `_wall_torch` |
| `TorchBlock` | 松明 | `_torch` |
| `LanternBlock` | ランタン | `_lantern` |
| `ChainBlock` | 鎖 | `_chain` |
| `CopperBulbBlock` | 銅の電球 | `_bulb` |
| `WaterloggedTransparentBlock` | 銅の格子 | `_grate` |
| `LightningRodBlock` | 避雷針 | `_lightning_rod` |

次のものは対象外です。

- ドア（`DoorBlock`）：2マスで1つのブロックなので、そもそも塗り替えの対象外
- 銅のチェスト・銅のゴーレム像：ラージチェストのつながりや、ゴーレムへの変化など、ブロックごとの仕組みが絡むため
- 素材が決まらないもの（松明・魂の松明・魂のランタン）：形としては扱う。ピックすると自分自身が登録され、同じ形同士や、素材から決まる派生（銅ブロック → 銅の松明）への塗り替えはできる

## 素材 → バリアント（`findVariant`）

「素材ブロック `base` の、形 `shape` のブロック」を、次の順で探します。

### 1. 個別の対応表

ID の名前から素材がわからないバニラのブロックは、対応表（`EXTRA_BASES`）で直接対応付けています。

| 派生 | 素材 |
|---|---|
| 銅の鉄格子・鎖・ランタン・電球・格子・避雷針（各8種） | 同じ酸化段階・錆止めの有無の銅ブロック |
| ランタン（`lantern`） | 鉄ブロック |
| 重量感圧板（重） | 鉄ブロック |
| 重量感圧板（軽） | 金ブロック |

銅は、酸化段階（無し・軽度・中度・重度）と錆止めの有無で8種あります。バニラの `WeatheringCopperCollection`（銅ブロック一式をまとめたもの）を `zipApply` で銅ブロックの一式と突き合わせ、同じ段階のもの同士を対応付けます。

- 例：`waxed_exposed_copper_lantern` ↔ `waxed_exposed_copper`
- 例：`lightning_rod` ↔ `copper_block`（ID に `copper` を含まないので、名前からは求められない）

### 2. バニラのブロックファミリー

Minecraft には、レシピやモデルのデータ生成用に、素材ブロックとそのバリアントの対応表 `BlockFamilies` があります。

```java
// net.minecraft.data.BlockFamilies（抜粋）
COBBLED_DEEPSLATE = familyBuilder(Blocks.COBBLED_DEEPSLATE)
    .slab(Blocks.COBBLED_DEEPSLATE_SLAB)
    .stairs(Blocks.COBBLED_DEEPSLATE_STAIRS)
    .wall(Blocks.COBBLED_DEEPSLATE_WALL)
    ...
```

`BlockFamilies.getFamily(base)` で素材ブロックのファミリーを取り、そのバリアントの中から `shape` のクラスに当てはまるブロックを返します。バニラのブロックはほぼこれで見つかります。

### 3. ID の命名規則

ファミリーに無いブロック（主に Mod のブロックや、色付きの板ガラス・カーペットなど）は、ID の名前から推測します。素材ブロックの ID から次の名前を作り、それぞれに形の接尾辞を付けた ID のブロックが存在して、かつ形のクラスが合えば採用します。

| 試す名前 | 例：素材 → バリアント |
|---|---|
| ID そのもの | `red_stained_glass` → `red_stained_glass_pane` |
| `_planks` / `_wool` / `_block` を外した名前 | `oak_planks` → `oak_fence`、`white_wool` → `white_carpet` |
| 末尾の `s` を外した名前 | `stone_bricks` → `stone_brick_stairs`、`nether_bricks` → `nether_brick_fence` |

棚はバニラのブロックファミリーに入っていないので、必ずこちらで見つかります（`oak_planks` → `oak_shelf`、`crimson_planks` → `crimson_shelf`）。鉄の鎖・鉄格子（`iron_block` → `iron_chain`、`iron_bars`）や、銅の松明（`copper_block` → `copper_torch`）もこちらです。

形に接尾辞が複数ある場合（鉄格子の `_pane` と `_bars`）は、すべて試します。

名前空間（`minecraft:`、Mod ID）は素材ブロックと同じものを使います。

### 4. 同じ素材のブロック

ここまでで見つからなければ、**同じ素材** とみなすほかのブロックについて、1〜3 を繰り返します（`MATERIAL_GROUPS`）。

銅は、銅ブロック・切り込み入りの銅・模様入りの銅の3つに分かれていて、派生ブロックもばらばらにぶら下がっています（ランタン・鎖・鉄格子・電球・避雷針・ドア・トラップドアは銅ブロック、階段・ハーフブロックは切り込み入りの銅）。そこで、同じ酸化段階・錆止めの有無の3つを1つの素材としてまとめ、どれを選んでもすべての派生に塗れるようにしています。

- 例：銅ブロックでオークの階段を塗る → 切り込み入りの銅の階段
- 例：模様入りの銅でランタンを塗る → 銅のランタン
- 例：錆止めした酸化した銅ブロックでオークのハーフブロックを塗る → 錆止めした酸化した切り込み入りの銅のハーフブロック

ピック（バリアント → 素材）は変わりません。切り込み入りの銅の階段をピックすると、切り込み入りの銅が登録されます。

## バリアント → 素材（`findBase`）

ピック（ブロックブラシは素材で登録する）と、左クリックの塗り戻し（直前に塗り替えた素材を覚える）で使います。

1. ブロックが上表の形でなければ、そのまま素材とみなす
2. **逆引き表** を引く。個別の対応表と、全ファミリーのバリアントのうち上表の形のものから「バリアント → 素材」の表を、最初に使うときに一度だけ作っておく（`VARIANT_BASES`）
3. 見つからなければ命名規則で推測する。ID から形の接尾辞（複数あればそれぞれ）を外した名前 `name` について、次の候補を試す
   - `name`、`name + s`、`name + _planks`、`name + _wool`、`name + _block`
   - 例：`cherry_stairs` → `cherry_planks`、`stone_brick_stairs` → `stone_bricks`

命名規則で見つけた候補は、次の両方を満たす場合だけ採用します。

- **フルブロックである**（操作判定がフルキューブ）。素材（板材・羊毛・石レンガなど）はどれもフルブロックだが、名前が同じ植物などはそうではない。例：`bamboo_shelf` の候補は `bamboo`（竹の植物）が先に来るが、フルブロックではないので飛ばし、`bamboo_planks` を採用する。存在しない ID は空気として返ってくるので、それもここで除外される
- **その候補から `findVariant` すると元のブロックに戻る**。名前が偶然一致しただけの別ブロックを素材と取り違えないため

どれでも見つからなければ、ブロック自身を返します。

## 塗り替えの組み立て（`createReplacement`）

塗り替え先 `target`（ワールドのブロック）と、塗るブロック `source`（パレットで選択中）から、置くブロックの状態を作ります。

```
targetShape = target の形（無ければ null）
sourceShape = source の形（無ければ null）

置くブロック =
  targetShape が null           → source そのもの（普通のブロックを塗る）
  targetShape == sourceShape    → source そのもの（階段を階段で塗る）
  それ以外                       → findVariant(source, targetShape)（階段を素材ブロックで塗る）
```

最後に、塗り替え前と後の **輪郭**（照準を合わせたときに枠で囲まれる形）を比べ、違えば塗り替えません（`hasSameShape`）。対応する形のブロックが見つからなかったときに、植木鉢でフルブロックを塗ったり、フルブロックで植木鉢を塗ったりしないためです。

- 輪郭は周りのブロックを考えずに取る（フェンスのつながりなどは含めない）
- フルブロックと、1px 低いブロック（土の道、耕地）は同じ形とみなす
- ソウルサンドや泥は、当たり判定は低いが輪郭はフルブロックなので、フルブロックとして扱う

深層岩の丸石でオークの階段を塗る場合：

1. `targetShape` = `StairBlock`、`sourceShape` = null
2. `findVariant(cobbled_deepslate, StairBlock)` → ファミリーから `cobbled_deepslate_stairs`
3. 塗り替え先の状態を、**同じ名前のプロパティ** に1つずつ写す（`facing`、`half`、`shape`、`waterlogged` など）。値が受け付けられないプロパティは既定値のまま
4. `Block.updateFromNeighbourShapes` で、周囲に合わせて形を更新する（階段の角の形、フェンス・塀・板ガラスのつながりなど）
5. 設置する。塗り替え前と後のブロックが **同じ種類のブロックエンティティ** を持つ場合（棚 → 棚、看板 → 看板）は、中身（棚のアイテム、看板の文字など）を引き継ぐ
   - 塗り替え前のブロックエンティティのデータを保存し、`UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS` を付けて置き換える（コンテナを取り除くときの、中身をばらまく処理を飛ばす）
   - 新しいブロックエンティティにデータを読み込ませ、クライアントへ同期する

次の場合は何もしません。

- 塗り替え先が空気
- 置くブロックが見つからない（その素材に、その形のバリアントが無い）
- 置くブロックが塗り替え先と同じ
- 塗り替え先か置くブロックが、2マスで1つのブロック（ドア・ベッド・背の高い植物。`DOUBLE_BLOCK_HALF` / `BED_PART` プロパティで判定）

### 塗り戻し（左クリック）

右クリックで塗るたびに、塗り替える前のブロックの **素材**（`findBase`）をプレイヤーごとに覚えておき、左クリックではそれを `source` として同じ処理を行います。素材で覚えるので、オークの階段を塗ったあとなら、階段でもハーフブロックでもオークで塗り戻せます。

塗り戻しでは、形のあるブロックで普通のブロックを塗る組み合わせ（`targetShape` が null で `sourceShape` がある）を禁止しています。

## 制限事項

- ファミリーにも命名規則にも当てはまらない Mod のブロックは、別の形に変換できない（同じ形同士、普通のブロック同士の塗り替えはできる）
- ファミリーの逆引きは、同じブロックが複数のファミリーに入っている場合、最初に見つかったものを使う
- 形はクラスで判定するので、バニラのクラスを継承していない Mod の階段などは「形が無い普通のブロック」として扱われる

## 関連ページ

- [Block Brush](Block-Brush) — ブロックブラシの使い方
- [Development Notes](Development-Notes) — 全体の実装
