### Gitの概要説明
* [サルでもわかるGit入門](https://www.backlog.jp/git-guide/)

* リモートリポジトリ ←→　ローカルリポジトリ

![](https://wagby.com/tutorial7/images/100/teamdev-git-run1.png)

* ローカルリポジトリ ←→　ローカルの作業フォルダ（ワークツリー）

![](https://www.backlog.jp/git-guide/img/post/intro/capture_intro1_4_1.png)


### Gitの操作説明
* [EclipseとGitHubを結びつける（初めてのプッシュまで）　※最初のインポート操作](http://oliver-it.blog.jp/archives/3673537.html#g)
* [EGit逆引きリファレンス（ブランチ操作関連）　※GUI操作](https://qiita.com/t-mito/items/977013ca3c30db7450ec)
* [Git 初心者による EGit 入門　※図が多い](http://www.casleyconsulting.co.jp/blog-engineer/git/git-%E5%88%9D%E5%BF%83%E8%80%85%E3%81%AB%E3%82%88%E3%82%8B-egit-%E5%85%A5%E9%96%80%E4%B8%8B%E6%9B%B8%E3%81%8D%E4%B8%AD/)


### [Gitのコミットメッセージの書き方](https://qiita.com/itosho/items/9565c6ad2ffc24c09364)
記入例）
<br>[fix]refs #110 削除フラグが更新されない不具合の修正
<br><br>更新SQLの対象カラムに削除フラグが含まれていなかったため追加しました。

### 競合を解消する
<http://tech.pjin.jp/blog/2015/09/06/git-on-eclipse-5-resolve-confliction/>


***
## 環境設定
Eclipse→[F10]環境設定
<br>チーム>Git>構成>ユーザー設定>エントリーの追加

### Gitのパスワード入力を省略する（一回入力すると、指定時間キャッシュされ入力不要となる）
キー=credential.helper、値=cache --timeout 30000

### Gitの作成者/コミッターのデフォルト値を変更
キー=user.email、値=名前@gmail.com
<br>キー=user.name、値=名前

<https://qiita.com/astrsk_nakata/items/44a791faf48333f1eb2b>


***
## その多機能

### 課題管理機能Issues（イシュー）
<https://seleck.cc/647>

### カンバン式のタスク管理を可能にする機能『projects』
<https://qiita.com/Yamotty/items/95bcd4743ab10da89db5>

