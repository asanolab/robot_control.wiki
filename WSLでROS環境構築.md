# rvizの設定
## libGL error  
xlaunchの設定で，-nowgl をつける  
https://note.com/sig_eng/n/n90e186131d1d

## セグフォする  
Qtを最新にする
```
sudo add-apt-repository universe
sudo apt-get update
sudo apt-get install qt5-default qtcreator -y
```
https://qiita.com/rkoyama1623/items/de467c6b954a6df638c8


# シリアル(Arduino)を認識できるようにする
## 参考
- https://devblogs.microsoft.com/commandline/connecting-usb-devices-to-wsl/
- https://zenn.dev/axt/articles/770499e1e65a24

## Setup
- windows11(10でもOK)
- kernelは，5.10.60.1 or later. 
- WSL2
- usbipd-win

### kernel
kernelは，uname -aで確認.   
updateする場合は，powershell(管理者権限)で
```
wsl --update
```

## attachする  
powershell(管理者権限)で以下のように状態を確認し,  
```
PS C:\Users\asano> usbipd wsl list
BUSID  VID:PID    DEVICE                                                        STATE
1-1    046d:085c  c922 Pro Stream Webcam, C922 Pro Stream Webcam                Not attached
1-3    0bda:8771  Realtek Bluetooth 5.0 Adapter                                 Not attached
1-4    0483:5740  USB シリアル デバイス (COM4)                                  Not attached
```
該当のBUSIDをatatchする．
```
> usbipd wsl attach --busid 1-4
```
すると，Ubuntu側で/dev/ttyACM0が現れるので，権限を与える
```
sudo chmod 666 /dev/ttyACM0
```





