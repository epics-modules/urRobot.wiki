# Waypoints

Two databases are provided to define waypoints: `waypointJ.db` which defines a waypoint
in joint space, and `waypointL.db` which defines a waypoint in Cartesian space. Loading one instance
of a waypoint databas defines a single waypoint. A waypoint is comprised of the following values:
- Name
- 6 spatial coordinates, either in joint or cartesian space
- Gripper state (1=closed, 0=open)
- Speed
- Acceleration
- Blend

In addition to positional information (joint angles or cartesian coordinates), information on the dynamics
is also specified (speed, acceleration, blend). These values define the dynamics that the robot should adhere
to when moving to the waypoint.

Furthermore, the waypoint EPICS databases define a `Reset`, `moveJ`, and `moveL`record.

The `Reset` record is used to set the spatial coordinates for the waypoint to the current
measured coordinates. For example, for a `WaypointJ`, when the associated `Reset` record
processes, the joint angles `WaypointJ:$(N):J1` through `WaypointJ:$(N):J6` will be set to
the currently measured joint angles of the robot by the sensors at the robot's joints.
The `moveJ` and `moveL` records will attempt to move the robot from it's current position
to the position defined by the waypoint, and after reaching it, move the gripper to the requested
gripper state specified by the waypoint. Note that if the

## Using Waypoints

Assuming you have an IOC built with `urRobot` support, copy
urRobot/iocs/urExample/iocBoot/iocurExample/waypoints.substitution to you iocBoot/iocxxx directory.
and load it into your IOC with `dbLoadTemplate()` in your startup script.

The example file looks something like this:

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
you likely might change them at runtime, however if you know the joint angles or cartesian coordinates of some
waypoints you would like to define (as is done with WaypointJ:1, which is the "Home" position in this example)
you can enter that information in this substitutions file.

After `waypointJ.db` and `waypointL.db` are loaded, another database called `path.db` is loaded. This adds functionality
for moving through a path of waypoints and is discussed in greater detail in the **Paths** section.

***Defining a Waypoint***

Although you can enter in the coordinates of a waypoint manually, it is often more useful to move the robot
to a position, then save the current position as a waypoint. For example, looking at the above example substitutions
file, if the robot is in the "Home" position defined by `WaypointJ:1`, and you wanted to also set the `WaypointL:1`
to this position but in cartesian coordinates (perhaps to define a home position for the end-effector), from the 
command line you could simply run `caput WaypointL:1:Reset.PROC 1`. Often you would use the provided CSS-Phoebus
screens which have a "Set" button next to each waypoint which executes the same CA put.

***Moving to a Waypoint***

Moving to a waypoint is as simple as processing the associated `moveJ` or `moveL` record for a given waypoint. In the
above example substitutions file, if you wanted to move the robot linearly in joint space from its current position to
the "Home" position, from the command line you could simply run `caput WaypointJ:1:moveJ.PROC 1`. As with the previous example,
you typically would use the provided CSS-Phoebus screens which have a "Go" button next to each waypoint.

# Paths

In the context of the EPICS `urRobot` support, a Path is simply a series of WaypointJ's and WaypointL's which are moved to
in a certain order.
