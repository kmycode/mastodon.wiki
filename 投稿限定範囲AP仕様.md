以下は、ActivityPub（以降AP）によって送信される投稿が限定投稿の場合、公開範囲に意味を付与する文字列をAP発信側が指定するプロパティについて説明します。

## 名前空間

```json
{
  "@context": {
    "kmyblue": "http://kmy.blue/ns#",
    "limitedScope": {
      "@id": "kmyblue:limitedScope",
      "@type": "@id"
    }
  }
}
```

## `Actor`追加プロパティ

```json
{
  "limitedScope": "（列挙値）限定公開の範囲"
}
```

### limitedScope

```
相互フォロワー限定
Mutual

サークル限定（暫定）
Circle

限定投稿ではない、または限定公開範囲が未定義である
（空文字列）もしくはnull
```

限定投稿の場合、誰に対して公開するかは`to`プロパティで指定されます。ただし、それは各アカウントのuriの集合にすぎません。`limitedScope`はその集合に意味を持たせるためのプロパティです。これは列挙値から選択・設定されます。

現在kmyblueは`Mutual`の送受信にのみ対応しています。