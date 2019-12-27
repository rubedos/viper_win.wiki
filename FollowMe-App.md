# FollowMe Application
Rubedos VIPER™ is enabled with AI human detection feature which can be used to make the robot follow a person. Rubedos VIPER™ serves as person position detector with respect to robot origin and it's up for the robot designer to implement the driving part towards given target.

## Tracking person with FollowMe Application
I. The first step is to activate FollowMe application on Rubedos VIPER™ - open [Web Panel](https://rubedos.github.io/viper_ros/html/configuration.html#viper-web-panel) and check if FollowMe Package is activated:
![FollowMe in Web Panel](https://rubedos.github.io/viper_ros/html/_images/web_panel_3-apps-800.png)

II. Launch FollowMe application configurator (apps/FollowMe.exe from [RosTools](https://github.com/rubedos/viper_win/wiki/Downloads)):
![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM1.png)
1. Specify VIPER IP or use button <...> to resolve all devices in the network and select the one to connect.
2. A toolbar with following buttons:
 * ![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM2.png) - "Connect/Disconnect" and "Pause/Resume" streaming.
 * ![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM3.png) - "Shutdown", "Restart" and "Settings" buttons of the VIPER
 * ![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM4.png) - "Enable/Disable FollowMe" and "Object type selector"


3. When connected to Rubedos VIPER™ press "Enable" button (if not enabled yet) to start tracking persons with the device. Point the camera at the group of persons and it shall display rectangles around detected people:
![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM5.png)

4. Now select any person by clicking on it and VIPER starts tracking the person and calculates distance to it:
![](https://github.com/rubedos/viper_win_api/blob/master/_images/FM6.png)


III. Now that application is tracking the target it can be integrated with custom robotic application. Robot system needs to subscribe to the VIPER topic "<prefix>/follow_me/target_position" to receive person 3D coordinates in space and calculate optimal robot path to stay in range with the target. It is recommended to keep the target in the middle of the view to avoid getting lost. VIPER can memorize target features and resume tracking but for limited amount of time (configurable).

## Configuring FollowMe Application
Open VIPER settings by pressing "Settings" button to see available device configuration items. FollowMe app settings are on pages "cvm_follow_me" and "cvm_follow_me/cvm_object_detector". More detailed explanation of the settings can be found [here](cvm_follow_me/cvm_object_detector).

It is possible to follow no only human targets but several more classes - just pick any predefined class from Object type selector and VIPER shall switch to other object types.



