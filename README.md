# PowerPlatform-PowerAutomate-CSVTable

Power Automate での「 CSV テーブルの作成」の実装例

---

Microsoft Dataverse のテーブルの行を CSV に変換します。Excel で開いても文字化けしないように、先頭に BOM を付けます。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/CsvTable_1_1_0_0.zip` | ソリューション `CsvTable` 1.1.0.0 (アンマネージド)。フロー `CsvTable` とテーブル `Member` |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Solutions/CsvTable_1_0_0_1.zip` | 1.0.0.1。以前のバージョン |
| `Flows/CSVテーブルの作成_20231217083334.zip` | フローに直接書いた JSON を CSV に変換する、最小のサンプル |

## 導入の手順

Microsoft Dataverse のある環境が必要です。Dataverse コネクタはプレミアムコネクタのため、対応するライセンスが必要です。

1. インポート先の環境に、Microsoft Dataverse と Office 365 Outlook の接続を作ります。
2. `Solutions/CsvTable_1_1_0_0.zip` をインポートし、2 個の接続参照に接続を割り当てます。
3. 失敗をメールで受け取る場合は、環境変数 `CSV テーブル 管理者のメール` に宛先を設定します。既定値の `なし` では通知しません。
4. フロー `CsvTable` がオンになっていることを確認します。

## 使い方

フロー `CsvTable` を実行すると、テーブル `Member` の行を最大 100,000 件読み込み、2 とおりの方法で CSV を作成します。結果は、実行の履歴で確認できます。

| アクション | 内容 |
|---|---|
| `CSV_auto` | すべての列を自動で出力した CSV |
| `CSV_manual` | 列と見出しを指定して出力した CSV |
| `件数` | 行の数 |

`CSV_auto` には、パスワードなどの列や、システムが管理する列も出力されます。ファイルとして渡すときは、必要な列だけを指定する `CSV_manual` の方法を使ってください。

### ファイルに保存する

フローの最後に、OneDrive for Business の [ファイルの作成] アクションを追加し、[ファイル コンテンツ] に次の式を設定します。SharePoint の [ファイルの作成] アクションでも同じです。

```text
outputs('CSV_manual')
```

BOM は、次の式で付けています。

```text
concat(decodeUriComponent('%EF%BB%BF'), body('CSV_テーブルの作成_manual'))
```

### カンマや改行を含む値

値にカンマ、改行、引用符が含まれていると、[CSV テーブルの作成] アクションが値を引用符で囲みます。値の中の引用符は `""` になります。フローで処理を追加する必要はありません。

```csv
顧客名,性別,メール
山田 太郎,男,a@example.com
"A, ""B""
C",女,b@example.com
```

### 件数の数え方

件数は、CSV に変換する前の配列で数えます。

```text
length(outputs('行を一覧にする')?['body/value'])
```

CSV を改行で分割して数えると、値の中の改行の分だけ多くなります。上の例の CSV はデータが 2 件ですが、改行で分割すると、見出しを除いて 3 行になります。

## Result

100,000 行を読み込んだときの所要時間 (1.0.0.1 で計測)

| アクション        | 時間  |
| ----------------- | ----- |
| 行を一覧にする    | 1 分  |
| CSVテーブルの作成 | 27 秒 |

100,000 件を超える行を扱う方法は、[CountAllRecords.md](CountAllRecords.md) を参照してください。

## 1.1.0.0 の変更

- 件数を、CSV の行数ではなく、元の配列で数えるようにしました。
- `CSV_manual` の顧客名、性別、メールが空になる不具合を修正しました。存在しない列を参照していました。
- CSV の先頭に BOM を付けました。
- 失敗したときに、管理者にメールで通知できるようにしました。

---

Copyright (c) 2023 YA-androidapp(https://github.com/yzkn) All rights reserved.
