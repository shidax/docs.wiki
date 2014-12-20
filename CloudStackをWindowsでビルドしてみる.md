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

## CloudStackのコードをEclipse EGitから入手




