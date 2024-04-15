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

### *Read*:

**Receive:Connected (bi):** description goes here  
**Receive:ControllerTimestamp (ai):** description goes here  
**Receive:SafetyStatusBits (ai):** description goes here  
**Receive:DigitalInputBits (ai):** description goes here  
**Receive:DigitalOutputBits (ai):** description goes here  
**Receive:RuntimeState (ai):** description goes here  
**Receive:RobotMode (ai):** description goes here  
**Receive:SafetyMode (ai):** description goes here  
**Receive:AnalogInput0 (ai):** description goes here  
**Receive:AnalogInput1 (ai):** description goes here  
**Receive:AnalogOutput0 (ai):** description goes here  
**Receive:AnalogOutput1 (ai):** description goes here  
**Receive:SpeedScaling (ai):** description goes here  
**Receive:TargetSpeedFraction (ai):** description goes here  
**Receive:ActualMomentum (ai):** description goes here  
**Receive:ActualMainVoltage (ai):** description goes here  
**Receive:ActualRobotVoltage (ai):** description goes here  
**Receive:ActualRobotCurrent (ai):** description goes here  
**Receive:ActualJointPositions (waveform):** description goes here  
**Receive:ActualJointVelocities (waveform):** description goes here  
**Receive:ActualJointCurrents (waveform):** description goes here  
**Receive:JointControlCurrents (waveform):** description goes here  
**Receive:ActualTCPPose (waveform):** description goes here  
**Receive:ActualTCPSpeed (waveform):** description goes here  
**Receive:ActualTCPForce (waveform):** description goes here  
**Receive:JointModes (waveform):** description goes here  
**Receive:ActualToolAccelerometer (waveform):** description goes here  
**Receive:TargetJointPositions (waveform):** description goes here  
**Receive:TargetJointVelocities (waveform):** description goes here  
**Receive:TargetJointAccelerations (waveform):** description goes here  
**Receive:TargetJointCurrents (waveform):** description goes here  
**Receive:TargetJointMoments (waveform):** description goes here  
**Receive:TargetTCPPose (waveform):** description goes here  
**Receive:TargetTCPSpeed (waveform):** description goes here  
**Receive:JointTemperatures (waveform):** description goes here  
**Receive:ActualJointVoltages (waveform):** description goes here  

### *Write*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Receive:Connected    | bo     | RTDE Connection status     |


