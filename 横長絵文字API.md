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
    "wide_emoji"
  ]
}
```

## 既存のオブジェクトに追加されたプロパティ
`custom_emoji`オブジェクトに以下のプロパティが追加されています。
```json
{
  "width": "（数値）カスタム絵文字画像の横幅ピクセル",
  "height": "（数値）カスタム絵文字画像の高さピクセル"
}
```