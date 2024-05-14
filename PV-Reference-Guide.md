
This page describes the available process variables included in the databases provided with the urRobot EPICS support module.
Note that the PVs below will typically have a `$(P)` and `$(R)` macro in their name which are the IOC prefix and robot name
respectively which are provided when loading the EPICS databases (but could be empty strings). e.g. `dbLoadRecords(dashboard.db, "P=MyIOC:,R=robot1:")`,
which would result is PVs like "MyIOC:robot1:Dashboard:Connected"

Also note that the binary output records below are "triggers" and the VAL/RVAL fields do not matter. The associated
functions will be called whenever the record processes. For example, to play the currently loaded program in the
robot controller, `caput Dashboard:Play 1` and `caput Dashboard:Play.PROC 1` (and even `caput Dashboard:Play 0`) will work.

## Dashboard

### *Inputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Dashboard:Connected    | bi     | 1 if connected to the dashboard client, otherwise 0     |
| Dashboard:IsProgramSaved    | bi     |  1 if the currently loaded program is saved, otherwise 0    |
| Dashboard:IsInRemoteControl    | bi     | 1 if the controller is in remote control mode, otherwise 0     |
| Dashboard:Running    | bi     | 1 if the currently loaded program is running, otherwise 0    |
| Dashboard:PolyscopeVersion    | stringin     | Polyscope version   |
| Dashboard:SerialNumber    | stringin     | Serial number     |
| Dashboard:ProgramState    | stringin     | Program state     |
| Dashboard:RobotMode    | stringin     | Robot mode     |
| Dashboard:RobotModel    | stringin     | Robot model     |
| Dashboard:LoadedProgram    | stringin     | Current loaded program in the robot controller     |
| Dashboard:SafetyStatus    | stringin     | Safety status     |

### *Outputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Dashboard:Play    | bo     | Plays the currently loaded program    |
| Dashboard:Stop    | bo     | Stops the running program     |
| Dashboard:Pause    | bo     | Pause running program     |
| Dashboard:Connect    | bo     | Connects to the dashboard server     |
| Dashboard:Disconnect    | bo     | Closes connection to the dashboard server     |
| Dashboard:Shutdown    | bo     | Shuts down robot and controller     |
| Dashboard:ClosePopup    | bo     | Closes popup on the teach pendant     |
| Dashboard:CloseSafetyPopup    | bo     | Closes safety popup on the teach pendant     |
| Dashboard:PowerOn    | bo     | Powers on the robot     |
| Dashboard:PowerOff    | bo     | Powers off the robot     |
| Dashboard:BrakeRelease    | bo     | Releases brakes     |
| Dashboard:UnlockProtectiveStop    | bo     | Unlocks protective stop     |
| Dashboard:RestartSafety    | bo     | Restarts safety, power off robot     |
| Dashboard:Popup    | stringout     | Generates a popup message on the teach pendant with the provided string     |
| Dashboard:LoadURP    | stringout     | Loads a URP program saved in the robot controller, e.g. `caput Dashboard:LoadURP my_program.urp` loads the program "/programs/my_program.urp" from the robot controller if the program exists |

***


## RTDE Receive

### *Inputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Receive:Connected    | bi     | 1 if connected to RTDE Receive interface, otherwise 0     |
| Receive:ControllerTimestamp    | ai     | Time since controller started     |
| Receive:SafetyStatusBits    | ai     | Bits 0-10: Is normal mode, Is reduced mode, Is protective stopped, Is recovery mode, Is safeguard stopped, Is system emergency stopped, Is robot emergency stopped, Is emergency stopped, Is violation, Is fault, Is stopped due to safety      |
| Receive:DigitalInputBits    | ai     | Digital input bits (18bits)     |
| Receive:DigitalOutputBits    | ai     | Digital output bits (18bits)     |
| Receive:RuntimeState    | ai     | Bits 0-5: Stopping, Stopped, Playing, Pausing, Paused, Resuming     |
| Receive:RobotMode    | ai     | -1=NO CONTROLLER, 0=DISCONNECTED, 1=CONFIRM SAFETY, 2=BOOTING, 3=POWER OFF, 4=POWER ON, 5=IDLE, 6=BACKDRIVE, 7=RUNNING, 8=UPDATING FIRMWARE      |
| Receive:SafetyMode    | ai     | Safety mode     |
| Receive:AnalogInput0    | ai     | Standard A0 input     |
| Receive:AnalogInput1    | ai     | Standard A1 input     |
| Receive:AnalogOutput0    | ai     | Standard A0 output     |
| Receive:AnalogOutput1    | ai     | Standard A1 output     |
| Receive:SpeedScaling    | ai     | Speed scaling     |
| Receive:TargetSpeedFraction    | ai     | Target speed between 0 and 1 corresponding to a value between 0% and 100% of the maximum speed     |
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

### *Outputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| Receive:Disconnect    | bo     | Disconnects from the RTDE interface     |
| Receive:Reconnect    | bo     | Tries reconnecting to the RTDE interface     |


***


## RTDE I/O 

### *Outputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| IO:SpeedSlider    | ao     | Number between 0 and 1 to set the speed between 0% and 100% of the maximum speed     |
| IO:SetVoltageAnalogOut0    | ao     | Analog output voltage 0     |
| IO:SetVoltageAnalogOut1    | ao     | Analog output voltage 1     |
| IO:SetCurrentAnalogOut0    | ao     | Analog output current 0     |
| IO:SetCurrentAnalogOut1    | ao     | Analog output current 1     |
| IO:SetStandardDigitalOut0    | bo     | Standard digital output 0     |
| IO:SetStandardDigitalOut1    | bo     | Standard digital output 1     |
| IO:SetStandardDigitalOut2    | bo     | Standard digital output 2     |
| IO:SetStandardDigitalOut3    | bo     | Standard digital output 3     |
| IO:SetStandardDigitalOut4    | bo     | Standard digital output 4     |
| IO:SetStandardDigitalOut5    | bo     | Standard digital output 5     |
| IO:SetStandardDigitalOut6    | bo     | Standard digital output 6     |
| IO:SetStandardDigitalOut7    | bo     | Standard digital output 7     |
| IO:SetConfigurableDigitalOut0    | bo     | Configurable digital output 0     |
| IO:SetConfigurableDigitalOut1    | bo     | Configurable digital output 1     |
| IO:SetConfigurableDigitalOut2    | bo     | Configurable digital output 2     |
| IO:SetConfigurableDigitalOut3    | bo     | Configurable digital output 3     |
| IO:SetConfigurableDigitalOut4    | bo     | Configurable digital output 4     |
| IO:SetConfigurableDigitalOut5    | bo     | Configurable digital output 5     |
| IO:SetConfigurableDigitalOut6    | bo     | Configurable digital output 6     |
| IO:SetConfigurableDigitalOut7    | bo     | Configurable digital output 7     |
| IO:SetToolDigitalOut0    | bo     | Tool digital output 0     |
| IO:SetToolDigitalOut1    | bo     | Tool digital output 1     |

***

## Robotiq Gripper

### *Inputs*
| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| RobotiqGripper:Connected    | bi     | Connection status     |
| RobotiqGripper:Calibrated    | bi     | Calibration status     |
| RobotiqGripper:IsActive    | bi     | Gripper active status     |
| RobotiqGripper:IsOpen    | bi     | 1 if gripper open     |
| RobotiqGripper:IsClosed    | bi     | 1 if gripper closed     |
| RobotiqGripper:CurrentPosition    | ai     | Current position of gripper  |
| RobotiqGripper:OpenPosition    | ai     | Open position of gripper     |
| RobotiqGripper:ClosedPosition    | ai     | Closed position of gripper     |
| RobotiqGripper:MoveStatus    | mbbi     | Enum strings (from MoveStatusRaw) for gripper motion status |
| RobotiqGripper:MoveStatusRaw    | longin     | Integer representing the gripper motion status (see MoveStatus) |

### *Outputs*

| Record  | Type   | Description   |
|-------------- | -------------- | -------------- |
| RobotiqGripper:Connect    | bo     | Connects to Robotiq gripper     |
| RobotiqGripper:Activate    | bo     | Activates Robotiq gripper     |
| RobotiqGripper:AutoCalibrate    | bo     | Calibrates open/close positions     |
| RobotiqGripper:Open    | bo     | Opens Robotiq gripper     |
| RobotiqGripper:Close    | bo     | Closes Robotiq gripper     |
| RobotiqGripper:SetPositionRange    | bo     | Sets min/max posititions     |
| RobotiqGripper:SetSpeed    | ao     | Default gripper speed     |
| RobotiqGripper:SetForce    | ao     | Default gripper force     |
| RobotiqGripper:PositionUnit    | mbbo     | Enum strings for position units  |
| RobotiqGripper:MinPosition    | longout     | Minimum gripper position     |
| RobotiqGripper:MaxPosition    | longout     | Maximum gripper position     |
| RobotiqGripper:PositionUnitRaw    | longout     | Integer representing position units     |
