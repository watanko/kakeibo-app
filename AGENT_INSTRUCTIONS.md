# CSV → JSON 変換指示書

eナビ等のクレジットカード明細 CSV を、`schema/kakeibo-report.schema.json` に準拠した JSON レポートに変換する手順。

---

## 入力

CSV ファイル（eナビ形式）。カラム構成:

```
"利用日","利用店名・商品名","利用者","支払方法","利用金額","手数料/利息","支払総額","N月支払金額","N月繰越残高","新規サイン"
```

- 文字コード: Shift_JIS または UTF-8 (BOM付き)
- 日付形式: `YYYY/MM/DD`
- 金額: 整数（カンマなし）
- 補足行: 利用日が空の行は前行の補足情報（為替レート等）。**スキップすること**

---

## 出力

`json/report-YYYYMM.json` に保存する。ファイル名の YYYYMM は集計期間の年月。

---

## 変換手順

### Step 1: CSV の前処理

1. BOM を除去する
2. 利用日が空の行（補足行）を除外する
3. 各行から `利用日`, `利用店名・商品名`, `利用金額` を抽出する
4. 日付を `YYYY/MM/DD` → `YYYY-MM-DD` (ISO 8601) に変換する

### Step 2: metadata の構築

```json
{
  "periodStart": "利用日の最小値 (YYYY-MM-DD)",
  "periodEnd": "利用日の最大値 (YYYY-MM-DD)",
  "billingDate": "判明していれば請求日。不明なら省略",
  "source": "eナビ クレジットカード",
  "currency": "JPY"
}
```

- `periodStart` / `periodEnd` は CSV 内の利用日の実際の範囲から算出する
- CSV ファイル名に請求月の情報がある場合（例: `enavi202601`）、それを billingDate の参考にする

### Step 3: 店名の正規化

CSV の店名は半角カナや略称が多い。以下のルールで正規化する:

| CSV の表記例 | 正規化後 |
|---|---|
| `ﾗｲﾌﾜｶﾏﾂｶﾜﾀﾞｴｷﾏｴﾃﾝ` | ライフ若松河田駅前店 |
| `ﾛ-ｿﾝ` | ローソン |
| `ﾀﾞｲｿ-/NFC`, `ﾀﾞｲｿ-` | ダイソー |
| `AMAZON.CO.JP` | AMAZON.CO.JP（そのまま） |
| `APPLE COM BILL` | Apple |
| `ﾋﾞﾂｸｶﾒﾗ ｼﾝｼﾞﾕｸﾋｶﾞ`, `ビックカメラ新宿東口店` | ビックカメラ新宿東口 |

**ルール:**
- 半角カナ → 全角カナに変換
- 同一店舗の表記揺れ（半角/全角、NFC有無など）は統合する
- 英字の店名はそのまま維持してよい
- 店名末尾の「店」は任意（あってもなくてもよい）

### Step 4: カテゴリ分類

各利用明細を以下の `categoryType` enum に基づいてカテゴリに分類する。

#### categoryType → 分類基準

| type | name（表示名例） | 分類基準 |
|---|---|---|
| `grocery` | スーパー | ライフ、マルエツ、サントク、西友、イオン、OK ストア等のスーパーマーケット |
| `convenience` | コンビニ | ローソン、ファミリーマート、セブンイレブン、ミニストップ等 |
| `dining` | 外食 | レストラン、カフェ、ラーメン店、ファストフード（サブウェイ、やよい軒等）、ドトール等 |
| `online_shopping` | Amazon（通販・デジタル） | AMAZON.CO.JP, AMAZON DOWNLOADS, AMZ* で始まる明細。楽天市場、Yahoo!ショッピング等も該当 |
| `electronics` | 家電・ガジェット | ビックカメラ、ヨドバシカメラ、Apple Store 等の家電量販店・メーカー直販 |
| `household` | 日用品・雑貨 | ダイソー、IKEA、ロフト、東急ハンズ、無印良品、ドラッグストア（マツモトキヨシ等）、百貨店（三越伊勢丹等） |
| `telecom` | 通信・サブスク | 携帯キャリア（ドコモ、povo、楽天モバイル等）、音楽/動画サービス（Spotify等）、APPLE COM BILL、Google Play |
| `education` | 大学生協 | 大学生協の購買・食堂（東大生協等） |
| `utility` | 光熱費 | 東京ガス、東京電力、水道局等 |
| `entertainment` | 娯楽 | 映画館（シネマート、TOHOシネマズ等）、遊園地、カラオケ等 |
| `health` | 医療・健康 | 病院、クリニック、薬局（処方箋） |
| `transport` | 交通 | JR、私鉄、タクシー、高速バス、航空券等 |
| `clothing` | 衣類 | ユニクロ、GU、ZARA 等のアパレル |
| `insurance` | 保険 | 生命保険、損害保険等 |
| `tax` | 税金 | 住民税、所得税、固定資産税等 |
| `other` | その他 | 上記に該当しないもの |

**判断に迷う場合:**
- Amazon で購入した物品の詳細は CSV からは判別できない。`AMAZON.CO.JP` はまとめて `online_shopping` とする
- `AMZ*T-JOY` のように Amazon 経由の他サービス購入は、判別可能なら本来のカテゴリ（T-JOY = 映画館 → `entertainment`）にしてもよいが、不明なら `online_shopping` に含める
- ドラッグストアは薬より日用品の購入が多い前提で `household` とする。処方箋薬局は `health`

### Step 5: items の集約

同一カテゴリ内で**正規化後の店名が一致する**明細を集約する:

```json
{
  "name": "ローソン",
  "amount": 9023,    // 全利用の合計金額
  "count": 21,       // 利用回数
  "dates": ["2025-12-03", "2025-12-06", "..."]  // 省略可
}
```

- `amount` = その店舗の全利用金額の合計
- `count` = その店舗の利用回数
- `dates` = 各利用日のリスト（省略可。件数が多い場合は省略してよい）
- `isRecurring` = 毎月定額で発生すると判断できる場合 `true`（後述）

**items 配列は金額降順で並べること。**

### Step 6: isRecurring の判定

以下に該当する item は `"isRecurring": true` を付与する:

- 携帯キャリアの月額料金（ドコモ、楽天モバイル等）
- サブスクリプションサービス（Spotify, APPLE COM BILL, Google Play, Netflix 等）
- 光熱費（東京ガス、東京電力等）
- 保険料

**注意:** povo のデータトッピングは都度課金のため `isRecurring` は付与しない（count > 1 でも定額ではない）。

### Step 7: categories の構築

```json
{
  "name": "スーパー",
  "type": "grocery",
  "amount": 30670,    // items の amount 合計と一致させること
  "items": [...]
}
```

- **categories 配列は金額降順で並べること**
- `amount` は必ず `items[].amount` の合計と一致させる（整合性チェック）
- 利用がない categoryType のカテゴリは作成しない

### Step 8: subscriptions の構築

`isRecurring: true` の item と、明らかにサブスクリプションと判断できる明細から、`subscriptions` 配列を構築する。

```json
{
  "name": "Spotify",
  "amount": 1080,
  "type": "streaming"
}
```

#### subscriptionType → 分類基準

| type | 対象 |
|---|---|
| `mobile` | 携帯キャリア（ドコモ、povo、楽天モバイル、au、ソフトバンク等） |
| `streaming` | 音楽・動画配信（Spotify、Netflix、Amazon Prime Video、Apple Music 等） |
| `app` | アプリ課金（Google Play、APPLE COM BILL、App Store 等） |
| `utility` | 光熱費（ガス、電気、水道） |
| `insurance` | 保険 |
| `membership` | 会員費（ジム、コワーキング等） |
| `other` | 上記に該当しないサブスク |

**注意:**
- povo はデータトッピング（都度課金）だが、毎月発生するため `subscriptions` に含める。金額は当月の合計を記載する
- `subscriptions` 配列は金額降順で並べること

### Step 9: insights の生成

データを分析し、ユーザーに有益なインサイトを 3〜5 件生成する。

#### severity の使い分け

| severity | 用途 | 例 |
|---|---|---|
| `warning` | 注意喚起・改善提案 | 「携帯回線が3契約ある」「コンビニ利用が月30回超」 |
| `info` | 傾向の指摘 | 「最頻利用店はXX」「食費が前月比+20%」 |
| `highlight` | 特筆事項 | 「大型出費あり」「サブスク合計が月1万超」 |

#### インサイト生成の観点

1. **利用頻度の偏り**: 特定店舗の利用回数が突出していないか（例: コンビニ毎日利用）
2. **重複サービス**: 同種のサブスクが複数ないか（例: 携帯回線3つ）
3. **大型出費**: 単価が高い明細の存在（フロントエンドで閾値判定するが、テキストとしても言及する）
4. **カテゴリバランス**: 食費の割合、日用品の突出等
5. **節約ポイント**: 具体的に削減可能な項目

```json
{
  "severity": "warning",
  "title": "携帯回線が3契約",
  "description": "ドコモ(¥2,970)+povo(¥2,200)+楽天モバイル(¥646)＝月¥5,816。統合の余地あり？"
}
```

---

## バリデーション

出力 JSON を以下の観点でチェックすること:

1. **スキーマ準拠**: `schema/kakeibo-report.schema.json` に対して valid であること
2. **金額整合**: 各 category の `amount` が配下の `items[].amount` の合計と一致すること
3. **全明細網羅**: CSV の全行（補足行除く）がいずれかの category.items に含まれていること
4. **日付フォーマット**: すべて `YYYY-MM-DD` (ISO 8601) であること
5. **enum 値**: `type`, `severity` がスキーマ定義の enum に含まれていること
6. **ソート順**: categories, items, subscriptions がそれぞれ金額降順であること

---

## Step 10: index.html の fetch パスを更新する

生成した JSON ファイル名に合わせて `index.html` の fetch パスを書き換える:

```js
// 変更前
const res = await fetch('json/report-202512.json');

// 変更後（例: 2026年1月分）
const res = await fetch('json/report-202601.json');
```

## Step 11: ローカルサーバーを起動してブラウザで開く

```bash
python3 -m http.server 8080 &
open http://localhost:8080
```

`fetch` による JSON 読み込みには HTTP サーバーが必要（`file://` では CORS エラーになる）。
既にポート 8080 が使用中の場合は別のポートを指定する。

---

## 出力例

実際の出力例は `json/report-202512.json` を参照。
