# [Autoware with LG SVL Simulator](https://github.com/lgsvl/Autoware)  

## [Table of Contents]()  

* [General]()  
* [Setup]()  
  * [Requirements]()  
  * [Docker image setup]()  
  * [Simulator Installation]()  
* [Launching Autoware alongside Simulator]()  
* [Copyright and License]()  

## General
　このリポジトリは、ROSベースのオープンソースソフトウェアAutowareのフォークです。 これには、LG Silicon Valley LabのAutonomous Driving Simulatorで実行できるように、Autowareの上にさまざまな修正と変更が含まれています。

Autowareのこのフォークは現在、Autowareリリース1.7（commit a5c516）でリベースされています。

LGSVLシミュレータでAutowareを実行するには、カスタムDockerイメージを構築して実行するのが最も簡単です。 シミュレータのデフォルトのサンフランシスコ環境でAutowareを実行するために必要なHDマップ、ポイントクラウドマップ、および起動スクリプトを含むLGSVLの自動収集データリポジトリを複製する必要もあります。

Autowareは、rosbridge_suiteを使用してシミュレータと通信します。これは、ROSパブリッシャ/サブスクライバとのJSONインターフェイスを提供します。

## Setup
  ### 　Requirements
* Linux operating system
* Nvidia graphics card
  ### 　Docker image setup

Autowareを実行するには、Dockerコンテナを使用することをお勧めします。 現在、Dockerハブに画像を提供していないため、Docker画像を最初に手動で構築する必要があります。  

**Installing Docker CE**  
Docker CEをインストールするには、公式ドキュメントを参照してください。 また、インストール後の手順を追うことをお勧めします。  

**Installing Nvidia Docker**  
nvidia-dockerをインストールする前に、適切なNvidiaドライバがインストールされていることを確認してください。   
nvidiaドライバが正しくインストールされているかどうかをテストするには、端末にnvidia-smiと入力します。  
ドライバが正しくインストールされている場合は、次のような出力が表示されます。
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

  ### 　Simulator Installation
## Launching Autoware alongside Simulator
## Copyright and License