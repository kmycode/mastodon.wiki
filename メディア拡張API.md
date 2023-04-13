通常のMastodonでは１つの投稿にメディアは４枚までしかありません。kmyblueでは、５枚目以降の取得にも対応しています（23/4現在、８枚まで）。既存のクライアントアプリで表示崩れ・エラーを防ぐため、APIプロパティを分けています。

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
    "kmyblue_extra_media_attachments"
  ]
}
```

## 既存のオブジェクトに追加されたプロパティ
`status`オブジェクトに以下のプロパティが追加されています。
```json
{
  "media_attachments_ex": []
}
```
中身のフォーマットは`media_attachments`と同一です。

`media_attachments`には１～４枚目、`media_attachments_ex`には５枚目以降のメディア情報が含まれます。`concat`で利用することも可能です。