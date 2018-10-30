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
* Installing Docker CE
* Installing Nvidia Docker
* Pulling LGSVL Docker image
  ### [Cloning the Repository]()  
  ### [Building Apollo and Rosbridge]()  
## [Launching Apollo Alongside the Simulator]()  