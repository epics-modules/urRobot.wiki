# PV Reference Guide

This page describes the available process variables included in the databases provided with the urRobot EPICS support module.
Note that the `$(P)` and `$(R)` macros are the IOC prefix and robot name
respectively which are provided when loading the EPICS databases.

## Dashboard
\$\(P\)\$\(R\)
### *Read*

**\$\(P\)\$\(R\)Connected (bi)**: 1 if dashboard interface is connected, otherwise 0  
**\$\(P\)\$\(R\)Dashboard:Running (bi)**: 1 if loaded program is running, otherwise 0  
**\$\(P\)\$\(R\)Dashboard:IsProgramSaved (bi)**: 1 if loaded program is saved, otherwise 0  
**\$\(P\)\$\(R\)Dashboard:IsInRemoteControl (bi)**: 1 if controller is in remote control mode, otherwise 0  
**\$\(P\)\$\(R\)Dashboard:PolyscopeVersion (stringin)**: Version of PolyScope in the robot controller  
**\$\(P\)\$\(R\)Dashboard:SerialNumber (stringin)**: Serial number of the robot  
**\$\(P\)\$\(R\)Dashboard:ProgramState (stringin)**: Runtime state of the loaded program  
**\$\(P\)\$\(R\)Dashboard:RobotMode (stringin)**: Robot mode  
**\$\(P\)\$\(R\)Dashboard:RobotModel (stringin)**: Robot model  
**\$\(P\)\$\(R\)Dashboard:LoadedProgram (stringin)**: Currently loaded URP program  
**\$\(P\)\$\(R\)Dashboard:SafetyStatus (stringin)**: Safety status of the robot


### *Write*

Note: All of the binary output (bo) records below are "triggers" and the VAL/RVAL
fields do not matter. The associated funciton will be executed whenenver the records process.
For example, to power on the robot `caput Dashboard:PowerOn 1` or `caput Dashboard:PowerOn.PROC 1`
will both trigger the robot to power on.

**\$\(P\)\$\(R\)Dashboard:Connect (bo)**: Connects to the dashboard interface  
**\$\(P\)\$\(R\)Dashboard:Play (bo)**: Plays the currently loaded program  
**\$\(P\)\$\(R\)Dashboard:Stop (bo)**: Stops the currently running program  
**\$\(P\)\$\(R\)Dashboard:Pause (bo)**: Pauses the currently running program  
**\$\(P\)\$\(R\)Dashboard:Disconnect (bo)**: Disconnects from the dashboard interface  
**\$\(P\)\$\(R\)Dashboard:Shutdown (bo)**: Shuts down the robot and robot controller  
**\$\(P\)\$\(R\)Dashboard:ClosePopup (bo)**: Closes a popup on the teach pendent  
**\$\(P\)\$\(R\)Dashboard:CloseSafetyPopup (bo)**: Closes a safety popup on the teach pendent  
**\$\(P\)\$\(R\)Dashboard:PowerOn (bo)**: Powers on the robot  
**\$\(P\)\$\(R\)Dashboard:PowerOff (bo)**: Powers off the robot  
**\$\(P\)\$\(R\)Dashboard:BrakeRelease (bo)**: Releases the brakes on the robot  
**\$\(P\)\$\(R\)Dashboard:UnlockProtectiveStop (bo)**: Unlocks a protective stop   
**\$\(P\)\$\(R\)Dashboard:RestartSafety (bo)**: Restarts the safety configuration in the event of a fault  
**\$\(P\)\$\(R\)Dashboard:LoadURP (stringout)**: Attempts to load the provided URP program:
e.g. `caput Dashboard:LoadURP my_program.urp` will load my\_program.urp if it exists in the
robot controller's "/programs" directory.  
**\$\(P\)\$\(R\)Dashboard:Popup (stringout)**: Produces a popup message of the given string on the teach pendent  
