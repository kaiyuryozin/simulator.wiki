Welcome to the simulator wiki!

# A ROS/ROS2 Multi-robot Simulator for Autonomous Vehicles

## Summary

　自律型車両開発者用のUnityベースのマルチロボットシミュレータを紹介します。 私たちは、自律型車両アルゴリズムのテストに集中したい開発者のニーズを満たすことができるオープンソースのすぐに使えるソリューションを提供しています。 現在、MIT DuckieTown、[Autoware](https://github.com/lgsvl/Autoware)、[Apollo](https://github.com/lgsvl/apollo)プラットフォームと統合されており、HDマップを生成し、カスタム統合をほとんど必要とせずにシステム全体のテストと検証にすぐに使用できます。 私たちは、オープンソーシングによるロボティクスと自律型車両開発者の間の共同体を構築したいと考えています。

* [シミュレータのビルド手順](https://github.com/lgsvl/simulator#build)に従って、Apolloでシミュレータを使用するには、[Apolloフォーク](https://github.com/lgsvl/apollo)のガイドに従ってください。
* Autowareでシミュレータを使用するには、シミュレータを作成し、[Autowareフォーク](https://github.com/lgsvl/Autoware)のガイドに従ってください。

## Video

![[https://youtu.be/NgW1P75wiuA](https://youtu.be/NgW1P75wiuA)
](https://camo.githubusercontent.com/b70b42acb88de95d12011ef51c934cbeb89907c2/687474703a2f2f696d672e796f75747562652e636f6d2f76692f7543614f7a725a38776c732f302e6a7067)

[https://youtu.be/NgW1P75wiuA](https://youtu.be/NgW1P75wiuA)

## Build

**Ubuntuホストのためのステップを構築する：**  

1. Install Unity 2018.2.4f1: [https://beta.unity3d.com/download/fe703c5165de/public_download.html](https://beta.unity3d.com/download/fe703c5165de/public_download.html)

**install into the /opt/Unity folder:**


```
chmod +x ~/Downloads/UnitySetup-2018.2.4f1
 ./UnitySetup-2018.2.4f1 --unattended --install-location=/opt/Unity --components=Unity,Windows-Mono
```
Unityを実行し、それがアクティブになっていることを確認してください。

2. Make sure you have [git-lfs](https://git-lfs.github.com/) installed before cloning this repository.

**run Unity and make sure it's activated**

3. Clone simulator from GitHub:
```
 git clone https://github.com/lgsvl/simulator.git
```

4. Run build:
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

**Test simulator:**

5. Run rosbridge:

6. ビルド/シミュレータからシミュレータを起動するロボットとしてマップから "Duckiebot-duckietown-ros1"として "Free Roaming" - > "DuckieDowntown"を選択し、接続されていることを確認して "RUN"をクリックする - 実行中であることを確認して、

7. rvizまたはrqt_image_viewを実行し、トピック "/ simulator / camera_node / image / compressed"のイメージを参照してください。

## Copyright and License

Copyright (c) 2018 LG Electronics, Inc.

This software contains code licensed as described in LICENSE.