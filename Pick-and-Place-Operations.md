Perhaps the most common operation for a robot is a pick and place operation, where
the robot is tasked with picking up an object and placing it somewhere else.

The EPICS `urRobot` support module makes it easy to program a pick and place operation and save
it to run again later. Assuming you have an IOC build with `urRobot` support, copy
urRobot/iocs/urExample/iocBoot/iocurExample/waypoints.substitution to you iocBoot/iocxxx directory.
The example file looks like this:
```
# Waypoints in joint space plus gripper state (1=open, 0=closed)
file "$(URROBOT)/db/waypointJ.db"
{
pattern
{N,   NAME,            EN, j1, j2, j3, j4, j5, j6, SPEED, ACCEL, BLEND, GRIPPER}
{1,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{2,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{3,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{4,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{5,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{6,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{7,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{8,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{9,   "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{10,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{11,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{12,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{13,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{14,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{15,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{16,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{17,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{18,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{19,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{20,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{21,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{22,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{23,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{24,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{25,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{26,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{27,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{28,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{29,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
{30,  "waypoint $(N)",  0,  0,  0,  0,  0,  0,  0,  1.05,   1.4,     0,       0}
}

file "$(URROBOT)/db/waypoints.db"
{
pattern
{MAX_WAYPOINTS}
{30}
}
```

The above substitutions file loads 30 waypoints using the `waypointJ.db` database. `waypointJ.db`
defines a single waypoint in joint space by specifying the angles of all 6 of the robots joints as well as
the dynamics (speed, acceleration, and blend radius) to be used when moving to the waypoint.
It also defines a gripper state (0=open, 1=closed) which is the commanded gripper state to go to
*after* reaching the waypoint. 

Below that you'll see that a single instance of `waypoints.db` is loaded with the `MAX_WAYPOINTS`
macro matching the number of waypoints created above. This database contains PVs which enable us to save
the waypoints to a CSV file for later use.
