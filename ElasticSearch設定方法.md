全文検索を行うには、ElasticSearchサーバーが必要です。ここではMastodonと同じ端末にインストールする方法を案内しますが、別々のサーバーにしたほうがいいです。`search deploy`という作業は必要ですが、いつでもサーバーを変更することはできます。  
なおkmyblueにおいて、タグ検索、アンテナにElasticSearchは必要ありません。

## バージョン11までのインストール方法

kmyblueでは、Sudachiプラグインを『指定された方法で（Sudachiドキュメントと異なる方法で）』インストールしないと動作しません。ElasticSearchインストール→Sudachiインストール→Mastodonサーバー設定変更、の順番で行います。

ElasticSearchのインストール方法、サーバー設定変更方法（サーバー再起動はちょっと待って。後半にあるMastodonのソースコードを変更する作業は不要です）  
https://docs.joinmastodon.org/admin/elasticsearch/

インストール終わったら、下記URLの説明を見てElasticSearchにSudachiプラグインを追加してください。Sudachiプラグインは、ElasticSearchのバージョンによってダウンロードするファイルが分かれていますので、必ずお手元のElasticSearchのバージョンを確認して最適なファイルをダウンロードしてください。対応するバージョンがない場合もありますが、その時は[ElasticSearchのバージョンを下げます](https://zenn.dev/moru3_48/articles/f5a53e53e6b98f)。  
手順書と異なる点として、辞書ファイル（sudachi dictionary archive）は`/etc/elasticsearch/sudachi`に格納してください。

https://github.com/WorksApplications/elasticsearch-sudachi

Sudachiインストール終了後、追加で/etc/elasticsearch/sudachi/config.jsonに下記を記述して保存してください。system_full.dicを使用する場合は適宜systemDictプロパティの内容を置き換えてください。

```json
{
  "systemDict": "system_core.dic"
}
```

Mastodonサーバーを再起動します。ElasticSearchとの疎通確認は、検索機能を通して試します。