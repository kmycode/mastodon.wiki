以下は、ActivityPub（以降AP）受信側の購読機能（フォロー機能を介さず、かつ相手に通知が行かないまたは相手が恒常的に確認不能な方法で、特定条件を満たした相手の投稿を読むためのタイムラインAPIまたはストリーミングAPIまたはその両方が提供されているものを指す）に`Note`を掲載していいかをAP発信側が指定するプロパティについて説明します。

## 名前空間

```json
{
  "@context": {
    "kmyblue": "http://kmy.blue/ns#",
    "subscribableBy": {
      "@id": "kmyblue:subscribableBy",
      "@type": "@id"
    }
  }
}
```

## `Actor`追加プロパティ

```json
{
  "subscribableBy": "（配列）購読を許可するかの値"
}
```

### subscribableBy

```
明示的に購読を許可する場合、配列の任意の位置に「https://www.w3.org/ns/activitystreams#Public」を設定する
  "subscribableBy": ["https://www.w3.org/ns/activitystreams#Public"]

明示的に購読を許可しない場合、配列に「https://www.w3.org/ns/activitystreams#Public」を含めない
  "subscribableBy": []

受信側サーバーの判断に任せる場合、Actorに「subscribableBy」プロパティを含めない、もしくはnullを設定する
```

情報送信側には３つの選択肢があります。また、送信側サーバーがとった選択肢を、受信側サーバーは自由に公開することができます。

**明示的に購読を許可する場合** - 受信側サーバーは自身の購読機能にこの`Actor`の`Note`を掲載することができます。ただしここにおいて、購読に掲載する`Note`の公開範囲は「公開」でなければいけません。

**明示的に購読を許可しない場合** - 受信側サーバーは自身の購読機能にこの`Actor`の`Note`を掲載することはできません。ただし受信側サーバーは、実際に配信されないにかかわらず、いつでもこの`Actor`を購読リストに登録することができます。

**このプロパティを明示的に記述しない場合** - 受信側サーバーが自身の購読機能にこの`Actor`の`Note`を掲載するかは、受信側サーバーの判断に一任されます。ただしここにおいて、購読に掲載する`Note`の公開範囲は「公開」でなければいけません。