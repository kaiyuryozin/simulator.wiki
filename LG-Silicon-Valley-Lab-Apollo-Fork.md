# LG Silicon Valley Lab Apollo Fork

このリポジトリはLG Electronics Silicon Valley Labによって維持管理されているアポロのフォークで、LGのAutomotive Simulatorでの使用を容易にするように変更され、設定されています。

このレポジトリのソフトウェアとソースコードは、LG Automotive Simulatorでの使用のみを目的としており、実際の車両では使用しないでください。

## Table of Contents
1. [Getting Started]()  
1. [Prerequisites]()  
1. [Setup]()  
    + [Docker]()  
    + [Cloning the Repository]()  
    + [Building Apollo and Rosbridge]()  
1. [Launching Apollo Alongside the Simulator]()  


## [Getting Started]()  
このガイドでは、LG Automotive Simulatorで使用するためにApolloをセットアップするために必要な手順について説明します。  
シミュレータをまだセットアップしていない場合は、まず[ここ](https://github.com/kaiyuryozin/simulator/wiki)の指示に従ってください。
## [Prerequisites]()  
* Linuxオペレーティングシステム（好ましくはUbuntu 14.04以降）
* Nvidiaグラフィックスカード（Perceptionに必要）
  * Nvidiaの専用ドライバをインストールする必要があります
  * 現在のバージョンのApolloでは、VoltaおよびTuringのアーキテクチャ（Titan VおよびRTX 2080 GPUを含む）はサポートされていません。
## [Setup]()  
  ### [Docker]()  
Apolloはドッカーのコンテナを使い果たすように設計されています。 イメージはこのリポジトリをボリュームとしてマウントし、変更が行われるたびにイメージを再構築する必要はありません。
* Installing Docker CE
Docker CEをインストールするには、公式ドキュメントを参照してください。 また、インストール後の手順を追うことをお勧めします。
* Installing Nvidia Docker
nvidia-dockerをインストールする前に、適切なNvidiaドライバがインストールされていることを確認してください。 nvidiaドライバが正しくインストールされているかどうかをテストするには、端末にnvidia-smiと入力します。 ドライバが正しくインストールされている場合は、次のような出力が表示されます。
```
    +-----------------------------------------------------------------------------+
    | NVIDIA-SMI 390.87                 Driver Version: 390.87                    |
    |-------------------------------+----------------------+----------------------+
    | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
    | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
    |===============================+======================+======================|
    |   0  GeForce GTX 108...  Off  | 00000000:65:00.0  On |                  N/A |
    |  0%   59C    P5    22W / 250W |   1490MiB / 11175MiB |      4%      Default |
    +-------------------------------+----------------------+----------------------+
                                                                                
    +-----------------------------------------------------------------------------+
    | Processes:                                                       GPU Memory |
    |  GPU       PID   Type   Process name                             Usage      |
    |=============================================================================|
    |    0      1187      G   /usr/lib/xorg/Xorg                           863MiB |
    |    0      3816      G   /usr/bin/gnome-shell                         305MiB |
    |    0      4161      G   ...-token=7171B24E50C2F2C595566F55F1E4D257    68MiB |
    |    0      4480      G   ...quest-channel-token=3330599186510203656   147MiB |
    |    0     17936      G   ...-token=5299D28BAAD9F3087B25687A764851BB   103MiB |
    +-----------------------------------------------------------------------------+
```
nvidia-dockerのインストール手順は、公式レポで入手できます。

* Pulling LGSVL Docker image

LGSVLは、このリポジトリとともに使用されるドッカー画像を維持します。 ドッカー画像はこちらから入手できます。

イメージをプルするには、次のコマンドを使用します。

```
docker pull lgsvl/apollo
```

  ### [Cloning the Repository]()  

このリポジトリには、HDマップとローズブリッジ用のサブモジュールが2つ含まれています。 サブモジュールもクローン化されていることを確認するには、次のコマンドを使用します。
```
git clone --recurse-submodules git@github.com:lgsvl/apollo.git
```

  ### [Building Apollo and Rosbridge]()  

今ではすべてがアポロを構築する場所にあるはずです。 Apolloはコンテナから構築する必要があります。 コンテナを起動するには、リポジトリがクローンされたディレクトリに移動し、次のように入力します。

```
./docker/scripts/dev_start.sh
```
これは、コンテナを起動し、いくつかのボリュームをマウントする必要があります。 最初の実行時に最新のボリュームを取得するまでに数分かかることがあります。

To get into the container:
```
./docker/scripts/dev_into.sh
```
Build Apollo:
```
./apollo.sh build_gpu
```

  (optional) to build without gpu:

```
./apollo.sh build
```
Now build rosbrige:
```
cd ros_pkgs
catkin_make
```

## [Launching Apollo Alongside the Simulator]()  

ここでは、Apolloとシミュレータを使用して、点Aから点Bまでの単純な場合についてのみ説明します。

apolloを起動するには、まず前の手順で説明したようにコンテナを起動して入力します。

* To start Apollo:
``` 
./scripts/bootstrap.sh
```
> 注意：/ apolloディレクトリからスクリプトを実行しないと、dreamviewがビルドされていないというエラーが表示されることがあります。

* Launch rosbridge:
```
 ./scripts/rosbridge.sh
```

* Run the LG SVL Simulator (see instructions in the simulator repository)

  * サンフランシスコの地図とXE-Rigged-apollo車両を選択します。
  * GPS、IMU、LIDAR、HDモード、およびテレフォタカメラを有効にします。
  * （オプション）トラフィックを有効にします。

* Open Apollo dreamview in a browser by navigating to: localhost:8888

  * 右上にあるLG SVL 1080車両とサンフランシスコマップを選択します。
  * 左のバーのModule Controllerタップを開きます。
  * ローカリゼーション、知覚、計画、予測、ルーティング、および制御を有効にします。
  * [ルート編集]タブに移動します。
  * レーン・ラインをクリックし、ルートの送信をクリックして目的地を選択します。
  * 車両が目的地までナビゲートするのを見てください。
  * ドッカーコンテナを停止するには、新しいターミナル（ドッカーコンテナではない）のapollo / docker / scriptsにあるdev_stop.shスクリプトを実行します。
