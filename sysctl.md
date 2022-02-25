# sysctl

「/proc/sys/」ディレクトリには、カーネルの挙動を決める値が格納されたファイルが存在する。  
各ファイルは「0」「1」の値を中身に格納しており、「0」の場合は無効、「1」の場合は有効となる。

「/proc/sys/net」はカーネルのネットワーク関連の挙動をきめるファイルが存在しており、本wikiではそれらを中心に記述する。

## /proc/sys/netの理解

各ファイルの説明はとてもじゃないのでポイントだけ。

* `/proc/sys/net/`直下はプロトコル等の大きな単位でディレクトリが切られている。

```
% ls /proc/sys/net/
bridge/           core/             ipv4/             ipv6/             iw_cm/            netfilter/        nf_conntrack_max  unix/
```

* よく使う`/proc/sys/net/ipv4/`および`/proc/sys/net/ipv6/`配下には下記が存在
  * ipv4およびipv6全体に共通した特定パケットおよびヘッダ(ip,tcp,udp,etc)に対する挙動ファイル
  * デバイス(インターフェース)ごとのルーティング挙動(`route`ディレクトリ)
  * デバイス(インターフェース)ごとの近接ポリシー(`neigh`ディレクトリ)
  * デバイス(インターフェース)ごとのその他設定/ポリシー(`conf`ディレクトリ)
* `route`ディレクトリ、`neigh`ディレクトリ、`conf`ディレクトリ配下はインターフェース名か、あるいは'all'または'default'のディレクトリで構成される
  * 'all'は現在存在する全てのインターフェースの設定に影響する。
  *  'default'は、まだ作成されていないインターフェースの設定にも影響する。
* 正直、ディレクトリの分割ポリシーがわからないのと、よく使うポリシーは`conf`ディレクトリにありそう

## command

* sysctlコマンド

```shell
$ sysctl -a #利用できる全ての値を表示する。
$ sysctl -a ${kernel_parameter} #パラメータの現在の設定を表示
$ sysctl -a ${kernel_parameter}={0,1} #パラメータの設定を変更(一時的変更)
$ sysctl -p /etc/sysctl.conf #パラメータの設定を変更(永続的変更)
```

* /etc/sysctl.conf
  * `sysctl.conf`には`${kernel_parameter}={0,1}`を列記する。
  * 記載がない場合はデフォルト値となる
  * `/etc/sysctl.d`ディレクトリには設定サンプルが配置されている
  * `/etc/sysctl.d/99-sysctl.conf`は`sysctl.conf`のシンボリックリンクになっている

## parameter

使いそうなポリシー(パラメータ)のみ記載
※${dev}はインターフェース名か、あるいは'all'または'default'

* net.ipv6.conf.${dev}.disable_ipv6
  * ipv6の無効化パラメータ

* net.ipv4.conf.${dev}.forwarding
  * ipv4パケットのフォワーディングの有効化パラメータ

* net.ipv6.conf.${dev}.forwarding
  * ipv6パケットのフォワーディングの有効化パラメータ

* net.ipv4.conf.${dev}.rp_filter
  * Reverse Path Filteringの有効化パラメータ
  * パケットが入ってくる経路(NIC)と出て行く経路(NIC)が異なる場合にフィルタリングするかどうか

* net.ipv6.conf.${dev}.seg6_enabled
  * srv6の無効化パラメータ

* net.ipv4.conf.${dev}.mc_forwarding
  * ipv4マルチキャストパケットのフォワーディングの有効化パラメータ

## Link

* <https://man7.org/linux/man-pages/man8/sysctl.8.html>
* <https://man7.org/linux/man-pages/man5/sysctl.d.5.html>
* [/etc/sysctl.conf 覚書 | Qiita](https://qiita.com/JhonnyBravo/items/2d7f5036dc8e3aee345d)
* [カーネルのネットワークパラメータ](https://linuxjf.osdn.jp/JFdocs/Adv-Routing-HOWTO/lartc.kernel.html)
