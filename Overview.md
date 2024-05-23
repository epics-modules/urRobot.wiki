# Overview
This goal of this support package is to provide an interface for controlling a Universal Robots E-series
robot arm through EPICS. It achieves this through an EPICS asyn layer on top of the [ur_rtde](https://gitlab.com/sdurobotics/ur_rtde) library. The basic idea is as follows: for each *interface* in the `ur_rtde`
library, create an `asynPortDriver` with parameters corresponding to functions in the `ur_rtde` library.
Then, create EPICS databases with asyn device types to connect EPICS records to each function call.
This support module and the associated records can then be loaded into an EPICS IOC,
enabling a user to control/monitor the robot by writing/reading EPICS PVs.

## Key Features
- Access to large number of UR robot commands and status information
- Control individual joints and end-effector position
- Define waypoints in EPICS PVs which have associated `move` functions to move the robot to a waypoint
- Program the robot to follow a path defined by a series of waypoint PVs specified in a text file
- GUIs in CSS-Phoebus, MEDM, and caQtDM


## Interfaces
The primary method for controlling Universal Robots remotely is through connecting a client
to various servers hosted on the robot's controller. The `ur_rtde` library breaks up functionality
into four specific clients, or *interfaces*. For maximum flexibility, each interface in the
`ur_rtde` library can be loaded separately and each accepts multiple connections,
except the RTDE Control interface which you can only connect to in a single instance.

For an example on how to load all the available interfaces in a IOC startup script, see `urRobotApp/iocsh/urRobot.iocsh`.
In short, each "Config" function such as `URDashboardConfig` takes a name for the asyn port to create for the interface
and the IP address of the robot. Then to load the records, you must define the IOC prefix P, robot name R (can be an empty string),
asyn port PORT, and asyn address ADDR (which is typically always zero).

### Dashboard Interface

The dashboard interface provides the most basic functionality for controlling the robot such as:
- Loading, playing, pausing, and stopping URP programs that are saved in the controller
- Turning the robot and controller power on/off
- Releasing the breaks, closing popups, and restarting the safety configuration
- Basic status information such as the robot's mode, runtime state, and safety status

Below is an example of how the dashboard interface can be loaded from and an EPICS IOC startup script:
```
URDashboardConfig("asyn_dash", "192.168.1.1")
dbLoadRecords("$(URROBOT)/db/dashboard.db", "P=$(PREFIX), R=, PORT=asyn_dash, ADDR=0")
```


### RTDE Receive Interface

The RTDE Receive Interface provides in-depth status information on the robot including:
- Runtime state and safety mode
- Joint positions, velocities, accelerations, moments, temperatures, currents, and voltages
- TCP pose, speed, and force
- Tool accelerometer reading
- Momentum
- Main controller and robot voltages and currents
- Digital inputs and outputs
- Analog inputs and outputs

Below is an example of how the RTDE Receive interface can be loaded from an EPICS IOC startup script
```
RTDEReceiveConfig("asyn_rtde_recv", "192.168.1.1")
dbLoadRecords("$(URROBOT)/db/rtde_receive.db", "P=$(PREFIX), R=, PORT=asyn_rtde_recv, ADDR=0")
```

### RTDE Control Interface

The RTDE Control Interface provides functions for moving the robot including:
- Sending custom URScripts to the robot
- Moving individual joints to specified angles
- Moving the end-effector a specified pose
- Moving the end-effector through a series of waypoints
- Enabling/Disbaling freedrive mode

Below is an example of how the RTDE Control interface can be loaded from an EPICS IOC startup script
```
RTDEControlConfig("asyn_rtde_ctrl", "192.168.1.1")
dbLoadRecords("$(URROBOT)/db/rtde_control.db", "P=$(PREFIX), R=, PORT=asyn_rtde_ctrl, ADDR=0")
```

### RTDE I/O Interface

The RTDE I/O interface provides functions for settings the digital and analog output pins on the robot
controller.

Below is an example of how the RTDE I/O interface can be loaded from an EPICS IOC startup script
```
RTDEInOutConfig("asyn_rtde_io", "192.168.1.1")
dbLoadRecords("$(URROBOT)/db/rtde_io.db", "P=$(PREFIX), R=, PORT=asyn_rtde_io, ADDR=0")
```



