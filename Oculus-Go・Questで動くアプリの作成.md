アプリがOculus Go/Questに転送され実行されるVRアプリを作る一連の作業は以下の通り
- 新規プロジェクトで3Dテンプレートを選ぶ
- プラットフォームをAndroidに切り替える
- Player Settingsを設定する
- XR Plugin Managementをインストールし設定する

## 新規プロジェクトで3Dテンプレートを選ぶ
作成場所はどこでも良い

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/1.png)

## プラットフォームをAndroidに切り替える
File>Build Settings…メニューで出てくるBuild Settings画面でAndroidを選択しSwitch Platformボタンを押す。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/2.png)

## Player Settingsを設定する
上述のBuild Settings画面からPlayer Settings…ボタンを押してPlayer Settings画面を出す。
この中のOther Settingsグループで以下の変更を行う。

- Graphic APIsのリストの先頭をOpenGLESにする
- IdentificationのPackage Nameを指定する

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/3.png)

### Graphic APIsのリストの先頭をOpenGLESにする
Oculus Goの場合、Vulkanでは表示されない。項目左の取手をドラッグしてOpenGLESを先頭にする。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/4.png)

### IdentificationのPackage Nameを指定する
AndroidアプリなのでPackage Nameを設定する。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/5.png)

他のアプリと衝突しなければ良い。<br/>
Androidのアプリはこの文字列で識別されるので、既存のアプリのPackage Nameと同じ名前にしてしまうと、そのアプリが上書きされることになる。
衝突を避ける無難な方法として、自分のドメインを持つものはドメインを逆に表記し、作成するアプリごとに一意の名前をドットで結ぶ方法がある。
```
jp.mydomain.hello
```
自分のドメインを持っていないなら、メールアドレス等を利用する。例えばメールアドレスが
```
myname@gmail.com
```
なら
```
com.gmail.myname.hello
```
とすれば衝突はほぼ避けられる。

## XR Plugin Managementをインストールし設定する
XR Plugin ManagementタブでInstall XR Plugin Managementボタンを押す。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/6.png)

インストールが終わりXR Plugin Management画面が出たらOculusにチェックを入れる。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/7.png)

## Build and Run
File>Build and Runメニューを選ぶ。

初めてビルドする時は、どこにapkファイルを置くか聞かれるので、任意の場所と任意のapkファイル名を指定する。指定すればビルドが始まり、apkファイルが作られ、Oculus Go/Quest側に転送される。<br/>
ゴーグルをかぶると青空が見えるはず。ただし、この状態での画面はゴーグルを被った頭の動きに追随しない。

起動されたアプリは他のアプリ同様にホームボタンで終了できる。<br/>
Build and RunしたアプリはOculus Go/Quest内ではライブラリの「提供元不明のアプリ」内に入っているので、そこからいつでも呼び出せる。

# VRアプリらしくゴーグルの動きで視点を変えられるようにする
ゴーグルを被った頭の動きに視点を追随させたければ、Unity Asset StoreからOculus integrationをインストールしOVRCameraRigを使う。

Oculus integrationを使わずXR Pluginをインストールした時点で用意されるXRアセットを使う方法もあるようだが未調査。

## Oculus integrationのインストール
プロジェクトウィンドウのAsset Storeタブ（無ければWindow>Asset Storeメニュー）を選び、Unity Asset Store画面にする。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/8.png)

Oculus integrationを探しDownloadボタンを押す。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/9.png)

ダウンロード後はボタン名がimportに変わっているので押してOculus integration アセット群をimportする。

importする項目を並べた画面が出るが、初期状態の選択のままimportボタンを押せば良い。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/10.png)

import中はOVRPluginをアップデートするか等、いくつかの確認を求められるが、基本アップデートを選べば良い。
アップデートに際しプロジェクトのリスタートも要求されるが、こちらも受け入れる。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/11.png)

## OVRCameraRigの実体化
Oculus integration AssetsからOculus/VR/PrefabsにあるOVRCameraRigをSampleScene（新規作成時に自動的に用意される）にドラッグ＆ドロップして実体化する。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/12.png)

これで、ゴーグルの動きで視点を変えられるようになる。
この時点で、元々のMain Cameraの方は削除して良い。放置しても特に問題はない。
## 終わりに
SampleSceneには太陽と空しかないので、試しに立方体でも置くとわかりやすい。<br/>
GameObject>3D Object>Cubeメニューを選ぶと立方体が追加されるのでposition[0,0,1]に配置する。<br/>

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/13.png)

OVRCameraRigの方はposition[0,0,0]、Rotation[0,0,0]にしておけば、ゴーグルをかけた時に目の前に立方体が現れる。

![](https://github.com/Takahiro-Kunii/go-oculus-go/blob/master/docs/wiki/hello/14.png)
