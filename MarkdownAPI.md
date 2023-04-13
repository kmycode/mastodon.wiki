kmyblueではMarkdownを有効にするかを投稿ごとに決定します。

## 対応可否の判定方法
下記のエンドポイントで取得できるJSONについて
```
https://kmy.blue/api/v1/instance
https://kmy.blue/api/v2/instance
```
下記の配列に値があるかで判定してください
```json
{
  "fedibird_capabilities": [
    "kmyblue_markdown"
  ]
}
```

## 既存のオブジェクトに追加されたプロパティ
`status`オブジェクト、`status_edit`オブジェクトに以下のプロパティが追加されています。
```json
{
  "markdown": "（論理値）trueならマークダウンを有効"
}
```

## 投稿／編集
投稿／編集APIを呼び出す場合、JSONの以下のプロパティに追加で指定できる値があります。
```json
{
  "markdown": "（論理値）true / false"
}
```