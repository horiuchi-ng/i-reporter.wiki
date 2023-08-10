## 前提
* ConMasGatewayが既にインストール済みかつ、正常に動作することを確認済みであること<br>
※未実施の場合はこちら→ https://cimtops-support.com/i-Reporter/ja/manual-jp/gateway-iot-manual-jp<br>
* ConMasGatewayのマニュアルをある程度理解していること

## ざっくりな流れ
```
JSONファイルを作成
↓
Pythonコードで実装（必要な場合のみ）
↓
ConMasDesignerでURLを記載
```

## JSONファイルを作成
DBの接続情報を記載したものと、アクションファイルの2つ作成します。<br>
**＜接続情報のファイル＞**<br>
gateway/config/datasources/picim.json （任意のファイル名でOK）
```
{
    "type": "DBの種類（Postgresql, mysqlなど）",
    "user": "ユーザ名",
    "host": "IPアドレスまたはホスト名",
    "database": "DB名",
    "password": "パスワード",
    "port": ポート番号
}
```
**＜アクションファイル＞**<br>
gateway/actions/get_brand.json<br>
例：重合製造指図ビューから品種CDを取得する場合
```
{
    "datasource": "picim", // 上のjsonファイルの名前
    "basequery": "select distinct(nrkm0436) as 品種CD from picim.vo_polodr管理 where nrkm0436 is not null",
    "fields": [
        {
            "no": 1, // １から開始される連番
            "name": "品種", // 項目名
            "type": "text",　// データ型。text,numeric, date, time, boolなど
            "item": "nrkm0436" // selectしてくるカラム名
        }
    ]
}
```

## Pythonコードの実装
必要な場合のみスクリプトを書きます。<br>
例えば、
* DBから取得したデータをもとにグラフを出力したい
* DBから取得したデータをもとに複雑な計算処理をして帳票に出力したい、何かを判定したい

など、**取得してきたデータをそのまま使わない場合**のみスクリプトを書く必要があります。<br>
**＜アクションファイル＞**<br>
gateway/actions/chart1.json




