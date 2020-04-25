Welcome to the go-oculus-go wiki!

## プラットフォームの切り替え
Androidに切り替える

File>Build Settings…メニューで出てくる画面でAndroidを選択しSwitch Platformボタンを押す。

## Oculus integrationのインストール
Unity Asset StoreでOculus integrationを探しDownloadボタンを押す。

Downloadボタンは、ダウンロード後にボタン名がimportに変わっているので押してimportする。

importする項目を並べた画面が出るが、初期状態の選択のままimportボタンを押す。

import中はOVRPluginをアップデートするか等、いくつかの確認を求められるが、基本アップデートを選べば良い。
アップデートに際しプロジェクトのリスタートも要求されるが、こちらも受け入れる。

## Player Settingsの設定
Build Settingsを開きPlayer Settings…ボタンを押してPlayer Settings画面を出す。
- レンダラーをOpenGLESにする
- Bundle IDを指定する

### レンダラーをOpenGLESにする
Oculus Goの場合、Vulkanでは表示されない。
### Bundle IDを指定する
AndroidアプリなのでBundle IDを設定する。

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
XR Plugin ManagementタブでInstall XR Plugin Managementボタンを押す。

インストールが終わりXR Plugin Management画面が出たらOculusにチェックを入れる。

## Build and Run
File>Build and Runメニューを選ぶ。

初めてビルドする時は、どこにapiファイルを置くか聞かれるので、任意の場所とapiファイルの名前を指定する。

指定すればビルドが始まり、apiファイルが作られ、Oculus Go/Quest側に転送される。

ただし、この状態でのアプリはOculus Go/Questの動きに追随しない。

## OVRPlayerControllerの実体化
AssetsからOculus/VR/PrefabsにあるOVRPlayerControllerをSceneにドラッグ＆ドロップして実体化する



## トゥーンシェーダー
トゥーンシェーダーとしてUnityちゃんのトゥーンシェーダーを利用する。
https://unity-chan.com