## 既存のオブジェクトに追加されたプロパティ
`account`オブジェクトに以下のプロパティが追加されています。
```json
{
  "other_settings": "（オブジェクト）ユーザーの追加設定"
}
```

ここにおける追加設定について、kmyblueが認知しているプロパティは以下のとおりです。以下以外にも、他のサーバーのアカウントに関しては意図しないプロパティが含まれる場合があります。

```json
{
  "noindex": "（論理値）trueなら検索エンジンへの掲載を拒否する",
  "noai": "（論理値）trueならコンテンツのAI利用を拒否する",
  "hide_statuses_count": "（論理値）trueなら投稿数を隠す",
  "hide_following_count": "（論理値）trueならフォロー数を隠す",
  "hide_followers_count": "（論理値）trueならフォロワー数を隠す",
  "hide_network": "（論理値）trueならフォロー・フォロワー一覧を隠す",
  "emoji_reaction_must_following": "（論理値）trueならフォロー相手からのスタンプのみを受け付ける",
  "emoji_reaction_must_follower": "（論理値）trueならフォロワーからのスタンプのみを受け付ける",
  "emoji_reaction_deny_from_all": "（論理値）trueならすべてのユーザーからのスタンプを受け付けない",
  "translatable_private": "（論理値）trueなら非公開投稿の翻訳を許可する"
}
```