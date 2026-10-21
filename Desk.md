## memo
- Desk = robot.franka.de 
- ロボットに接続して、ブラウザでアクセスするとロボットの設定とかができる
- 操作UIのDeskは、robot.franka.de/desk
- Franka Emikaロボットの操作に使うブラウザベース操作UIのこと
- guiでロック解除したり、shutdownしたりできる。
- Shop floorで動作している（黒い箱の制御PC)？
- ロボットとPCの直接接続の場合は、ブラウザから、robot.franka.deでアクセス
- robot.franka.de/desk, 192.168.0.1/deskは同一。	
- Shop Floor経由の場合は、ブラウザから、Shop FloorのIPアドレスでアクセス
- ip/desk
- FR3とPandaで、機能は同じだと思うが、図などが若干違う
- Shop floorのGateway, DNSなどをちゃんと設定すると，ロボットがOnlineになる．
- デフォルトでは、ブラウザで　https://172.16.0.2

## 接続方法
1. PCとロボットアームを直接接続してアクセス。
    - ブラウザから、robot.franka.de にアクセス。
    - あるいは、ブラウザから、ロボットアームのIPアドレス（デフォルトで、192.168.0.1）にアクセス。

1. Shop Floor経由でアクセス。
    - 同一ネットワーク内のPCからShop floorのIPアドレスにアクセス。
    - この場合、robot.franka.deではアクセスできない。

