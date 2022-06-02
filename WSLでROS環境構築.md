
# rvizが起動しない
- libGL error  
xlaunchの設定で，-nowgl をつける  
https://note.com/sig_eng/n/n90e186131d1d

- セグフォする  
Qtを最新にする
```
sudo add-apt-repository universe
sudo apt-get update
sudo apt-get install qt5-default qtcreator -y
```
https://qiita.com/rkoyama1623/items/de467c6b954a6df638c8
