# [Autoware with LG SVL Simulator](https://github.com/lgsvl/Autoware)  

## [Table of Contents]()  

* [General]()  
* [Setup]()  
  * [Requirements]()  
  * [Docker image setup]()  
  * [Simulator Installation]()  
* [Launching Autoware alongside Simulator]()  
* [Copyright and License]()  

## [General](https://github.com/lgsvl/simulator#getting-started)
　このリポジトリは、ROSベースのオープンソースソフトウェアAutowareのフォークです。 これには、LG Silicon Valley LabのAutonomous Driving Simulatorで実行できるように、Autowareの上にさまざまな修正と変更が含まれています。

Autowareのこのフォークは現在、Autowareリリース1.7（commit a5c516）でリベースされています。

LGSVLシミュレータでAutowareを実行するには、カスタムDockerイメージを構築して実行するのが最も簡単です。 シミュレータのデフォルトのサンフランシスコ環境でAutowareを実行するために必要なHDマップ、ポイントクラウドマップ、および起動スクリプトを含むLGSVLの自動収集データリポジトリを複製する必要もあります。

Autowareは、rosbridge_suiteを使用してシミュレータと通信します。これは、ROSパブリッシャ/サブスクライバとのJSONインターフェイスを提供します。

## [Setup]()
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
nvidia-dockerのインストール手順は、公式レポで入手できます。

**Building LGSVL Autoware Docker image**  

クローニングにはGit LFSをインストールする必要があります。 Git LFSをまだインストールしていない場合は、以下の手順に従ってください。  

このリポジトリをホームディレクトリにクローンし、lgsvl_developブランチをチェックアウトしてください：  

```
$ git clone --recurse-submodules git@github.com:lgsvl/autoware.git -b lgsvl_develop
```
Dockerイメージを作成します。 これには時間がかかるはずです。
```
$ cd autoware/docker/generic
$ ./build.sh kinetic
```
これで、autoware-kineticという名前のDockerイメージが作成されます。  

また、LGSVLのautoware-dataリポジトリが必要です。このリポジトリには、シミュレータで実行するためのマップファイルと起動スクリプトが含まれています。 このリポジトリはGit LFSも使用します。  

autoware-dataリポジトリをクローンします：  
```
$ mkdir ~/shared_dir && cd ~/shared_dir
$ git clone git@github.com:lgsvl/autoware-data.git
```
Dockerコンテナを起動し、Autowareを実行する準備が整いました。 コンテナを起動します。  
```
$ cd ~/autoware/docker/generic
$ ./run.sh kinetic
```
これで、ユーザ名autowareでコンテナにログインする必要があります。  

  ### 　Simulator Installation

ここのシミュレータGithubページの指示に従ってください。

## Launching Autoware alongside Simulator

Autowareを起動するには、前のセクションで説明したように、まずDockerコンテナを起動します。

コンテナの内部で、Autoware：
```
utoware@[MY_DESKTOP]:~$ cd ~/autoware/ros
autoware@[MY_DESKTOP]:~$ ./run
```
ランタイムマネージャ用のGUIと同様に、いくつかの端末が開きます。 ランタイムマネージャで、「クイックスタート」タブをクリックし、〜/ shared_dir/autoware-data/my_launchから次の起動ファイルを読み込み、各テキストボックスの右側にある「Ref」をクリックします。 

![](https://github.com/lgsvl/Autoware/raw/lgsvl_develop/docs/images/readme-runtime-manager.png)   

[マップ]をクリックして、HDマップに関する起動ファイルを読み込みます。 正常に読み込まれると、「参照」ボタンの右側に「OK」が表示されます。 その後、 "Sensing"をクリックすると、rosbridgeが起動します。

LG SVLシミュレータを実行し、ロボットの "SanFrancisco"マップと "XE_Rigged-autoware"を選択します。 "my_sensing_simulator.launch"がロードされた後、シミュレータは "Connected"と表示され、シミュレータがrosbridgeサーバとの接続を確立したことを示します。

![](https://github.com/lgsvl/Autoware/raw/lgsvl_develop/docs/images/readme-simulator.png)  

「実行」をクリックすると、サンフランシスコの通りに車両が表示されます。 左側で、[Enable GPS]と[Enable LIDAR]のチェックボックスをオンにします。

Autoware Runtime Managerで、他の起動ファイルのロードを続けます。「Localization」をクリックし、「Ref」の右側に表示されるまで待ちます。 「検出」、「ミッションプランニング」、「モーションプランニング」の順にクリックします。

その後、 "Rviz"をクリックしてRvizを起動します。マップ内の車両のベクトル地図と位置が表示されます。

車両のドライブを見るには、Rvizの「2D Nav Goal」をクリックし、目的地点をクリックして実行可能な方向（走行レーンの方向）にわずかにドラッグして、目的地のポーズをプランナに与えます。 車両は経路を計画し、目的地に向かって走行を開始する必要があります。

## Copyright and License

This software contains code licensed as described in LICENSE.