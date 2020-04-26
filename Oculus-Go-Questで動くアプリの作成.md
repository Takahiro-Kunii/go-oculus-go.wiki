Welcome to the go-oculus-go wiki!

# 作成したアプリをOculus Go/Questに転送し実行させる
アプリがOculus Go/Questに転送され実行されるようにするために必要な作業は以下の通り
- プラットフォームをAndroidに切り替える
- Player Settingsを設定する
- XR Plugin Managementをインストールし設定する

## プラットフォームをAndroidに切り替える
File>Build Settings…メニューで出てくるBuild Settings画面でAndroidを選択しSwitch Platformボタンを押す。

## Player Settingsの設定する
上述のBuild Settings画面からPlayer Settings…ボタンを押してPlayer Settings画面を出す。
この中のOther Settingsグループ内にある以下を設定する。
- Graphic APIsのリストの先頭をOpenGLESにする
- IdentificationのPackage Nameを指定する

### Graphic APIsのリストの先頭をOpenGLESにする
Oculus Goの場合、Vulkanでは表示されない。
### IdentificationのPackage Nameを指定する
AndroidアプリなのでPackage Nameを設定する。

他のアプリと衝突しなければ良い。自分のドメインを持つものはドメインを逆に表記し、作成するアプリごとに一意の名前をドットで結ぶ。
```
jp.mydomain.dance
```
自分のドメインを持っていないなら、メールアドレス等を使えばよい。例えばメールアドレスが
```
myname@gmail.com
```
なら
```
com.gmail.myname.dance
```
## XR Plugin Managementをインストールし設定する
XR Plugin ManagementタブでInstall XR Plugin Managementボタンを押す。

インストールが終わりXR Plugin Management画面が出たらOculusにチェックを入れる。

## Build and Run
File>Build and Runメニューを選ぶ。

初めてビルドする時は、どこにapkファイルを置くか聞かれるので、任意の場所とapkファイルの名前を指定する。

指定すればビルドが始まり、apkファイルが作られ、Oculus Go/Quest側に転送される。

ただし、この状態でのアプリはゴーグルを被った頭の動きに追随しない。

# VRアプリらしくゴーグルの動きで視点を変えられるようにする

## Oculus integrationのインストール
Unity Asset StoreでOculus integrationを探しDownloadボタンを押す。

Downloadボタンは、ダウンロード後にボタン名がimportに変わっているので押してimportする。

importする項目を並べた画面が出るが、初期状態の選択のままimportボタンを押す。

import中はOVRPluginをアップデートするか等、いくつかの確認を求められるが、基本アップデートを選べば良い。
アップデートに際しプロジェクトのリスタートも要求されるが、こちらも受け入れる。

## OVRPlayerControllerの実体化
AssetsからOculus/VR/PrefabsにあるOVRPlayerControllerをSceneにドラッグ＆ドロップして実体化する



## トゥーンシェーダー
トゥーンシェーダーとしてUnityちゃんのトゥーンシェーダーを利用する。
https://unity-chan.com