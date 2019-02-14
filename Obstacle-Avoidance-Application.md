Rubedos VIPER™ can be powerful helper if you need more perception on your mobile robot. When it comes to navigation in adaptive environments the most important thing is to perceive surrounding objects and plan its path towards the goal. State of the art solutions use laser scanners which are fast and simple to integrate but have certain limitations, especially when talking about 2D laser scanners - they can miss a lot of obstacles below and above scan line. And here Obstacle Avoidance application comes to help.

## Configuring Laser-scan Volume
VIPER produces pointcloud of the environment which is reconstructed using stereovision technology. This point-cloud is a set of point where each point has XYZ coordinates and RGB color. The density of it comes from selected resolution and the shape is limited by VIPER’s vertical and horizontal FOV’s
A first step is to correctly define VIPER transformation (tf) frames. The camera position is defined by _**cvm_base_link**_ frame with respect to the parent frame (usually a base-link frame of the robot, Fig 2.) and points to the center of 1/4'-UNC mounting hole at the bottom of the VIPER (Fig 1.).
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo7.png)
_Fig. 1. VIPER base link and left/right camera links_

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo8.png)
_Fig. 2. Ground, ceiling and laserscan definition_

The next step is to define volume of the point-cloud which produces laserscan. The volume is limited by ground and ceiling planes which define minimum and maximum object heights to be detected. In VIPER dynamic configuration specify _**cvm_ground_frame**_ which serves as the origin of laserscan and measures transformation from _**cvm_base_link**_ to the ground.

 _NOTE: The pointcloud sometimes has noisy reflections from the ground which produce ghost-points and as a result - ghost obstacles. Thus it’s recommended to raise ground frame about 5cm above the floor to avoid fake objects in the laserscan._

### Ground alignment
When VIPER is fixed on the robot, it’s the right moment to configure cvm_ground_link. If CAD drawings of the robot are available then simply calculate transformation (translation and rotation) and specify in ground link dynamic configuration:
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo1.PNG)
_Fig. 3. VIPER dynamic configuration of the ground frame_

In cases when CAD data is not available the transformation should be calculated manually. It would be helpful to start point cloud viewer (e.g. RViz or ROSTools PointCloudViewer) and place some clearly visible marks on the ground. In the following example here a yellow tape was used to render horizontal ruler about 30 cm above the ground:
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo2.PNG)
_Fig. 4. Ground calibration - yellow ruler tape attached_

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo3.PNG)  
_Fig. 5. Pointcloud view of the calibration scene_

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo4.PNG)  
_Fig. 6. Uncalibrated ground - yellow tape at an angle above ground line_

Changing configuration and observing point-cloud it can be seen that VIPER is fixed at about 0.95 m above the ground and rotated about 20 degrees around Y axis. Now the ground is flat:
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo5.PNG)  
_Fig. 7. Aligned ground - yellow tape is horizontal and above the ground_

### Ceiling height
Having calibrated ground it's a simple task to define ceiling - just play around with height parameter to set laserscan volume.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo6.PNG)  
_Fig. 8. Scanning volume shown in red. Changing height shall include more ore less points into laserscan calculation_

### Laserscan FOV
The laserscan produced from point cloud is an imitation of a real laser scanner which has working field of view. VIPER laserscan also needs FOV to be set which depends on the point where cvm_ground_link has been set. It is important to note that FOV should not be exceeding VIPER viewing volume or the resulting laserscan shall incorrectly report that there are no obstacles at the edge and the navigation planner shall incorrectly draw a route:
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo9.png)
 
_Fig. 9. INCORRECT: Laserscan exceeds VIPER viewing volume_
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/oo10.png)  
_Fig. 10. Correctly configured laserscan FOV_

## Software Interfaces
From here continue on the [VIPER API for ROS](https://rubedos.github.io/viper_ros/html/viper_apps.html#obstacle-detector) or [VIPER API for Windows](https://github.com/rubedos/viper_win) for details how to interface with VIPER on a software level.

## What's next?
Now the laserscan of VIPER is ready to be integrated into navigation stack of your robot. A good place to start your next steps are ROS tutorials:
* [ROS Navigation Tutorial](http://wiki.ros.org/navigation)
* ROS local planners, e.g. [base](http://wiki.ros.org/base_local_planner), [dwa](http://wiki.ros.org/dwa_local_planner), [teb](http://wiki.ros.org/teb_local_planner) and others.
* If you are building non-ROS based navigation then it would make sense to explore [sensor_msgs::LaserScan](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/LaserScan.html) message data structure which is produced by VIPER Obstacle Avoidance application.