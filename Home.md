Welcome to the simulator wiki!

# [A ROS/ROS2 Multi-robot Simulator for Autonomous Vehicles](https://github.com/lgsvl/simulator#a-rosros2-multi-robot-simulator-for-autonomous-vehicles)

## [Introduction](https://github.com/lgsvl/simulator#introduction)

　自律型車両開発者用のUnityベースのマルチロボットシミュレータを紹介します。 私たちは、自律型車両アルゴリズムのテストに集中したい開発者のニーズを満たすことができるオープンソースのすぐに使えるソリューションを提供しています。 現在、[MIT DuckieTown](https://github.com/lgsvl/duckietown2)、[Autoware](https://github.com/lgsvl/Autoware)、[Apollo](https://github.com/lgsvl/apollo)プラットフォームと統合されており、HDマップを生成し、カスタム統合をほとんど必要とせずにシステム全体のテストと検証にすぐに使用できます。 私たちは、オープンソーシングによるロボティクスと自律型車両開発者の間の共同体を構築したいと考えています。

* [シミュレータのビルド手順](https://github.com/lgsvl/simulator#build)に従って、Apolloでシミュレータを使用するには、[Apolloフォーク](https://github.com/lgsvl/apollo)のガイドに従ってください。
* Autowareでシミュレータを使用するには、シミュレータを作成し、[Autowareフォーク](https://github.com/lgsvl/Autoware)のガイドに従ってください。

## [Video](https://github.com/lgsvl/simulator#video)

![[https://youtu.be/NgW1P75wiuA](https://youtu.be/NgW1P75wiuA)
](https://camo.githubusercontent.com/b70b42acb88de95d12011ef51c934cbeb89907c2/687474703a2f2f696d672e796f75747562652e636f6d2f76692f7543614f7a725a38776c732f302e6a7067)

[https://youtu.be/NgW1P75wiuA](https://youtu.be/NgW1P75wiuA)

## [Getting Started](https://github.com/lgsvl/simulator#getting-started)

　快適なパフォーマンスとフレームレート（知覚に関連するタスク用）でシミュレータを実行するには、高性能のデスクトップが必要です。　　
以下は、高品質なシミュレータを実行するために必要な推奨システムです。 私たちは現在、パフォーマンスの改善に取り組んでいます..

### [Recommended system:]()

* 4 GHz Dual core CPU
* Nvidia GTX 1080
* Windows 10 64 Bit  

　シミュレータの実行を開始する最も簡単な方法は、Unityでプロジェクトとして開き、Unity Editor内で実行することです。  
それ以外の場合は、Unityプロジェクトをスタンドアロンの実行可能ファイルに構築できます。   
現在、Windowsでシミュレータを実行すると、Linuxで実行するよりもパフォーマンスが向上します。

### [Steps for starting simulator in Unity Editor](https://github.com/lgsvl/simulator#steps-for-starting-simulator-in-unity-editor)

1. Unity 2018.2.4をインストールします。    
Windowsのリンク：https://unity3d.com/get-unity/download/archive  
Linuxのリンク（2018.2.4f1）：https://beta.unity3d.com/download/fe703c5165de/public_download.html  

1. [Git LFS](https://git-lfs.github.com/)をインストールします。  
 このリポジトリにはいくつかの大きなファイルが含まれているので、[Git LFS](https://git-lfs.github.com/)でクローン/アップロードを高速化します。  
これはこのプロジェクトのリポジトリを複製するための要件であり、[Git LFS](https://git-lfs.github.com/)がなければ適切に設定することはできません。

1. Githubからこのリポジトリをクローン：   git clone https://github.com/lgsvl/simulator.git  
Unity Editorを開き、インストールされている場所に移動してUnity実行可能ファイルを起動します。

1. 手順3でクローン作成したシミュレータプロジェクトを、シミュレータフォルダを選択して開きます。

1. シミュレータを実行します。   
Project panelの左下にある Assets->Scenes にナビゲートします。   
次に、 "MENU"（その隣にあるUnityアイコン付き）をダブルクリックしてシーンをロードします。  
エディタの上部にあるPlay buttonをクリックして、シミュレータを起動します。

![](https://github.com/lgsvl/simulator/raw/master/Docs/images/readme-editor-menu.png)  

### [Build standalone executable](https://github.com/lgsvl/simulator#build-standalone-executable)

Unity Editorで実行しないでスタンドアローンの実行可能ファイルを自分でビルドしたい場合は、[こちらの手順](https://github.com/lgsvl/simulator/blob/master/Docs/build-instructions.md)に従ってください。

## [Simulator Instructions](https://github.com/lgsvl/simulator#simulator-instructions)

* シミュレータを起動すると、メインメニューが表示されます。 現在、フリーローミングモードのみがサポートされています。 [無料ローミング]をクリックします。
* 適切な地図と車両を選択します。 標準設定の場合は、地図の場合は「SanFrancisco」を選択し、ロボットの場合は「XE_Rigged-apollo」を選択します。 AutowareまたはApolloと接続する場合は、シミュレータがrosbridgeとの接続を確立していることを確認してください。 「実行」をクリックして開始します。 rosbridgeとの確立された接続がない場合、プログラムは実行を許可しません。 これを回避してシミュレータ環境をテストするには、Shiftキーを押しながら[実行]をクリックします。
* 車両/ロボットは、選択されたマップ環境の内部にスポーンする必要があります。 現在のキーボードショートカットとコントロールのすべての説明については、[ここをクリック](https://github.com/lgsvl/simulator/blob/master/Docs/keyboard-shortcuts.md)してください。
* シミュレータを使用してプラットフォームを実行する手順については、それぞれの[Autoware](https://github.com/lgsvl/Autoware)および[Apollo](https://github.com/lgsvl/apollo)リポジトリのガイドに従ってください。   

![](https://github.com/lgsvl/simulator/blob/master/Docs/images/readme-simulator.png)  

### [Guide to simulator functionality](https://github.com/lgsvl/simulator#guide-to-simulator-functionality)

[ここ](https://github.com/lgsvl/simulator/blob/master/Docs/keyboard-shortcuts.md)で、現在利用可能な機能と、シミュレータを使用するためのキーボードショートカットのガイドをご覧ください。  

## [Contact](https://github.com/lgsvl/simulator#contact)
Please feel free to provide feedback or ask questions by creating a Github issue. For inquiries about collaboration, please email Dmitry Zelenkovsky at dmitry.zelenkovsky@lge.com.

## [Copyright and License](https://github.com/lgsvl/simulator#copyright-and-license)
Copyright (c) 2018 LG Electronics, Inc.

This software contains code licensed as described in LICENSE.

