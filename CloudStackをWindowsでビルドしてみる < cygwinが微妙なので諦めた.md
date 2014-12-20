## はじめに

これは [CloudStack Advent Calendar 2014](http://www.adventar.org/calendars/436) 12/20日のエントリです。

CloudStackに関してほぼ素人ですので、コードを入手してビルドするところから始めます。これは [12/7のエントリで](http://giraffeforestg.blog.fc2.com/blog-entry-194.html) @giraffeforestg さんがビルドを実施されているので、自分はWindowsでビルドしてみます。

## Cygwinのインストール

[CloudStackの開発環境をWindowsで構築する](https://cwiki.apache.org/confluence/display/CLOUDSTACK/Setting+up+a+CloudStack+dev+environment+on+Windows) を参考に構築していきます。

まずはcygwinのインストールで、この時以下を入れろとのことです。

* git
* vim or emacs
* libsasl2
* ca-certificates
* openssh
* python 
* genisoimage
* mkisofs

...

...

んーーー cygwinか、、cygwinか、、、どうだろう

なので、今回は

[CloudStackの開発環境をWindowsで構築する](https://cwiki.apache.org/confluence/display/CLOUDSTACK/Setting+up+a+CloudStack+dev+environment+on+Windows) を参考にせずに構築します。

## CloudStackのコードをEclipseで入手

久しぶりに最新のEclipseをダウンロード

http://www.eclipse.org/downloads/

Eclipse IDE for Java Developer Luna SR1 

最近のEclipseはどうも最初からGit対応しているんですね。知らなかった。Maven対応も最初から入ってますが、Maven-EGitのプラグインを入れておきます。


Git PerspectiveでCloudStackのソースをCloneします。 Clone先はgithubのミラーにしてみました。

こんな感じ

## Mavenプロジェクトとしてインポート

Maven-EGitのプラグインが入っていいるとGitのコードツリー上からPOMファイルを見つけて、Mavenプロジェクトとしてインポートすることができます。こんな感じです。

右クリック

インポートウィザード

あとはとりあえず全選択してインポート実行。自分の環境は30分位かかりました。

## コードツリーを見てみる

## mvn buildしてみる

## 失敗するので早々に諦めて、CloudStackの依存ライブラリで面白そうなものを調べる

最近Javaにはあんまり触れてないので、POMのdependencyから興味を引いたものを並べてみます

