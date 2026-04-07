# KT808_50-34387 Manual
 A frame machine for mounting hinges on profiles, equipped with two motors, two screwing units, a revolver, and an X-axis.

## Manual Work Page
![KT803](_media/ManualPage.png)

**Manual Work Page:** This page is used to run jobs manually. By selecting a profile and hinge, you can perform operations at the desired position.

- First, select **Thresholds** and **Profiles**.
- Next, choose a defined hinge from **Hinge Code**.
- Enter the desired position value in **Hinge Positions**.
- In **Right Opening**, select right or left opening.

•	After all parameters are entered, press Start and then press the foot pedal to begin. On the first press, the front presser that supports the profile engages; on the second press, the centering clamps engage. On the third press, three clamps that secure the profile from the front engage, and the motor that will perform drilling moves to the position given in Hinge Positions. Once drilling is completed, the motor group waits on the right. After drilling, the operator installs the hinge and presses the foot pedal again. At this stage, screwing is performed. When screwing is finished, the motor group moves to the home (ground) position and the process is completed.

## PC Page

![KT803](_media/PcPage.png)

**PC Page:** Operator workspace.

- After starting on this page, scan the barcode. Once scanned, the parameters for the job populate the fields. The table at the bottom lists the scanned jobs.
- You can reduce the processing speed using **Feedrate Override** on the left.

## Remote Help

![KT803](_media/RemoteHelp.png)

**Remote Help:** Use this page to establish a remote connection and get support from authorized personnel.

## Profiles

![KT803](_media/Profiles.png)

**Profiles:** Page where the profiles to be processed are defined.

- **Profile Code:** Enter the name given to the profile.
- **Hinge Drill Revolver:** Specify the revolver level at which the tool group will perform the operation.
- **Espagnolet Screw No:** There is no espagnolet on KT-803 frame machines.

## Operations

![KT803](_media/Operations.png)

**Operations:** Define the hinges to be used on this page.

- Use **Hinge code** to name the hinge. With Select macro, choose right or left opening. Save macro saves the defined macro; delete macro removes it.
- **Head and end pos:**
- **Macro X offset:** ?
- **Select Operation:** Choose the operation to perform. There are four options: Hinge Drilling (left motor), Long Screw Drilling (right motor), Long screw (left screwing), and Short screw (right screwing).
- **Operation X offset** determines the position of drilling and screwing. Enter measurements taken from the hinge at this stage. The first drilling position is considered 0, and the caliper-measured values are entered relative to this zero.
- **Operation Y offset** sets the revolver level to be used for the operation.

## Thresholds

![KT803](_media/Thresholds.png)


## Barcode Reader Settings

![KT803](_media/BarcodeReaderSettings.png)


## Axis Settings

![KT803](_media/AxisSettings.png)

**AXIS SETTINGS:** The SDX1 axis is calibrated using the parameters on this page.

- In the calibration table, enter the **calibration position** to calibrate the axis. **Actual position** shows the real-time position value.
- **Minimum Limit position:** The minimum allowable position of the axis.
- **Minimum Limit Enabled:** Enables the minimum limit.
- **Maximum Limit position:** The maximum allowable position of the axis.
- **Maximum Limit Enabled:** Enables the maximum limit.
- **Ground position:** The position the tool group moves to and waits at before and after operations.
- **Maximum Velocity:** The maximum speed of the axis.
- **Move Velocity:** The minimum speed the axis can move at.


## Region and Language

![KT803](_media/RegionandLanguage.png)

**Region and Language:** After selecting the desired language or unit, click Save to apply the changes.

## User Settings

![KT803](_media/UserSettings.png)


## Manual Control

![KT803](_media/ManuelControl.png)

**Manual Control:** After pressing Activate, press the desired output to toggle it on. Press again to return it to its previous state.

## Parameters

![KT803](_media/Parameters.png)

- **Parameters:** This page contains offset values for the motors and screwing groups in the tool group.
- **Left Drill Offset:** The first motor of the tool group. It is on the far left and is taken as zero.
- **Left-Right Drill Distance:** The distance between the two motors.
- **Left-Head Screw – Left Drill Distance:** The distance between the first motor and the first screwing group.
- **Right Head Screw – Left Drill Distance:** The distance between the first motor and the second screwing group.


## Revolver

![KT803](_media/Revolver.png)

- This is where the revolver level is set on the Manual Control page. Enter the desired value in Set Pos and press Set. The revolver then moves to the selected level. The current revolver level is shown as Act.Pos.

## Machine Settings

![KT803](_media/MachineSettings.png)
