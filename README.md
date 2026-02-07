# kakeibo-app

クレジットカード明細 CSV を可視化する家計簿ダッシュボード。

## 構成

```
kakeibo-app/
├── index.html                          # ダッシュボード（単一HTML）
├── json/
│   └── report-202512.json              # 月次レポートデータ
├── csv/
│   └── enavi202601(1648).csv           # 元データ（eナビ明細）
├── schema/
│   └── kakeibo-report.schema.json      # JSON Schema 定義
└── AGENT_INSTRUCTIONS.md               # CSV→JSON 変換手順（AI エージェント向け）
```

## 使い方

### 1. CSV を `csv/` に入れる

eナビからダウンロードした CSV ファイルを `csv/` ディレクトリに配置する。

### 2. AI エージェントに変換・表示を依頼する

以下をそのまま伝える:

> `csv/` にある CSV を `AGENT_INSTRUCTIONS.md` の手順に従って JSON に変換し、ダッシュボードで表示して。
