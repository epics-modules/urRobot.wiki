# PV Reference Guide

This page describes the available process variables included in the databases provided with the urRobot EPICS support module.
Note that the PVs below will typically have a `$(P)` and `$(R)` macro which are the IOC prefix and robot name
respectively which are provided when loading the EPICS databases. e.g. `dbLoadRecords(dashboard.db, "P=MyIOC:,R=robot1:")`,
which would result is PVs like "MyIOC:robot1:Dashboard:Connected"

## Dashboard
### *Read*

**Dashboard:Connected (bi)**: 1 if dashboard interface is connected, otherwise 0  
**Dashboard:Running (bi)**: 1 if loaded program is running, otherwise 0  
**Dashboard:IsProgramSaved (bi)**: 1 if loaded program is saved, otherwise 0  
**Dashboard:IsInRemoteControl (bi)**: 1 if controller is in remote control mode, otherwise 0  
**Dashboard:PolyscopeVersion (stringin)**: Version of PolyScope in the robot controller  
**Dashboard:SerialNumber (stringin)**: Serial number of the robot  
**Dashboard:ProgramState (stringin)**: Runtime state of the loaded program  
**Dashboard:RobotMode (stringin)**: Robot mode  
**Dashboard:RobotModel (stringin)**: Robot model  
**Dashboard:LoadedProgram (stringin)**: Currently loaded URP program  
**Dashboard:SafetyStatus (stringin)**: Safety status of the robot


### *Write*

Note: All of the binary output (bo) records below are "triggers" and the VAL/RVAL
fields do not matter. The associated function will be executed whenever the records process.
For example, to power on the robot `caput Dashboard:PowerOn 1` or `caput Dashboard:PowerOn.PROC 1`
will both trigger the robot to power on.

**Dashboard:Connect (bo)**: Connects to the dashboard interface  
**Dashboard:Play (bo)**: Plays the currently loaded program  
**Dashboard:Stop (bo)**: Stops the currently running program  
**Dashboard:Pause (bo)**: Pauses the currently running program  
**Dashboard:Disconnect (bo)**: Disconnects from the dashboard interface  
**Dashboard:Shutdown (bo)**: Shuts down the robot and robot controller  
**Dashboard:ClosePopup (bo)**: Closes a popup on the teach pendent  
**Dashboard:CloseSafetyPopup (bo)**: Closes a safety popup on the teach pendent  
**Dashboard:PowerOn (bo)**: Powers on the robot  
**Dashboard:PowerOff (bo)**: Powers off the robot  
**Dashboard:BrakeRelease (bo)**: Releases the brakes on the robot  
**Dashboard:UnlockProtectiveStop (bo)**: Unlocks a protective stop   
**Dashboard:RestartSafety (bo)**: Restarts the safety configuration in the event of a fault  
**Dashboard:LoadURP (stringout)**: Attempts to load the provided URP program:
e.g. `caput Dashboard:LoadURP my_program.urp` will load my\_program.urp if it exists in the
robot controller's "/programs" directory.  
**Dashboard:Popup (stringout)**: Produces a popup message of the given string on the teach pendent


## RTDE Receive

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Receive:Connected    | bi     | RTDE Connection status     |
| Receive:Disconnect    | bo     | Disconnects from the RTDE interface     |
| Receive:Reconnect    | bo     | Tries reconnecting to the RTDE interface     |
| Receive:ControllerTimestamp    | ai     | Time since controller started     |
| Receive:SafetyStatusBits    | ai     | Safety status bits     |
| Receive:DigitalInputBits    | ai     | Digital input bits (18bits)     |
| Receive:DigitalOutputBits    | ai     | Digital output bits (18bits)     |
| Receive:RuntimeState    | ai     | Runtime state     |
| Receive:RobotMode    | ai     | Robot mode     |
| Receive:SafetyMode    | ai     | Safety mode     |
| Receive:AnalogInput0    | ai     | Standard A0 input     |
| Receive:AnalogInput1    | ai     | Standard A1 input     |
| Receive:AnalogOutput0    | ai     | Standard A0 output     |
| Receive:AnalogOutput1    | ai     | Standard A1 output     |
| Receive:SpeedScaling    | ai     | Speed scaling     |
| Receive:TargetSpeedFraction    | ai     | Target speed fraction     |
| Receive:ActualMomentum    | ai     | Norm of Cartesian linear momentum     |
| Receive:ActualMainVoltage    | ai     | Safety control board main voltage     |
| Receive:ActualRobotVoltage    | ai     | Safety control board robot voltage     |
| Receive:ActualRobotCurrent    | ai     | Safety control board robot current     |
| Receive:ActualJointPositions    | waveform     | Actual joint positions     |
| Receive:ActualJointVelocities    | waveform     | Actual joint velocities     |
| Receive:ActualJointCurrents    | waveform     | Actual joint currents     |
| Receive:JointControlCurrents    | waveform     | Joint control currents     |
| Receive:ActualTCPPose    | waveform     | Actual TCP pose (x,y,z,r,p,y)     |
| Receive:ActualTCPSpeed    | waveform     | Actual TCP speed     |
| Receive:ActualTCPForce    | waveform     | Actual TCP force     |
| Receive:JointModes    | waveform     | Joint control modes     |
| Receive:ActualToolAccelerometer    | waveform     | Tool accelerometer (X,Y,Z)     |
| Receive:TargetJointPositions    | waveform     | Target joint positions     |
| Receive:TargetJointVelocities    | waveform     | Target joint speeds     |
| Receive:TargetJointAccelerations    | waveform     | Target joint accelerations     |
| Receive:TargetJointCurrents    | waveform     | Target joint currents     |
| Receive:TargetJointMoments    | waveform     | Target joint currents     |
| Receive:TargetTCPPose    | waveform     | Target TCP pose (x,y,z,r,p,y)     |
| Receive:TargetTCPSpeed    | waveform     | Target TCP speed     |
| Receive:JointTemperatures    | waveform     | Joint temperatures in celsius     |
| Receive:ActualJointVoltages    | waveform     | Actual joint voltages     |
