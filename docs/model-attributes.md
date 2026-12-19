# industrial-cell-cpp モデル属性の最小設計メモ

結論は「属性は載せる。ただし描画用ジオメトリに全部くっつけず、参照でつなぐ」。

## 層と所有関係

```text
MeshAsset        形そのもの。複数インスタンスで共有する
  ├─ Geometry    頂点・法線・UV・インデックス、ローカルAABB
  └─ MaterialRef マテリアルへの参照（実体は別テーブル）

SceneNode        シーン内の「置かれた部品」。親子階層と変換を持つ
  ├─ meshId          → MeshAsset
  ├─ transform       親に対する位置・回転・スケール
  ├─ semanticId      → SemanticProps（無い部品は無しでよい）
  └─ collisionId     → CollisionProxy（無い部品は無しでよい）

SemanticProps    「何であるか」。描画は読むだけ
ViewState        「今どう見せるか」。保存データと混ぜない
```

同じ形状を10個置いてもジオメトリは1つで、違うのは SceneNode（配置）と
SemanticProps（意味）だけ、という形にする。柵・コンベアの脚・
ロボットリンクの繰り返しで効いてくる。

## 最小の型（C++17、GLM前提）

```cpp
using MeshId     = std::uint32_t;
using NodeId     = std::uint32_t;
using MaterialId = std::uint32_t;

struct Geometry {
    std::vector<Vertex> vertices;       // position / normal / uv
    std::vector<std::uint32_t> indices;
    Aabb localBounds;                   // カリング・ピッキングの一次判定用
};

struct MeshAsset {
    MeshId id;
    std::string sourceName;             // 由来（ファイル名・生成手順）。デバッグ用
    Geometry geometry;
    MaterialId material;
};

struct Transform {
    glm::vec3 position{0.0f};
    glm::quat rotation{1.0f, 0.0f, 0.0f, 0.0f};
    glm::vec3 scale{1.0f};
};

enum class PartKind {
    Unknown, RobotLink, Workpiece, Fixture, Conveyor,
    MachineTool, SafetyFence, EndEffector, Floor, Other
};

struct SemanticProps {
    std::string partName;                       // 表示名・部品名
    PartKind kind = PartKind::Unknown;
    std::optional<std::string> materialSpec;    // 材質名（表示用マテリアルとは別物）
    std::optional<float> massKg;                // 不明は nullopt（0で埋めない）
    std::vector<NodeId> relatedNodes;           // 関連する部品への参照
    // 取り込み元メタデータは型付き項目に昇格するまで文字列のまま退避し、
    // 出典を添える。判定ロジックは読まない。
    std::map<std::string, std::string> importedMeta;
};

struct SceneNode {
    NodeId id;
    std::optional<NodeId> parent;
    std::string name;
    Transform transform;                        // 親に対する相対変換
    std::optional<MeshId> mesh;
    std::optional<SemanticProps> semantic;
    std::optional<CollisionProxy> collision;    // AABB/OBB/簡易形状
};

struct ViewState {                              // ノードIDをキーに別テーブルで持つ
    bool visible = true;
    bool selected = false;
    std::optional<glm::vec3> colorOverride;     // ハイライト表示など
};
```

## 守るルール

1. **選択・表示/非表示・色上書きを MeshAsset / SemanticProps に入れない。**
   表示都合で保存データが汚れる。ViewState はセッション限りでよい。
2. **不明値は 0 や空文字で埋めない。** `std::optional` で「無い」を表す。
   質量 0kg と質量不明はまったく違う。
3. **意味の判定は SemanticProps だけを見る。** 描画コードが色などから
   意味を推論しない。逆に属性側は VAO/VBO のような GL オブジェクトを
   知らない。
4. **IDは安定させる。** 名前は変わりうるので参照は ID で持ち、
   名前は表示用に留める。関連部品・親子はすべて ID 参照。
5. **単位と座標系を最初に1行で決めて書く。** 例:「長さは m、右手系、
   Y-up」。ここが曖昧だと属性の数値が全部信用できなくなる。
6. **汎用プロパティ袋（`map<string, variant>`）を主役にしない。**
   よく使う項目は型付きフィールドにし、袋は取り込みメタデータの
   退避先だけにする。

## カリキュラムへの載せ方

| 回 | 入れるもの |
|---|---|
| 第8回 マイルストーン1 | `SceneNode` の素朴版（名前・変換・色）だけでよい |
| 第9回 メッシュ抽象化 | `MeshAsset` / `Geometry` 分離、ローカルAABB |
| 第10回 モデル読込 | `sourceName` と `importedMeta` への退避 |
| 第12回 マテリアル | `MaterialId` 参照化（材質名 `materialSpec` と混同しない） |
| 第16回 マイルストーン2 | 同一メッシュ複数配置＝インスタンス共有の実感 |
| 第33回 シーングラフ | 親子変換の確定、関節はノード変換の更新として表現 |
| 第34回 軌道追従 | ロボット先端が目標軌道を追う動きと属性参照 |

今すぐ全部作る必要はない。第8回で「名前と変換を持つ置かれた部品」を
分けておけば、残りは参照を1本ずつ足すだけで育つ。最初に避けるべきは
「頂点配列を持つクラスに選択フラグと材質名を全部入れる」ことだけ。

## 未決定

- 長さの単位（mm か m か）と up 軸
- `PartKind` の粒度
- 部品同士の関係を `relatedNodes` の参照リストで済ますか、
  独立オブジェクトにするか
