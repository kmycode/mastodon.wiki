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
    "kmyblue_reaction_deck"
  ]
}
```

### サーバー設定の取得方法
上と同じJSONに以下の値があります
```json
{
  "configuration": {
    "reaction_deck": {
      "max_emojis": "（数値）リアクションデッキに登録できる絵文字の数"
    }
  }
}
```

## リアクションデッキを操作するAPI
### READ（デッキに登録された絵文字の一覧を取得する）
```
GET /api/v1/reaction_deck
```

戻り値：下記オブジェクトの配列

```json
{
  "name": "（文字列）😀/igyoのいずれかのフォーマットが入る。ドメイン名は含まれない",
  "url": "（文字列|undefined）絵文字のURL",
  "static_url": "（文字列|undefined）アニメーションする絵文字の場合、アニメーションしない画像のURL"
}
```

なお実際には[[横長絵文字API]]が有効になっている場合、`width`、`height`プロパティが追加されます。

### UPDATE BULK（デッキに絵文字を登録する）
```
POST /api/v1/reaction_deck
```
| パラメータ名 | 例 | 説明 |
| --- | --- | --- |
| `emojis` | `[ '😀', 'igyo' ]` | 登録する絵文字の配列。これがそのまま新しいリアクションデッキになるため、デッキの一部分だけを更新することはできない。Unicode絵文字の場合はそのUnicode文字、カスタム絵文字の場合は`shortcode`を指定する。なお指定可能なのはローカルの絵文字のみである |

戻り値：下記オブジェクトの配列

```json
{
  "name": "（文字列）😀/igyoのいずれかのフォーマットが入る。ドメイン名は含まれない",
  "url": "（文字列|undefined）絵文字のURL",
  "static_url": "（文字列|undefined）アニメーションする絵文字の場合、アニメーションしない画像のURL"
}
```
