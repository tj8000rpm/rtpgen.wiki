# インストール手順(CentOS)

## OSのインストール
今回の例では CentOS Cloud imageを使って、OpenStack上で構築します。

構築時のバージョンは下記のとおりです。
- CentOS-7-x86_64-GenericCloud-1901.qcow2.xz

http://cloud.centos.org/centos/7/images/


## OSのアップグレード
まずはじめに下記コマンドでベースOSのアップグレードを行います。

```bash
sudo yum -y update
```

*注意：後に設定する``igb_uio``がOSカーネルバージョンに依存するため、事故をなくすために要実施*

## 起動kernelパラメータの編集
下記２つの設定のためにGrubで指定する起動パラメータの編集を行います。
- DPDK用CPUコアの隔離
- hugepagesの設定

```bash
sudo vi /etc/default/grub
```

```diff\
--- grub.orig   2019-01-28 20:57:42.782330855 +0000
+++ grub        2019-04-22 10:29:50.720433093 +0000
@@ -4,5 +4,5 @@ GRUB_DEFAULT=saved
 GRUB_DISABLE_SUBMENU=true
 GRUB_TERMINAL="serial console"
 GRUB_SERIAL_COMMAND="serial --speed=115200"
-GRUB_CMDLINE_LINUX="console=tty0 crashkernel=auto console=ttyS0,115200"
+GRUB_CMDLINE_LINUX="console=tty0 crashkernel=auto console=ttyS0,115200 hugepages=1000 isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3"
 GRUB_DISABLE_RECOVERY="true"
```

設定内容を反映します。

```bash
grub2-mkconfig -o /boot/grub2/grub.cfg 
```

設定の再読込のために再起動します。

```bash
shutdown -r now
```

設定値が正しく入っていることを確認します

### hugepagesの設定の確認
```bash
cat /proc/meminfo | grep -i huge
```

``HugePages_Total``が上記で設定したとおりとなっていることを確認する

```bash
AnonHugePages:    372736 kB
HugePages_Total:    1000
HugePages_Free:     1000
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB

```

## 必要パッケージのインストール

### DPDKのビルドに必要なパッケージのインストール
**追記予定**
```bash
sudo yum install -y kernel-devel gcc pciutils numactl-devel

```

### rtpgenのインストールに必要なパッケージのインストール
**追記予定**
```bash
sudo yum install -y  git protobuf-c-devel
```

## DPDKのビルド

DPDKをダウンロードしてきます。
現在のRtpgenバージョンでは``Stable 17.11``のみサポートできています。

- DPDK 17.11.5 (LTS)

https://core.dpdk.org/download/

### ワーキングディレクトリの作成と移動
```bash
mkdir ~/work && cd ~/work
```

### DPDKのダウンロード

```bash
curl https://git.dpdk.org/dpdk-stable/snapshot/dpdk-stable-17.11.5.tar.gz -O
```

### DPDKのビルド
```bash
tar xvfz dpdk-stable-17.11.5.tar.gz
cd dpdk-stable-17.11.5
make install T=x86_64-native-linuxapp-gcc
```

ビルドには少し時間がかかります。
問題なくビルドができているとカレントディレクトリ配下に``x86_64-native-linux-gcc``というフォルダが生成されますです。

### 環境変数の設定
DPDKの環境変数を設定します

```bash
export RTE_SDK=$PWD
export RTE_TARGET=x86_64-native-linuxapp-gcc
```

### ユーザランドドライバのインストール
上記``make``コマンドでユーザランドドライバである``igb_uio``も一緒にコンパイルされます。
コンパイルされた``igb_uio``モジュールをカーネルに組み込みます。

```bash
sudo modprobe uio_pci_generic
sudo modprobe uio
```

正しくロードできていることを確認します
```bash
lsmod  | grep uio
uio_pci_generic        12588  0
uio                    19338  1 uio_pci_generic
```

```bash
sudo insmod x86_64-native-linuxapp-gcc/kmod/igb_uio.ko
```

インストールされたことを確認します。
```bash
lsmod  | grep igb_uio
igb_uio                13378  0
uio                    19338  2 uio_pci_generic,igb_uio
```

*注意：このときコンパイルしたOSのkernelバージョンと、``kernel-devel``パッケージをインストールしたkernelバージョンが不一致となるとモジュールのインストールができません*

## Rtpgenのダウンロードとインストール

gitからリポジトリをクローンします。

```bash
cd ~/work
git clone https://github.com/tj8000rpm/rtpgen.git
cd rtpgen
```

``make``コマンドでコンパイルします

```bash
make
```

下記のような警告(warning)が表示されますが無視で問題ありません。

```make
/home/centos/work/rtpgen/main.c:165:1: warning: '__packed__' attribute ignored [-Wattributes]
 } rtpgen_ethIpUdpHdr_t __attribute__((__packed__));
 ^
```

## ユーザランドドライバの設定

*注意：以後の処理を実施するとOSからNICの制御、管理はすべてできません。(ipコマンド、netstatコマンド、tcpdumpなどすべて不可)*

### インタフェースのシャットダウン
Rtpgenで負荷印可に使用するインタフェースをシャットダウンします（今回の例では``eth1``）。

```bash
sudo ip link set down eth1
```

### ドライバの変更

DPDKに同梱されているPythonツールを用いてNICのドライバを変更します。

まずRtpgenに用いるNICの情報を確認します。

```bash
ethtool -i eth1
```

```text
driver: virtio_net
version: 1.0.0
firmware-version:
expansion-rom-version:
bus-info: 0000:00:04.0
supports-statistics: no
supports-test: no
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: no
```

``bus-info``の値に注目します。次の手順で使用します。

次に、DPDK用ツールで現在の設定値を確認します
```bash
$RTE_SDK/usertools/dpdk-devbind.py -s
```

```text
Network devices using kernel driver
===================================
0000:00:03.0 'Virtio network device 1000' if=eth0 drv=virtio-pci unused=virtio_pci,igb_uio,uio_pci_generic *Active*
0000:00:04.0 'Virtio network device 1000' if=eth1 drv=virtio-pci unused=virtio_pci,igb_uio,uio_pci_generic
```
上記で確認した通り今回の例では``eth1``が``000:00:04.0``で対象です。
もし、対象ポートの末尾に``*Active*``とついているとOS側で当該NICのを使用している状況ですので再度ネットワークの停止やIPアドレスのアンバインドを行ってください。

ユーザランドドライバであるigb_uioをバインドします

```bash
sudo $RTE_SDK/usertools/dpdk-devbind.py -b igb_uio 0000:00:04.0
```

下記のコマンドで``drv=igb_uio``がとなっている、状態を確認します。

```text
Network devices using DPDK-compatible driver
============================================
0000:00:04.0 'Virtio network device 1000' drv=igb_uio unused=virtio_pci,uio_pci_generic
```

以上でRtpgenの仕様準備は完了となります。

## Rtpgenの起動

カレントディレクトリを確認し、移動します。
```bash
pwd
cd ~/work/rtpgen
```

起動します。hugepagesを確保する関係上root権限が必要です。　
最低限下記オプションが必要となります
- ``c`` コアマスクを指定します。0xcは二進数表記で``1100b``となりすなわち3番目と4番目のコアを使用するという意味(EALオプション)
- ``--`` (EALオプションとユーザオプションの境界を示します:省略負荷)
- ``p`` 使用するポートを指定します。0x1は二進数表記で``0001b``となり、1番目のポートを使用します。

```bash
sudo ./build/rtpgen -c 0xc -- -p 0x1
```

下記のような統計情報が表示されれば完了です。

```text
Port statistics ====================================
Statistics for port 0 ------------------------------
Packets sent:                        0
Packets received:                    0
Packets dropped:                     0
Aggregate statistics ===============================
Total packets sent:                  0
Total packets received:              0
Total packets dropped:               0
====================================================
```

## RESTgwのインストール

実際に使用するために続けてRESTgwのインストールに進み下さい。

[[https://github.com/tj8000rpm/rtpgen-restgw/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86(CentOS)]]