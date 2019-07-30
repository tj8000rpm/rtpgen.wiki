## OSのインストール
今回の例では Ubuntu Cloud imageを使って、OpenStack上で構築します。

構築時のバージョンは下記のとおりです。
- **確認中**

https://cloud-images.ubuntu.com/bionic/


## OSのアップグレード
まずはじめに下記コマンドでベースOSのアップグレードを行います。

```bash
sudo apt-get update
sudo apt-get upgrade
```

*注意：後に設定する``igb_uio``がOSカーネルバージョンに依存するため、事故をなくすために要実施*

## 起動kernelパラメータの編集
下記２つの設定のためにGrubで指定する起動パラメータの編集を行います。
- DPDK用CPUコアの隔離
- hugepagesの設定

```bash
sudo vi /etc/default/grub
```

```diff -up /etc/default/grub.orig  /etc/default/grub
--- /etc/default/grub.orig      2019-07-30 03:38:58.536000000 +0000
+++ /etc/default/grub   2019-07-30 03:39:07.452000000 +0000
@@ -8,7 +8,7 @@ GRUB_TIMEOUT_STYLE=hidden
 GRUB_TIMEOUT=0
 GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
 GRUB_CMDLINE_LINUX_DEFAULT="console=tty1 console=ttyS0"
-GRUB_CMDLINE_LINUX=""
+GRUB_CMDLINE_LINUX="hugepages=1000 isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3"

 # Uncomment to enable BadRAM filtering, modify to suit your needs
 # This works with Linux (no patch required) and with any kernel that obtains
```

設定内容を反映します。

```bash
sudo update-grub2
```

設定の再読込のために再起動します。

```bash
sudo shutdown -r now
```

設定値が正しく入っていることを確認します

### hugepagesの設定の確認
```bash
cat /proc/meminfo | grep -i huge
```

``HugePages_Total``が上記で設定したとおりとなっていることを確認する

```bash
AnonHugePages:         0 kB
ShmemHugePages:        0 kB
HugePages_Total:    1000
HugePages_Free:     1000
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
```

## 必要パッケージのインストール

### DPDKのビルドに必要なパッケージのインストール
```bash
sudo apt-get install -y linux-headers-$(uname -r) gcc pciutils numactl make libnuma-dev
```

### rtpgenのインストールに必要なパッケージのインストール
```bash
sudo apt-get install -y libprotobuf-c-dev protobuf-c-compiler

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
問題なくビルドができているとカレントディレクトリ配下に``x86_64-native-linuxapp-gcc``というフォルダが生成されますです。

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
sudo modprobe uio
```

正しくロードできていることを確認します
```bash
lsmod  | grep uio
uio                    20480  0
```

```bash
sudo insmod x86_64-native-linuxapp-gcc/kmod/igb_uio.ko
```

インストールされたことを確認します。
```bash
lsmod  | grep uio
igb_uio                16384  0
uio                    20480  1 igb_uio
```

*注意：このときコンパイルしたOSのkernelバージョン(uname -rの結果)と、``linux-headers``パッケージをインストールしたkernelバージョンが不一致となるとモジュールのインストールができません*

## Rtpgenのダウンロードとインストール

gitからリポジトリをクローンします。

```bash
cd ~/work
git clone https://github.com/tj8000rpm/rtpgen.git
cd rtpgen
```

> **ワークアラウンド** 現状Makefileが対応しておらず、ワークアラウンドでMakefileの修正を下記の通り実施してください。

```diff -up Makefile.orig Makefile
--- Makefile.orig       2019-07-30 04:37:45.544000000 +0000
+++ Makefile    2019-07-30 04:37:52.996000000 +0000
@@ -46,12 +46,11 @@ include $(RTE_SDK)/mk/rte.vars.mk
 APP = rtpgen

 # all source are stored in SRCS-y
-SRCS-y := main.c ipc_pack.pb-c.c
+SRCS-y := main.c ipc_pack.pb-c.c -lprotobuf-c

 CFLAGS += -I$(SRCDIR)
 CFLAGS += -O3
 CFLAGS += $(WERROR_FLAGS)
-CFLAGS += -lprotobuf-c
 CFLAGS += -g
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
python3 $RTE_SDK/usertools/dpdk-devbind.py -s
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
sudo python3 $RTE_SDK/usertools/dpdk-devbind.py -b igb_uio 0000:00:04.0
```

下記のコマンドで``drv=igb_uio``がとなっている、状態を確認します。

```bash
python3 $RTE_SDK/usertools/dpdk-devbind.py -s
```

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

[Rtpgen-RESTgw インストール手順 (Ubuntu18.04)](https://github.com/tj8000rpm/rtpgen-restgw/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86%Ubuntu18.04%29)