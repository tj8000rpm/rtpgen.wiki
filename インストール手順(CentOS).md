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
- ....
+ ....
偏差内容を記載予定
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
yum install -y git kernel-devel numactl-devel gcc
```

### rtpgenのインストールに必要なパッケージのインストール
**追記予定**
```bash
yum install -y git protobuf-c-devel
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
curl -O https://fast.dpdk.org/rel/dpdk-17.11.5.tar.xz
```

### DPDKのビルド
```bash
tar xvfz dpdk-17.11.5.tar.xz
cd dpdk-stable-17.11.5
make install T=x86_64-native-linux-gcc
```

ビルドには少し時間がかかります。
問題なくビルドができているとカレントディレクトリ配下に``x86_64-native-linux-gcc``というフォルダが生成されますです。

### 環境変数の設定
DPDKの環境変数を設定します

```bash
export RTE_SDK=$PWD
export RTE_TARGET=x86_64-native-linux-gcc
```

### ユーザランドドライバのインストール
上記``make``コマンドでユーザランドドライバである``igb_uio``も一緒にコンパイルされます。
コンパイルされた``igb_uio``モジュールをカーネルに組み込みます。

```bash
sudo modprobe uio_pci_generic
sudo modprobe uio
sudo insmod x86_64-native-linux-gcc/kmod/igb_uio.ko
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

下記のような警告が表示されますが無視で問題ありません。

```
エラーの内容を記載
```

## ユーザランドドライバの設定

*注意：以後の処理を実施するとOSからNICの制御、管理はすべてできません。(ipコマンド、netstatコマンド、tcpdumpなどすべて不可)*

### インタフェースのシャットダウン
DPDKに使用するインタフェースをシャットダウンします（今回の例では``ens6``）。

```bash
ip link set down ens6
```

### ドライバの変更

DPDKに同梱されているPythonツールを用いてNICのドライバを変更します。

まず現在の設定値を確認します
```bash
$RTE_SDK/usertools/dpdk-devbind.py -s
```

```text
.....
0000:00:06.0 'Virtio network device 1000' if=ens6 drv=virtio-pci unused=vfio-pci
```
末尾に``*Active*``とつくとOS側で当該NICのを使用している状況ですので再度ネットワークの停止やIPアドレスのアンバインドを行ってください。