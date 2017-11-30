# Eclipse4.3(kepler)でJava8が使えるようにする設定方法

<br>ヘルプ→マーケットプレイスより下記を検索&追加　※毎回、再起動あり
<br>Java 8 Support for Kepler SR2
<br>Java 8 Facet for Web Tools for Eclipse Kepler SR2
<br>Java 8 support for m2e for Eclipse Kepler SR2

<br>[F10]設定
<br>　→java　→コンパイラー　→コンパイラー準拠レベル　→1.8
<br>　　　　　→インストール済みのJRE　→java8を追加　→標準VM　→JREホームに、java8 JREのインストールフォルダを設定　※1
<br>　→tomcat　→Tomcatバージョン　→7.x
<br>　　　　　　→JVM　→JREに、（※1で追加した）java8を設定

<br><http://javatechnology.net/tool/eclipse-kepler-java8/>
<br><http://badbivouac.blog.fc2.com/blog-entry-4.html>


# Gitの簡単な操作説明
<http://oliver-it.blog.jp/archives/3673537.html#g>


# Gitのパスワード入力を省略する（一回入力すると、指定時間キャッシュされ入力不要となる）
<br>.git\configへ追記する
<br>[credential]
<br>	helper = cache --timeout 30000

