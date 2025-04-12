Global navigation satellite systems (GNSS) provide ground-truth data for outdoor robot navigation. This includes the US's Global Positioning System (GPS), Russia's Global Navigation Satellite System (GLONASS), China's BeiDou Navigation Satellite System (BDS), and the EU's Galileo. This guide provides instructions for reading satellite data from the [u-blox ZED-F9P GNSS Module](https://www.u-blox.com/en/product/zed-f9p-module) using Windows and Linux+ROS.

# Sanity Check on Windows using u-center

While the end-goal is to integrate the GNSS module with ROS on Linux, [u-center](https://www.u-blox.com/en/product/u-center) is a powerful Windows software to evaluate GNSS performance. Since we are using the ZED-F9P, make sure to install u-center and not u-center 2.

## Connect to the GNSS Module

The simplest setup is to connect the computer to the ZED-F9P module with a multiband antenna attached to it via USB. The [SparkFun GPS-RTK Dead Reckoning Kit](https://www.sparkfun.com/sparkfun-gps-rtk-dead-reckoning-kit-sma.html) is an easy way to achieve this.

Once the GNSS is module is connected to the computer, open u-center. On the menu bar, click Receiver -> Connect with a high baud rate (115200 or 230400) to receive data from the ZED-F9P. You should now start seeing satellite data, GPS fix, signal strength, etc.

## Achieve Greater Accuracy using NTRIP

[Networked Transport of RTCM via Internet Protocol (NTRIP)](https://www.u-blox.com/en/technologies/what-is-ntrip) allows the streaming of GNSS data over the internet. While standalone GNSS receivers are only able to achieve meter-level positional accuracy, [Real-Time Kinematic (RTK)](https://www.u-blox.com/en/technologies/rtk-real-time-kinematic) correction messages sent over NTRIP from base stations at well-known locations can improve accuracy up to centimeter-level.

### Accessing Public NTRIP Services for RTK

We can access free NTRIP services provided by [New York](https://cors.dot.ny.gov) and [Massachusetts](https://macors.massdot.state.ma.us). The following steps will be for the NY NTRIP service, but similar steps apply for the MA service as they have near-identical UI. Since the MA base station is closer to MIT campus, it is recommended to use the MA service instead to achieve higher accuracy.

1. Go to cors.dot.ny.gov and register/sign in
2. Go to RTN Ports/Mount Points in the sidebar to view possible mount points
3. Choose the mount point and port you need. The table below shows the typical mount points for the two services:

| Info       | NY             | MA                            |
| ---------- | -------------- | ----------------------------- |
| Endpoint   | rtn.dot.ny.gov | macorsrtk.massdot.state.ma.us |
| Port       | 8080           | 10000                         |
| Mountpoint | near_msm       | RTCM3_NEAR                    |
4. Open u-center and go to Receiver->NTRIP Client...
5. Enter the following information (you may use different mount points, these are just the recommended values):

| Service | Address                       | Port  | Username     | Password     | NTRIP mount point |
| ------- | ----------------------------- | ----- | ------------ | ------------ | ----------------- |
| NY      | rtn.dot.ny.gov                | 8080  | SBC username | SBC password | near_msm          |
| MA      | macorsrtk.massdot.state.ma.us | 10000 | SBC username | SBC password | RTCM3_NEAR        |

6. Click OK to start receiving correction data. You should now see the GNSS accuracy significantly improve.

# Sanity Check on Linux using xgps

While u-center is a much more powerful software, the [xgps client](https://gpsd.gitlab.io/gpsd/xgps-sample.html) can be a quick way to confirm the GNSS system is properly functioning on Linux.

1. Install `gpsd` and `gpsd-clients`. These packages provide a service daemon to monitor GNSS receiver data along with useful graphical tools.

```
sudo apt update
sudo apt install gpsd gpsd-clients
```

2. Edit `/etc/default/gpsd` to the following:

```
# Devices gpsd should collect to at boot time.
# They need to be read/writeable, either by user gpsd or the group dialout.
DEVICES="/dev/ttyACM0"

# Other options you want to pass to gpsd
GPSD_OPTIONS="-nG -s 115200"

# Automatically hot add/remove USB GPS devices via gpsdctl
USBAUTO="true"
```

3. Restart `gpsd.service`. This only needs to be done once, since we just modified `/etc/default/gpsd`. By default, the daemon is automatically started at boot.

```
sudo systemctl restart gpsd
```

4. Confirm the daemon is running. It should have active status with no errors.

```
sudo systemctl status gpsd
```

5. Finally, run `xgps` to view satellite data through a graphical interface. Your system is set up correctly if you see the satellite list and GPS data populated. If you want to use a CLI instead, you can also run `cgps -s`.

### Use NTRIP Corrections

Edit `/etc/defualt/gpsd` to the following:

```
# Devices gpsd should collect to at boot time.
# They need to be read/writeable, either by user gpsd or the group dialout.
DEVICES="/dev/ttyACM0"

# Other options you want to pass to gpsd
GPSD_OPTIONS="-nG ntrip://<username>:<password>@<url>:<port>/<mountpoint>-s 115200"


# Automatically hot add/remove USB GPS devices via gpsdctl
USBAUTO="true"
```

Make sure to restart the daemon after modifying this file by running

```
sudo systemctl restart gpsd
```

You can also add the flag `-D 3` for debugging. To see the debug statements, run

```
watch -n 0.1 sudo systemctl status gpsd
```

# ROS Integration

Before moving into the ROS integration, you likely want to disable and stop the gps daemon:

```
sudo systemctl disable gpsd.socket
sudo systemctl disable gpsd
sudo systemctl stop gpsd.socket
sudo systemctl stop gpsd
```

Disabling prevents the daemon from automatically running on boot. If you want to start the daemon again, run

```
sudo systemctl start gpsd
```

For using ROS, we will rely on the [KumarRobotics ublox](https://github.com/KumarRobotics/ublox/tree/ros2) package to interface with the u-blox module, and the [MicroStrain ntrip_client](https://github.com/LORD-MicroStrain/ntrip_client/tree/ros2) package to receive NTRIP corrections. Both of these packages are included in this repository as submodules.

Clone this repo inside your ROS 2 workspace:

```
git clone git@github.com:MIT-SPARK/GNSS-ROS.git
cd GNSS-ROS
git submodule update --init -r
```

Once you `colcon build --symlink-install` and `source install/setup.bash` the workspace, use the following command to launch the required nodes:

```
ros2 launch spark_gnss_ros ublox_gps_ntrips.launch.py username:=<username> password:=<password>
```

where `<username>` and `<password>` are used for authenticating into the NTRIP service. By default, this launch file uses `/dev/ttyACM0` device with the Massachusetts NTRIP service. This can be changed through the following launch arguments: `device`, `host`, `port`, and `mountpoint`.