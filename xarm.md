# Links
## API
- https://github.com/xArm-Developer/xArm-Python-SDK
- https://github.com/xArm-Developer/xarm_ros
- https://github.com/xArm-Developer/xarm_ros2

# 初期設定
- 接続・配線
  - 付属の接続マニュアル通りにつなげばOK.
  - ロボットのIPアドレスを変える前は, IPが自動で割り振られないように，ロボットとPCを直接接続しておいた方が良い.
- PCのネットワーク設定
  - xarmと同じLANネットワークにする必要があるので，ネットワーク設定から，新規接続を作って設定する．(xarmのデフォルトは, 192.168.1.xxx)
    - IP: 192.168.1.100
    - ネットマスク: 255.255.255.0
    - 他は空欄でよい.
- UFactory Studio (GUI) への接続
  - ブラウザで, 192.168.1.xxx:18333 とうつ
- IPアドレスの変更
  - UFactory Studioで, 変更できる.
## 力センサ
- 取付
  - 付属のマニュアルの通りに本体に組み付ける
- UFactory Studioでの設定
  - Settings -> Externals -> Torque Sensor
  - いくつかのトグルをオンにする．
  - Payload Identificationを実行する. ロボットが動き,力センサ情報(質量, 慣性など)を同定してくれる．
    - **注意**: グリッパを取り付けたらもう一度行う必要がある.(手先の重さが変わるので)
- memo
  - Manual Mode: ロボットを手で動かせるようになる.xyz rpyの可動軸を指定できる


# 作業ログ
## xarm6
### 2025/12/17
- IPアドレスの変更 
- todo
  - カメラスタンドの設計(bio gripperはカメラスタンドの向きが合わない)

## xarm7
### 2025/12/16
- IPアドレスの変更
  - 192.168.0.234 (<- 192.168.1.234)
  - DNS1: 192.168.0.1 (<- 192.168.1.1)
  - BroadCast: 192.168.0.255 (<- 192.168.1.255)
  - Routers: 192.168.0.1 (<- 192.168.1.1)
とした.
- 力センサ+グリッパの取り付け&セットアップ
