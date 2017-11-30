#Eclipse4.3(kepler)でJava8が使えるようにする設定方法

  ヘルプ→マーケットプレイスより下記を検索&追加　※毎回、再起動あり
  Java 8 Support for Kepler SR2
  Java 8 Facet for Web Tools for Eclipse Kepler SR2
  Java 8 support for m2e for Eclipse Kepler SR2

  [F10]設定
  　→java　→コンパイラー　→コンパイラー準拠レベル　→1.8
  　　　　　→インストール済みのJRE　→java8を追加　→標準VM　→JREホームに、java8 JREのインストールフォルダを設定　※1
  　→tomcat　→Tomcatバージョン　→7.x
  　　　　　　→JVM　→JREに、（※1で追加した）java8を設定

  <http://javatechnology.net/tool/eclipse-kepler-java8/>
  <http://badbivouac.blog.fc2.com/blog-entry-4.html>

