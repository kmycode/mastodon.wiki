## 初期環境からセットアップする

### 自力でセットアップ
kmyblueのセットアップ方法は、本家Mastodonとほとんど同じです。違うのはクローンするリポジトリが異なる点、`yarn install`のときの警告数、kmyblueの設定に問題がありアセットのプリコンパイルに失敗する場合がある点だけです。（※kmyblueの設定に問題がある時は、気付き次第改善します。アセットのプリコンパイルでエラーが出た時はご連絡ください）

[Mastodon公式ドキュメント](https://docs.joinmastodon.org/admin/prerequisites/)に、セットアップ手順が丁寧に書かれています。現在このドキュメントはUbuntu 20.04 LTSを前提としていますが、22.04でもかなり参考になるはずです。  
この通りにすれば絶対うまくいくというわけではありませんが（多くの場合、kmyblue特有の問題ではなく本家Mastodonでも同じ問題が発生します）、必ず助けになります。

### 自動セットアップスクリプト
Ubuntu 22.04 LTSの利用を前提としています。

kmyblueでは上記本家Mastodonのドキュメントに掲載されているコマンドを独自に改良（例：Node.js 16→20、Ruby 3.0.6→3.2.2）したものをスクリプトにまとめています。以下にセットアップ方法を案内します。  
これはDockerではなく、サーバーに直接ソフトウェアをインストールするものです。OSは初期状態であることを前提とします。そうでない場合は、できるだけ前項の手動インストールをおすすめします。

**注意**：自動セットアップスクリプトは以下をサポートしません。kmyblueを簡単にインストールできるようにしたものですが、あくまでLinuxの操作経験・知識が前提です。

- **サーバーのファイアウォール設定**
- ElasticSearchのインストール
- サーバーのチューイング（人が増えた場合の設定変更など）

まず初期状態のUbuntu 22.04を立ち上げます。RAMは2GB以上にしましょう。これは推奨ではなく必須です。

次に、以下のコマンドを入力します。`curl`はインストールされてると思いますが、されてなければ事前に`sudo apt install curl`で入れてください。

```
# LTS（比較的安定版）をインストールする場合
sudo /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/kmycode/mastodon/kb_lts/install/setup1.sh)"

# 最新バージョンをインストールする場合
sudo /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/kmycode/mastodon/kb_development/install/setup1.sh)"
```

このシェルスクリプトの実行には時間がかかります。放置していいものではなく、実行途中で何度かユーザーの確認を求める画面が出ることがあります。私が確認したものは、全画面紫色のものが複数回、`mastodon`というユーザーを作成するときのユーザー情報入力です。基本的には全部何も入力・変更せずEnterで構いません。

上記スクリプトの実行が終了したあとは、下記コマンドを入力します。

```
  sudo su - mastodon
  cd live
  chmod +x install/setup2.sh
  install/setup2.sh
```

それが終わったあとは、以下を入力します。

```
  exec bash
  cd ~/live
  chmod +x install/setup3.sh
  install/setup3.sh
```