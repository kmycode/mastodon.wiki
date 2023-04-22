通常のMastodonでは１つの投稿にメディアは４枚までしかありません。kmyblueでは、連合から来た投稿に限り、５枚目以降の取得にも対応しています（23/4現在、８枚まで）。kmyblueから投稿できるメディアは今まで通り４枚です。既存のクライアントアプリで表示崩れ・エラーを防ぐため、投稿取得時のAPIプロパティを分けています。

ただしkmyblueは今後８枚を超えた分にも対応する可能性があります。kmyblue以外のサーバーが将来、kmyblueよりも多くの枚数に対応する可能性もあります。クライアントアプリがUIを設計する時には、それを考慮することを推奨します。

## 対応可否の判定方法
下記のエンドポイントで取得できるJSONについて
```
/api/v1/instance
/api/v2/instance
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