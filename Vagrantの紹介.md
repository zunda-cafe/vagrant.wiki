# Vagrant（ベイグラント）ってなに？

仮想マシンをすごく簡単にシンプルに構築するソフトウェア

## VMWare や VirtualBox とはどう違うの？

Vagrant は VMWare や VirtualBox のフロントに立つソフトウェアです。Vagrant を動作させるためには VMWare や VirtualBox など必要ですが、Vagrant の簡単なコマンドで VMWare や VirtualBox をコントロールすることができます。

## どれくらい簡単に構築できるの？

````
$ mkdir work
$ cd work
$ vagrant init
$ vi Vagrantfile ← ファイル内容は後述
$ vagrant up ← CentOS7イメージがダウンロードされ仮想マシンを起動します
$ vagrant ssh ← 仮想マシンへ接続します
[vagrant@demo ~]$ ls ← 仮想マシンのlsです
[vagrant@demo ~]$ exit
````

````
$ cat Vagrantfile
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure(2) do |config|
  config.vm.box = "centos/7"
  config.vm.hostname = "demo"
  config.vm.network :private_network, ip: "192.168.33.10"
  config.vm.synced_folder ".", "/home/vagrant/sync", disabled: true
end
````

 

