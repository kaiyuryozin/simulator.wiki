# Instructions to build standalone executable
* スタンドアロンの実行可能ファイルを作成する手順

## Build steps for Ubuntu host:
* Ubuntuホストのためのステップを構築する：
Unity 2018.2.4f1をインストールしてください：[https://beta.unity3d.com/download/fe703c5165de/public_download.html](https://beta.unity3d.com/download/fe703c5165de/public_download.html)
## install into the /opt/Unity folder:
/opt/Unityフォルダにインストールします。
```
 chmod +x ~/Downloads/UnitySetup-2018.2.4f1
 ./UnitySetup-2018.2.4f1 --unattended --install-location=/opt/Unity --components=Unity,Windows-Mono
```
## run Unity and make sure it's activated
* Unityを実行し、それがアクティブになっていることを確認してください

1. このリポジトリを複製する前に、git-lfsがインストールされていることを確認してください。
1. GitHubのクローンシミュレータ：
```
 git clone https://github.com/lgsvl/simulator.git
```
## Run build:
* ビルドを実行：
```
 mkdir build
 /opt/Unity/Editor/Unity \
    -batchmode \
    -nographics \
    -silent-crashes \
    -quit \
    -buildDestination ./build/simulator \
    -buildTarget Linux64 \
    -executeMethod BuildScript.Build \
    -projectPath . \
    -logFile /dev/stdout
```
## Test simulator:
* テストシミュレータ：

1. Run rosbridge: rosbridgeを実行する：
```
   roslaunch rosbridge_server rosbridge_websocket.launch
```
1. Run simulator from build/simulator Choose "Free Roaming" -> "DuckieDowntown" as map -> "Duckiebot-duckietown-ros1" as robot make sure it's connected, click "RUN" - make sure it's running, you can operate the robot
```
build/simulatorから"Free Roaming" -> "DuckieDowntown"を選択、
次に、map -> "Duckiebot-duckietown-ros1"を選択、ロボットが接続されていることを確認し、 
"RUN"ボタンを押してください。
 - それが実行されていることを確認後、ロボットを操作することができます
```
1. rvizまたはrqt_image_viewを実行し、トピック "/simulator/camera_node/image/compressed"のイメージを参照してください。