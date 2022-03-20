# mpls

## mpls basic knowledge

* ip routingによるnexthopの決定は32bitのip addressのLongest Prefix Matchingによる方式であるのに対して  
  mplsによるnexthopの決定は20bitのlabel(0 - 2^20)のLookup方式であるため処理が軽い
* ただし上記はルーティングの計算をCPUで処理していた時代の話であり、ハードウェアASICで処理される現代においてその恩恵は少ない

* MPLSの主な用途は下記
  * `MPLS-VPN`: ネットワークをラベル情報で識別してMPLS網に隔離した専用のネットワークを構築する
  * `MPLS-QoS`: ラベル情報を付加してネットワークに対する優先度付け/キューイングを行う
  * `MPLS-Traffic Engineering`: ラベル情報からソースルーティングを行う。

* mplsのlabel switchingをstaticで書く場合は下記のような例になる
  * `$ ip route (宛先ネットワークアドレス) encap mpls (付加するラベル) via (nexthopアドレス)`
  * `$ ip -M route add (受信ラベル) via (nexthopアドレス) as (付加するラベル)`
  * `$ ip -M route add (受信ラベル) via (nexthopアドレス)`

* 上記において
  * 最初にMPLSヘッダを付加するルータを`Ingress LER(Label Edge Router)`または`PE(Procider Edge)ルータ`と呼ぶ
    * `Ingress LER`は`FIB(Forwarding Information Base)`を参照してラベル情報を付加する
    * `FIB`はLinuxコマンドでは`$ ip route`で確認できる
  * MPLSヘッダを付け替えるルータを`LSR(Label Switching Router)`または`P(Procider)ルータ`と呼ぶ
    * `LSR`は`LFIB(Label Forwarding Information Base)`を参照してラベル情報を付け替えする
    * `LFIB`はLinuxコマンドでは`$ ip -M route`で確認できる
  * 最後にMPLSヘッダを取り外すルータを`Egress LER(Label Edge Router)`または`PE(Procider Edge)ルータ`と呼ぶ
    * `Egress LER`は`LFIB(Label Forwarding Information Base)`を参照してラベル情報を取り外す
    * `LFIB`はLinuxコマンドでは`$ ip -M route`で確認できる
  * MPLS網(ルータ)に到達する手前の顧客終端ルータは`CE(Customer Edge)ルータ`と呼ぶ

* MPLS網は一般にプロバイダで構成されるものであり、網内の構成を隠蔽するために  
  `TTL Propagation`を利用し、IP PacketのTTLを減らさないようにする。(MPLSヘッダのだけTTLを減らす)

* `Egress LER`は厳密に言うとMPLSヘッダの取り外しとCEへのルーティングを行うため  
  `LFIB`と`FIB`の双方を参照する。これを避けるため`Egress LER`手前の`LSR`でMPLSヘッダを取り除くケースが多い
  * これを`PHP(Penultimate Hop Popping)`といい、`Implicit Null (ラベル:3)`へラベルスイッチングをしている

## LDP Knowledge

* 上記でmplsのlabel switchingをstaticで書く方法を記載したが、MPLS網が大きくなったりした場合に  
  全てstaticで書く方法は現実的でないため、隣接するルータ間で動的にラベル交換を行うのが  
  `LDP(Label Distribution Protocol)`である

* `LDP`では有効化したインターフェースがHelloパケットを喋るようになり、  
  `LDP`を有効化したインターフェースを持つルータとラベル情報を交換する

* `LDP`では自身が接続しているネットワーク情報に対して自身で付加したラベルを`local`  
  隣接するルータから取得したラベルを`remote`として管理する

* ラベル交換での送信元アドレスはループバックアドレスといった物理的にダウンする可能性が少ない  
  仮想インターフェースで設定するのが一般的である。この設定アドレスを`discovery transport-address`といったりする。

* ループバックアドレスが送信元となるため`LDP`を使う場合、事前に`OSPF`等で経路交換をしておく
