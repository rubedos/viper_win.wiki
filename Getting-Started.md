* [Installing Rubedos VIPER™ Perception System](#installing-rubedos-viper-perception-ystem)
* [Typical Operational Setup](#typical-operational-setup)
* [Development and Configuration Setup](#development-and-configuration-setup)
* [Electrical and Data Interfaces](#electrical-and-data-interfaces)
* [Mechanical Interfaces](#mechanical-interfaces)
* [Typical VIPER Mounting Positions](#typical-viper-mounting-positions)
* [Configuring Rubedos VIPER™ Perception System](#configuring-rubedos-viper-perception-system)
* [Software Interfaces](#software-interfaces)


***


# Installing Rubedos VIPER™ Perception System
Perception System Rubedos VIPER™ (or VIPER for short) is designed to be a component of other smart systems - robotics, industrial, surveillance, aerial etc. which are in demand of precise environment data analysis using stereoscopic passive imaging technology and fast parallel computing (NVidia® Jetson TX2 powered by CUDA) in a single unit.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image1.png)
_Fig. 1.Rubedos VIPER™ Perception System unit._


## Typical operational setup
Perception System typically is hosted by a computer which consumes its sensing data - raw or pre-processed. For instance when Rubedos VIPER™ is installed on mobile robotic platform then main computer of the robot should read data over ethernet form Perception System using ROS protocols. In most cases host system should be ROS aware but its still possible to host the system on MS Windows platforms.

Rubedos VIPER™ can be powered by 12-24V DC and usually it’s a battery on the host system. It’s important to note that Perception System is a computer and it does not start booting up automatically when power is connected. It’s necessary to install a switch in the host system that is latched shortly when the system must start (see technical datasheets in download section). To shut it down a ROS service must be called (check SDK documentation for details).

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image2.png)
_Fig. 2 Operational setup of VIPER in the Host system_


## Development and configuration setup
The system setup for developing, evaluation and configuration of the VIPER is not much different than operational but sometimes host system is not available or under development yet, so host battery can be replaced by AC adapter + PowerBox supplied by Rubedos. And as for development computer it can be easily plugged into same Ethernet network and VIPER becomes easily accessible via regular ROS methods or SSH terminal.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image4.png)
_Fig. 3. Development, configuration and evaluation setup_

## Electrical and Data Interfaces
Rubedos VIPER™ Perception System has following interfaces:
* 6 pin 12-24V DC power supply connector, IP68. [[pinout](https://github.com/rubedos/viper_win/wiki/Downloads#technical-datasheets)]
* 1GB Ethernet connector, IP68. [[pinout](https://github.com/rubedos/viper_win/wiki/Downloads#technical-datasheets)]
* USB 2.0 connector (for OTG only), IP68.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image9.png)
_Fig. 4. External interfaces of the VIPER unit_


## Mechanical Interfaces
Rubedos VIPER™ Perception System has mounting holes on top and bottom of the housing depending on installation method - hanging or on top of the mounting frame. 
_NOTE: It is recommended to install Rubedos VIPER™ Perception System in a way that its bottom housing is in contact with any heat absorbing and dissipating frame surface as much as possible - for heat dissipation!_

Be advised that the bottom part has 1/4-20 UNC thread which is a standard for consumer electronics tripod mounts - for development convenience.

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image8.png)![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image11.png)
_Fig. 5. Mounting holes on top and bottom of the housing._

During operation the device needs unobstructed view for the front facing pair of imaging sensors. The device has vertical and horizontal fields of view (depending on the lens selection) that should be covering as much as possible of the observation area.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image7.png)

_Fig. 6. Horizontal FOV is about 70 degrees wide. Normal operating range is between 1 to 15m (although points can be measured for up to 50m). Vertical FOV is about 40 degrees_

In cases of mobile robotic vehicle Rubedos VIPER™ Perception System shall be installed together with other sensors, like safety 2D laser radars (LIDARS). They cover large horizontal field of views (180-270 degrees) but only in 2D at certain height. Make sure that installing Rubedos VIPER™ FOV’s are covering as much space  as it is left uncovered by LIDAR.
For example, the following pictures show the scene and a robot equipped with a LIDAR and Rubedos VIPER™. Data from LIDAR only show a slice of the scene which makes it hard to estimate where the exits are while point-cloud from Rubedos VIPER™ provide additional insight about environment objects and shapes. It is best to use a combination of both sensors to collect the data and perform fusion.

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image5.png)
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image6.png)
_Fig. 8. The environment views as seen by LIDAR and VIPER_

## Typical VIPER mounting positions
The system mounting position should be designed with respect to the robot operation mode and expected environment specifics. When blindspot is of low significance, the most convenient position would be front of the robot (Fig 9).
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image12.png)
_Fig. 9. VIPER mounted at the front of the platform._

Alternatively the sensor system can be mounted close to the ground and pitched 12-20 degrees upwards. In this position maximum volume covers volume above ground surface. It’s convenient for use cases like follow-the-human because person is detected at the optimal distance (Fig 10).
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image13.png)
_Fig. 10. VIPER mounted at close to the ground and pitched upwards_

It is convenient to attach VIPER at the back of the platform to reduce the blindspot effect. However be advised that sensors of the system must not be obstructed by payloads or robot body.
![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image10.png)
_Fig. 11. VIPER mounted at the back of the robot to reduce blindspot effect_

## Configuring Rubedos VIPER™ Perception System
The device initial configuration is accessible via web browser, simply enter device IP address in the URL bar. If you don't know the IP address [use network discovery function](https://rubedos.github.io/viper_ros/html/getting_started.html#viper-discovery) (e.g. via [ROSTools RVizWin](ROS-Tools-for-Windows#rvizwin) application).  
Make sure to set device namespace ("VIPER instance prefix") and activate the applications that you want to work with. It is also recommended to check if newer software version is available and launch an update.  
Also check [VIPER configuration guide](https://rubedos.github.io/viper_ros/html/configuration.html#viper-web-panel) for details.

## Software Interfaces
Rubedos VIPER™ Perception System is running Robot Operating System framework (16.04, kinetic kame) on Ubuntu 16.04 and thus main software interfaces are ROS topics and services. There are several deployment cases available but in all cases ROS layer is the main communication driver between VIPER and its client.

![](https://github.com/rubedos/viper_win/blob/master/Documentation/_images/image14.png)
_Fig. 12. Software deployment when the host system is ROS Master_

In a typical setup when host system is ROS master then VIPER must be configured to provide topics to external ROS master directly and the integration is trivial. Check SDK/API documentation for detail

