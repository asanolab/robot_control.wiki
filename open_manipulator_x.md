# manual  
https://emanual.robotis.com/docs/en/platform/openmanipulator_x/quick_start_guide/ 
 

# 動かし方
ArduinoとROSで動かす２パターンがある。 
## Arduino(OpenCR + proccesing)で動かす 
- OpenCRをarduinoのボードに登録 
- processingのインストール 
https://github.com/ROBOTIS-GIT/open_manipulator_processing 
  
## ROSで動かす 
(マニュアルの引数が古いので注意. x usb_port） 

``` 
roslaunch open_manipulator_controller open_manipulator_controller.launch dynamixel_usb_port:=/dev/ttyACM0 baud_rate:=1000000 
roslaunch open_manipulator_description open_manipulator_rviz.launch use_gui:=true 
``` 

## move-itで動かす 
上のは落として（コントローラはこちらでも上げるようになっているので重複してしまう。） 
``` 
roslaunch open_manipulator_controllers joint_trajectory_controller.launch sim:=false usb_port:=/dev/ttyACM0 
``` 


