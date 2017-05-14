# Vagrant（ベイグラント）とは？

仮想マシンをすごく簡単にシンプルに構築するソフトウェア

## VMWare や VirtualBox とはどう違うのか？

Vagrant は VMWare や VirtualBox のフロントに立つソフトウェアです。Vagrant を動作させるためには VMWare や VirtualBox など必要ですが、Vagrant の簡単なコマンドで VMWare や VirtualBox をコントロールすることができます。

![Vagrant概念図](https://www.unionnet.jp/wp/wp-content/uploads/2014/02/vagrant-image.jpg)

（画像引用：[仮想環境構築ツール「Vagrant」でローカル開発環境を構築してみた | ウェブ戦略・コンサルティング UNIONNET Inc.](https://www.unionnet.jp/blog/vagrant-1/)）

## どれくらい簡単に構築できるのか？

VirtualBox と　Vagrant をインストールした直後、以下のコマンドを実行。（VirualBoxには何も入れていません）

````
$ mkdir -p Vagrant/centos7
$ cd Vagrant/centos7
$ vagrant init centos/7 ← CentOS7にカスタマイズされたVagrantfileが作成される
$ vagrant up ← CentOS7イメージがダウンロードされ仮想マシンを起動します
$ vagrant ssh ← 仮想マシンへログイン
[vagrant@localhost ~]$ ls ← 仮想マシンのlsです
[vagrant@localhost ~]$ exit
````

### Vagrant を使うメリット

ViurtulBoxの設定は Vagrantfile に記載することができます。
チームで Vagrantfile を共有すれば、メンバが同じ仮想マシン環境を簡単に構築可能となります。

# インストール方法

## VitualBox のインストール

### Mac

VirtualBox 公式サイト
https://www.virtualbox.org/
から
5.1.22/VirtualBox-5.1.22-115126-OSX.dmg
をダウンロードしてインストール


### Windows

VirtualBox 公式サイト
https://www.virtualbox.org/wiki/Downloads
から
VirtualBox-5.1.22-115126-Win.exe
をダウンロードしてインストール


## Vagrant のインストール

### Mac

公式サイト
http://www.vagrantup.com/
から
vagrant_1.9.4_x86_64.dmg
をダウンロードしてインストール

````
$ vagrant --version
Vagrant 1.9.4
````

### Windows

公式サイト
http://www.vagrantup.com/
から
vagrant_1.9.4.msi
をダウンロードしてインストール

````
$ vagrant --version
Vagrant 1.9.4
````

インストール後のコマンド実行時に下記エラーが出た場合の対処策
```
"rsync" could not be found on your PATH. Make sure that rsync
is properly installed on your system and available on the PATH.
```
原因：windows環境ではデフォルトでrsyncが入っていないので、エラー
対処：http://qiita.com/tenmyo/items/c2bb714117c98ae979de
※上記URLのrsync/sshのパッケージをCygwinを使ってインストール

## リンク集
[新人向け開発環境知識（Vagrant編） - Qiita](http://qiita.com/a56_hohihohi/items/b77e00605c0b3178d071)