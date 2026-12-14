> **⚠️ 開発メモ（Dev Notes）**
> このページは利用者向けドキュメントではなく、実装の設計判断・内部アーキテクチャ・既知の制限事項を記録した開発者向けメモです。使い方を知りたい方は [Home](Home) を参照してください。内容は開発の進行に伴って変わります。

---

## 開発環境

- テンプレート：[jaredlll08/MultiLoader-Template](https://github.com/jaredlll08/MultiLoader-Template)（26.3 ブランチ）
- Gradle 9.9.4 / Fabric Loom 1.20.2 / NeoForge ModDevGradle 2.0.150
- ブランチはバージョンごと（`26.3`）。`main` は最新バージョンと同じ内容

### Gradle は Java 25 で動かす

Fabric Loom 1.20 は **Gradle 自体を Java 25 以上で実行すること** を要求する（ビルド対象の toolchain だけでなく、Gradle デーモンの JVM も 25 が必要）。Java 17 などで動かすと次のエラーで失敗する。

```
Dependency requires at least JVM runtime version 25. This build uses a Java 17 JVM.
```

`gradle/gradle-daemon-jvm.properties` に `toolchainVersion=25` を置いて、デーモンの JVM を指定している。PC ごとのパスを書かずに済むので、リポジトリに含めてよい。

IntelliJ IDEA では、Settings → Build Tools → Gradle → **Gradle JVM** を Java 25 にする（`.idea/` はコミットしないので PC ごとに設定が必要）。

### よく使うタスク

| タスク | 内容 |
|---|---|
| `./gradlew build` | 両ローダーの jar を作る（`fabric/build/libs/`、`neoforge/build/libs/`） |
| `./gradlew :fabric:runClient` | Fabric でクライアントを起動（作業フォルダ `fabric/runs/client`） |
| `./gradlew :neoforge:runClient` | NeoForge でクライアントを起動（作業フォルダ `neoforge/runs/client`） |

## アーキテクチャ概要

```
common/    ローダー非依存のコード（バニラ + NeoForm のみに依存）
fabric/    Fabric のエントリポイントと IPlatformHelper 実装
neoforge/  NeoForge のエントリポイントと IPlatformHelper 実装
```

`com.ookasamoti.iroha` 以下：

| パッケージ | 内容 |
|---|---|
| `Iroha` | 共通エントリポイント（ローダーのイベントからここを呼ぶ） |
| `registry` | 全レジストリ登録。`IrohaRegistration.register(registryKey)` を Fabric は初期化時に、NeoForge は `RegisterEvent` から呼ぶ |
| `network.IrohaPayloads` | 全パケットとハンドラの一覧。各ローダーはこの一覧を登録するだけ |
| `platform` | ローダー依存の処理（パケット送信）。`ServiceLoader` で実装を差し替える |
| `blockbrush` | 旧 Kasuri（ブロックブラシ / ブロックボックス） |
| `colorpalette` | 旧 Collarpallet + パレットブロック |
| `mixin` | 全 Mixin（common の `iroha.mixins.json`） |

パケットを追加するときは `IrohaPayloads.SERVERBOUND` / `CLIENTBOUND` に1行足せば、両ローダーで登録される。クライアント向けハンドラはメソッド参照ではなくラムダで書く（ラムダの中身は実行されるまでクラスを読み込まないので、専用サーバーでクライアント専用クラスを読み込まずに済む）。

### ローダー差分を Mixin に寄せた箇所

Fabric API のイベントに依存していた処理のうち、両ローダーで同じ動きにできるものは共通 Mixin にした。

| 旧実装 | 現在 |
|---|---|
| `ClientHotbarScrollEvents`（ホットバーのホイール操作） | `MouseHandlerMixin` |
| `LevelRenderEvents.BEFORE_GIZMOS`（パレットの面ハイライト描画） | `GameTestBlockHighlightRendererMixin` |
| access widener で開けていた private メンバー | `SpriteContentsAccessor` / `DisplayAccessor` / `BlockDisplayAccessor` |

`MenuType` のコンストラクタだけは非公開型を引数に取るため Mixin で扱えない。NeoForge 本体と Fabric API の両方が実行時には既に公開しているので、common のコンパイル用に `META-INF/accesstransformer.cfg` を置いている。

## ブロックブラシ / ブロックボックス

### クライアント主導の操作

塗り替え・設置はクライアントが主導する。`MinecraftMixin` でツールを持っているときのバニラの `startUseItem` / `startAttack` / `continueAttack` / `pickBlockOrEntity` を横取りし、クロスヘアの先の座標をサーバーへ送る（`BrushPaintPayload` / `BoxPlacePayload`）。

- ブロックブラシは毎 tick 呼ばれる（バニラの `rightClickDelay` を設定しないため）。押したまま視点を動かすと、なぞったブロックを連続で塗れる。同じボタンが前の tick から押され続けているかを `continueAction` で判定し、同じ座標への連続送信を省く
- ブロックボックスは置くたびに `rightClickDelay = 4` にして、通常のブロックと同じ間隔で連続設置する。詳しくは [Block Box Placement](Block-Box-Placement) を参照

サーバー側（`BlockBrushPainter`）では必ず次を確認する：メインハンドにツールを持っている、`canUseGameMasterBlocks()`（クリエイティブ + OP）、手の届く範囲、`mayInteract`。

### パレット

`BrushPalette`（27マス + 選択位置）をデータコンポーネント `iroha:brush_palette` としてツールに持たせる。マスはブロックアイテムへの参照だけで、プレイヤーのインベントリとアイテムをやり取りすることはない。

- 画面（`BrushPaletteMenu`）のパレット側は `GhostSlot`。クリックでコピーするだけで、カーソルのアイテムは消費しない
- 開いている間は、編集中のツール自体を動かせない（数字キーでの入れ替えも禁止）
- 状態を覚えた登録（ブロックボックス）は `iroha:palette_state` コンポーネントを持ち、アイテムモデルを `iroha:palette_entry`（`BlockStateItemModel`）に差し替えてブロックの見た目で描画する

### 形の対応付け

詳しくは [Block Variant Resolution](Block-Variant-Resolution) を参照。

ブロックブラシの「同じ形のブロックを探す」処理は、次の順で行う。

1. バニラの `BlockFamilies` から、素材ブロックの同じ形のバリアントを探す
2. 見つからなければ、ID の命名規則（`<素材>_stairs` など）で探す。素材 ID から `_planks` / `_wool` / `_block` や末尾の `s` を外した名前も試す（`stone_bricks` → `stone_brick_stairs`）

逆向き（階段 → 素材）の `findBase` は、ファミリーの逆引きを先に試し、命名規則で見つけた候補は「そこから `findVariant` すると元のブロックに戻る」場合だけ採用する（存在しない ID が空気になる問題も、これで除外できる）。

### 表示ブロックのピック

カラーパレットの表示ブロック（`block_display`）をピックしたときは、エンティティ ID を `BrushPalettePayloads.PickDisplay` で送る。サーバーは `isWithinEntityInteractionRange` で距離を確かめ、表示しているブロックの状態を実ブロックのピックと同じ `select` に渡す。

このとき `BlockBoxPlacer.entry` には `inWorld = false` を渡し、その座標のブロックエンティティ（旗の模様など）を読まないようにしている。表示ブロックの位置にたまたま実在する別のブロックの情報を取り込まないため。

## カラーパレット

### 生成の流れ

1. パレットブロックの画面で「生成」を押す
2. **クライアント** が対象ブロックを列挙し、各ブロックのモデルの6面のテクスチャから平均色を求める（`TextureColorAnalyzer`）。リソースパックの見た目を反映するため、色解析はクライアントでしか行えない
3. 解析結果を `GeneratePalettePayload` でサーバーへ送る
4. **サーバー** が配置を計算し、`block_display` を生成して `ColorPaletteSavedData`（ディメンションごとの永続データ）に記録する
5. 面ハイライトの位置を全プレイヤーへ同期する（`SyncHighlightsPayload`）

「完了」での並べ直しは、記録しておいた色データを使うので、クライアントでの再解析は不要。

### 色の解析

詳しくは [Texture Color Analysis](Texture-Color-Analysis) を参照。

- テクスチャの1フレーム目について、完全に透明なピクセルを除いた平均色を取る（半透明は不透明として扱う）
- tint のある面（草・葉など）は、`BlockColors` の tint を掛けてから使う
- 6面でテクスチャが複数ある場合は、テクスチャごとに1件ずつ作る（`multiFace`）。このときハイライトする面の方向も記録する
- 「全面同一テクスチャのみ」は、テクスチャが1種類で、かつ6面すべてに面があるものを残す

### 配置

`PaletteLayout` が HSV を座標に変換する。

- 角度 = 色相（北 = 0、上から見て時計回り）、半径 = 彩度 × 彩度スケール、高さ = 明度 × 明度スケール
- 原点の3ブロック上が明度 0
- 座標は小数点2桁に丸める

`PalettePlacementResolver` が重複を解決する。

1. 座標が完全に一致したもの同士は、評価した面の色と6面平均色の差が最も小さい（＝最も均一な）ものだけ残す。align に関係なく常に行う
2. align = true のときは、整数座標に揃える。同じマスに来たものはマス中心に最も近いものが取り、残りは周囲26マスへ、本来の座標に近い順でずらす。空きが無ければ捨てる

### ブロックディスプレイを実ブロックのように扱う

`BlockDisplayPickMixin`（`Entity` が対象。`Display.BlockDisplay` ではこれらのメソッドがオーバーライドされていないため、`instanceof` で絞り込む）：

- `isPickable()` を true にして、クロスヘアの対象にする
- `getPickResult()` で、表示しているブロックのアイテムを返す
- `makeBoundingBox(Vec3)`（当たり判定を作る処理）を、位置からフルブロック分の AABB を作るものに差し替える

当たり判定を作る処理を差し替えるのは、`refreshDimensions()` をサーバーで呼んでも、ネットワーク経由で作り直されるクライアント側のエンティティには反映されないため。当たり判定は位置が変わったとき（`setPos`）に作られてフィールドに保持されるので、取得（`getBoundingBox()`）のたびには計算しない。エンティティ座標はセル中心に置き、`Transformation` の平行移動で見た目を角に合わせている（あわせて 0.9 倍に縮小して、境界を見やすくしている）。

### 対象ブロックの判定

`BlockEligibility` と `PaletteFilter` で判定する。

- 操作判定（outline shape）がフルキューブ。衝突判定は見ないので、泥やハチミツブロックも入る
- タグ `iroha:excluded_from_palette` を除外
- ブロックエンティティ：`EntityBlock` を除外（設定 OFF のとき）
- クリエイティブブロック：破壊時間が負（壊せない）か、タグ `iroha:creative_only` のものを除外（設定 OFF のとき）

### 権限

パケットはクライアントから任意に送れるため、サーバー側で必ず確認する：`canUseGameMasterBlocks()`、チャンクが読み込まれている、手の届く範囲（`isWithinBlockInteractionRange(pos, 4.0)`）、その座標が本当にパレットブロックである。

## Iroha の無いサーバーへの接続

クライアントだけに Iroha を入れて、Iroha の無いサーバーに接続しても困らないようにしている。判定は `IrohaPayloads.serverHasIroha()`（接続先が Iroha の通信を受け付けるか。Fabric は `ClientPlayNetworking.canSend`、NeoForge は `hasChannel`）。

| 対策 | 理由 |
|---|---|
| NeoForge の通信の登録を `optional()` にする | 必須の通信があると、NeoForge はそれを持たないサーバーへの接続を拒否する（バニラのサーバーも含む） |
| 送信は `IrohaPayloads.sendToServer` を通し、接続先に Iroha が無ければ送らない | 相手が知らない通信を送らないため |
| 接続先に Iroha が無ければ、追加アイテムをクリエイティブインベントリに出さない | 相手の知らないアイテムを取り出すと、サーバーがそのアイテムを読めずに接続が切れる |
| 接続先に Iroha が無ければ、ブロックディスプレイを選べるようにしない（`BlockDisplayPickMixin`） | サーバーの装飾用のブロックディスプレイが選べるようになり、その奥のブロックを壊したり置いたりできなくなるため |
| 切断時にハイライトを消す（`ClientHighlightState.clear`） | 残すと、次に入ったワールドやサーバーの同じ座標に枠が描かれる |

ブロックやアイテムの登録（ID）は、クライアントだけにあっても問題ない。Iroha の分はバニラの後ろに追加されるのでバニラの ID はずれず、NeoForge・Fabric の登録の同期は、サーバーにあってクライアントに無いものだけを問題にする。

## 既知の制限事項

- 色解析は各面のモデルで最初に使われているテクスチャだけを見る。重ね描き（草ブロックの側面のオーバーレイなど）は考慮しない
- 「ブロックを設置」は常にグリッドに揃えた位置に置く（パレットの「グリッドに揃える」の設定は使わない）
