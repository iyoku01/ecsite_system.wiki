# Gitの操作説明
<http://oliver-it.blog.jp/archives/3673537.html#g>

# サルでもわかるGit入門
<https://www.backlog.jp/git-guide/>

# Gitのパスワード入力を省略する（一回入力すると、指定時間キャッシュされ入力不要となる）
<br>.git\configへ追記する
<br>[credential]
<br>	helper = cache --timeout 30000

