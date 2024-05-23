# Waypoints

Two databases are provided to define waypoints: `waypointJ.db` which defines a waypoint
in joint space, and `waypointL.db` which defines a waypoint in Cartesian space. Loading one instance
of a waypoint database defines a single waypoint. A waypoint is comprised of the following values:
- Name
- 6 spatial coordinates (either in joint or cartesian space)
- Gripper state (1=closed, 0=open)
- Speed
- Acceleration
- Blend

In addition to positional information (joint angles or cartesian coordinates), information on the dynamics
is also specified (speed, acceleration, blend). These values define the dynamics that the robot should adhere
to when moving to the waypoint.

Furthermore, the waypoint EPICS databases define a `Reset`, `moveJ`, and `moveL` record.

The `Reset` record is used to set the spatial coordinates for the waypoint to the current
measured coordinates. For example, for a `WaypointJ`, when the associated `Reset` record
processes, the joint angles `WaypointJ:$(N):J1` through `WaypointJ:$(N):J6` will be set to
the currently measured joint angles of the robot by the sensors at the robot's joints.
The `moveJ` and `moveL` records will attempt to move the robot from it's current position
to the position defined by the waypoint, and after reaching it, move the gripper to the requested
gripper state specified by the waypoint. 

*Note:* Executing a move to a waypoint from any arbitrary location cannot be guaranteed to be safe
and acheivable. This is especially true if the current position position is very far from the waypoint.
It is important to use intermediate points between distant waypoints.

## Usage

Assuming you have an IOC built with `urRobot` support, copy
urRobot/iocs/urExample/iocBoot/iocurExample/waypoints.substitutions to you iocBoot/iocxxx directory.
and load it into your IOC with `dbLoadTemplate()` in your startup script.

The example subtitutions file looks something like this:

```
# Waypoints in joint space plus gripper state (0=open, 1=closed)
file "$(URROBOT)/db/waypointJ.db"
{
pattern
{N, 	        DESC, 	    J1,     J2,      J3,     J4,    J5,    J6, SPEED,  ACCEL, BLEND, GRIPPER}
{1, 	      "Home",      -90,    -75,    -100,    -90,  91.0,     0,  0.50,   1.40,  0.00,       0}
{2,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{3,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{4,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{5,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{6,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{7,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{8,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{9,  "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{10, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{11, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{12, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{13, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{14, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{15, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{16, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{17, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{18, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{19, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
{20, "WaypointJ $(N)",       0,      0,       0,      0,     0,     0,  0.50,   1.40,  0.00,       0}
}

# Waypoints in Cartesian space plus gripper state (0=open, 1=closed)
file "$(URROBOT)/db/waypointL.db"
{
pattern
{N, 	        DESC,	     X,      Y,       Z,     ROLL,    PITCH,    YAW, SPEED,  ACCEL, BLEND, GRIPPER}
{1,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{2,  "WaypointL $(N)",       0,      0,       0,        0,     	  0,      0,  0.50,   1.40,  0.00,       0}
{3,  "WaypointL $(N)",       0,      0,       0,        0,     	  0,      0,  0.50,   1.40,  0.00,       0}
{4,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{5,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{6,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{7,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{8,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{9,  "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{10, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{11, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{12, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{13, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{14, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{15, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{16, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{17, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{18, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{19, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
{20, "WaypointL $(N)",       0,      0,       0,        0,        0,      0,  0.50,   1.40,  0.00,       0}
}

# Adds functionality to move through a path of waypoints
file "$(URROBOT)/db/path.db"
{
{}
}
```

In the above example 20 joint space waypoints and 20 cartesian waypoints are loaded. All the macros except "N"
are optional. Typically as shown above, N will be simply integer names to give the waypoints and the provided
GUIs will expect this, however N can be anything. The rest of the values typically don't matter for now since
you likely might change them at runtime, however if you know the coordinates of some
waypoints you would like to define (as is done with WaypointJ:1, which is the "Home" position in this example)
you can enter that information in this substitutions file.

After `waypointJ.db` and `waypointL.db` are loaded, another database called `path.db` is loaded. This adds functionality
for moving through a path of waypoints and is discussed in greater detail in the **Paths** section.

### *Defining a Waypoint*

Although you can enter in the coordinates of a waypoint manually, it is often more useful to move the robot
to a position, then save the current position as a waypoint. For example, looking at the above example substitutions
file, if the robot is in the "Home" position defined by `WaypointJ:1`, and you wanted to also set the `WaypointL:1`
to this position but in cartesian coordinates (perhaps to define a home position for the end-effector), from the 
command line you could simply run `caput WaypointL:1:Reset.PROC 1`. Often you would use the provided CSS-Phoebus
screens which have a "HERE" button next to each waypoint which executes the same CA put.

### *Moving to a Waypoint*

Moving to a waypoint is as simple as processing the associated `moveJ` or `moveL` record for a given waypoint. In the
above example substitutions file, if you wanted to move the robot linearly in joint space from its current position to
the "Home" position, from the command line you could simply run `caput WaypointJ:1:moveJ.PROC 1`. As with the previous example,
you typically would use the provided CSS-Phoebus screens which have a "Go" button next to each waypoint.

Screenshot of CSS-Phoebus GUI for waypoints in joint space:
![waypointJ_gui1](https://github.com/BCDA-APS/urRobot/assets/45540813/165bc6cf-fbc1-4d1d-b8a8-3138ee6a9120)


# Paths

In the context of the EPICS `urRobot` support, a *Path* is simply a series of *WaypointJ's* and *WaypointL's* which the robot
moves to in a specified order. To add functionality for paths, you will just need to load the $(URROBOT)/db/path.db database
in your IOC. Since it is closely tied to waypoints, it is convenient to load a single instance of path.db in the
waypoints substitutions file as is done in the example previously.

Since waypoints also define a gripper state, a path can not only be used to program the robot to follow a path, but also 
to program pick and place operations.

## Usage

Assuming you have already created waypoints as discussed previously, creating a path is as simple as entering the PV names
of the move commands for the waypoints that make up the path in a text file. For example, if I have defined the following
waypoints be points along my desired path: `WaypointL:1`, `WaypointL:2`, `WaypointL:3`, I can create the following text file:  
file: *example.path* (note the .path extension is just convention and can be .txt or anything else)
```
WaypointL:1:moveL
WaypointL:2:moveL
WaypointL:3:moveL
```
Then, to move the robot along this path, you can set the PV `$(P)PathPvFileName` to the file that defines the
path (in this case "example.path") and then process the `$(P)PlayPathFromPvFile` record. This can be done easily using
the RTDE Control CSS-Phoeubus screen. In this case, the robot will move to `WaypointL:1`, then move the gripper to
the state defined by `WaypointL:1:Gripper`, then move to `WaypointL:2`, and so on. All operations here are done asynchronously
and the waypoints are considered reached when the `A$(P)$(R)Control:AsyncMoveDone` is set to 1.

Near the top of the UR RTDE Control GUI, you can load and play a path from a text file:
![rtde_control_gui_top](https://github.com/BCDA-APS/urRobot/assets/45540813/10523b9f-5d9c-4c25-892b-6f22856b7f6c)



### *Overriding Gripper States*

Since a waypoint includes the gripper state, two waypoints are needed even if the robot's configuration differs only by gripper
state. For example, imagine a pick and place operation where you want to pick up an object at point A and move it to point B,
then later you may want to pick the object up at point B and return it to point A. The pick and place operation from A to B
and from B to A use all the same robot end-effector positions, but differ in gripper states. In one case, you are closing the
gripper at point A (to pick up the block) and the other you are opening the gripper at point A (to drop off the block).

Although you can define "Waypoint A open" and "Waypoint A close" waypoints which differ only by gripper state,
for convenience, in the path file you can temporarily override the gripper state that is defined for the waypoint.
In the previous example, if you wanted to override the ":Gripper" value for the first waypoint you can add a space,
then the string "OPEN" or "CLOSE" after the waypoint:

```
WaypointL:1:moveL OPEN
WaypointL:2:moveL
WaypointL:3:moveL
```
This will temporarily set `WaypointL:1:Gripper` to 0 (open) then after the path is complete, set `WaypointL:1:Gripper`
back to whatever it was before the path operation was run.