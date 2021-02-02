# Battery

![](https://github.com/ethbond/CUEDOS/blob/master/Images/Battery_Inspector.png)

The battery module can be used to simulate the effect of current draw and state of charge on voltage output. This is important in the context of vehicles with electrical powertrains as there is an explicit relationship between potential difference across a motor and its output RPM.
The battery uses a purely electrical model and thus takes two factors into account when calculating the potential difference across the battery.

*	The internal resistance which is assumed to be constant
*	The potential difference with state of charge

A purely electrical model was selected over an electrochemical or electrothermal model due to the input data requirement being much easier to satisfy. The data required can be obtained from the manufacturer's datasheet or through simple experiments using easy to source equipment. The model used and method to obtain the input data is described in “A generic battery model for the dynamic simulation of hybrid electric vehicles” (Tremblay et al., 2007)
In order for the model to work correctly, all of the user inputs listen in the table below must be inserted. Some default values are included in the prefab for a Li-Po 1300mah 5s battery.
As with all other components in the drone model the inspector for the “Battery (Script)” is purely for debugging and should not be used to set values. Any inputs should be inserted into the Drone_Configuration inspector.

 
All the user inputs for the battery model are contained in the “Drone Configuration (Script)”. The variable table for Battery is given below:

## Variable Table

|Variable Name	|Description	|Actioner	|Input / Output	|Units|
|---------------|---------------|---------------|---------------|-----|
|`Q`	|Batter Capacity	|User	|Input	|Ah|
|`SSOC`	|Staring State of Charge	|User	|Input	|%|
|`SpecificEnergy`|	Energy Density|	User|	Input|	J/kg|
`Nominal_Voltage`|	Cell Voltage at 50% SOC|	User|	Input|	V|
`Cells`|	Number of cells in the battery|	User|	Input|	Quantity|
`Max_Cell_Voltage`|	Cell Voltage at 100% SOC|	User|	Input|	V|
`Min_Cell_Voltage`|	Cell Voltage at 0% SOC|	User|	Input|	V|
`BatteryModel_Generic`|	Boolean to select using the battery model|	User|	Input|	N/a|
`Vfull`|	Battery Voltage at 100% SOC|	User|	Input|	V|
`Vexp`|	Voltage at end of exponential voltage drop zone|	User|	Input|	V|
`Vnom`|	Battery Voltage at end of linear voltage drop zone|	User|	Input|	V|
`Qnom`|	Battery Capacity used at end of linear voltage drop zone|	User|	Input|	Ah|
`Qexp`|	Battery Capacity used at end of exponential voltage drop zone|	User|	Input|	Ah|
`Ri`|	Battery Internal resistance|	User|	Input|	Ω|
`PeOut`|	Propeller Power Efficiency|	PropDataSQLite|	Input|	%|
`PropPowerOut`|	Propeller Power Output|	PropDataSQLite|	Input|	W|
`MotorEfficiency`|	Motor Power Efficiency|	Motor|	Input|	%|
`PowerTrainEfficiency`|	Power Efficiency of entire power train|	Battery|	Output|	%|
`I`|	Current Draw|	Battery|	Output|	A|
`BatteryVoltage`|	Potential difference across battery under load|	Battery|	Output|	V|
`SOC`|	State of charge of battery|	Battery|	Output|	%|
`It`|	Battery capacity used|	Battery|	Output|	Ah|
`BatteryMass`|	Mass of Battery|	Battery|	Output|	Kg|

If the battery module is not required, it can be disabled by deselecting it in the inspector. This will then prevent the `BatteryVoltage` variable in the “Drone_Configuration” module being updated, and thus this becomes a user input.

# Motor

![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/Motor_Inspector.png)

The Motor component is rudimentary and contains the functionality of the ESC and motor. The ESC and motor responsibilities where combined due to their coupled relationship, and simple models. The Motor component is responsible for calculating the RPM output of the motors. In the case of a multi-rotor it can be assumed to be the KV of the motor multiplied by the voltage acting across the motor. The voltage output from the ESC to the motor is directly proportional to the throttle signal applied. Thus, output RPM from the motor component is:

RPM = Motor_KV * Throttle * BatteryVoltage

The model does not support individual motor control, and instead treats all motors as spinning at the same RPM.
The Inspector for the motor component is shown below and is only for debugging. Inputs must be provided through the Drone_Configuration class inspector. When the module is disabled The Mean_Motor_RPM variable becomes a user input, again this must be set in the `Drone_Configuration` class inspector.
The variable table for Motor is given below:

## Variable Table

| Variable Name | Description | Actioner | Input / Output | Units |
| --- | --- | --- | --- | --- |
| `Motor_KV` | KV rating of the motor | User | Input | RPM/V |
| `Motor_Mass` | Mass of a single motor | User | Input | Kg |
| `MotorEfficieny` | Power Efficiency of a motor | User | Input | % |
| `Mean_Throttle` | Mean Throttle of all 4 motors | Guidance | Input | % |
| `BatteryVoltage` | Potential difference across battery under load | Battery | Input | V |
| `Number_Of_Motors` | Number of motors being used | Airframe | Input | N/a |
| `Total_Motor_Mass` | Mass of all motors | Motor | Output | Kg |
| `Mean_Motor_RPM` | Mean RPM of all 4 motors | Motor | Output | RPM |

# PropDataSQLite

![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/Prop_Inspector.png)

The PropDataSQLite component is responsible for propellers, it receives a relative inflow velocity, motor RPM and propeller type and then looks up outputs values for thrust, torque, power and associated efficiencies. The propeller database the script references was constructed from data provided by the propeller manufacturer &quot;APC propellers&quot; and was generated using the NASA Transonic Airfoil Analysis Computer Program.

Unlike all the other components the PropDataSQLite component is the only one to have it&#39;s user input selected in its own inspector rather than the drone\_configuration inspector. This is due to the editor needing to look up the props available to select in real-time. To select a propeller go to Propeller Browser -\&gt; \*choose a prop from the drop-down menu\* -\&gt; click &quot;Set&quot;. If on run the propeller selection resets you will have to type the propeller selected into the original inspector &quot;Prop Selec&quot; field.

The database is broken down into data tables of individual prop data. By selecting a propeller in the previous step, you were effectively selecting a data table to search. The search works by first rounding the requested lookup RPM to the nearest thousand, as the data points are at 1000 RPM increments. However, not all the data tables for the propellers start at 1000 and end at the same maximum RPM value. Two initial searches are conducted on the data table to find the minimum and maximum available values. If the requested value is outside of the data range, it will be substituted for the maximum or minimum value, and a warning message will be printed in the console. In practice, the data extends beyond the practical limits where you would use the propeller so in the event this warning is received it is likely the drone is poorly configured.

The query to find the data works as follows:

_Select the data table -\&gt; find all the data for the rounded RPM value -\&gt; order by the absolute value of V – RequestedV (this is to find the closest value to the requested value) -\&gt; order by Ascending -\&gt; Select the first result._

_\*Where V and RequestedV are the relative inflow velocities stored in the table and the relative inflow velocity to be looked up, respectively._

![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/DB_Browser_SQLite.png)

Additional prop data can be added directly to the database and will be automatically picked up by the inspector. &quot;DB Browser for SQLite&quot; is recommend for browsing and modifying the dataset.

If variable thrust data is not required the Motor, Battery, and PropDataSQLite components can be disabled, and ThrustOut in Drone\_Configuration used as a user input to set a fixed thrust value used by the Guidance component.

The variable table for PropDataSQLite is given below:

| Variable Name | Description | Actioner | Input / Output | Units |
| --- | --- | --- | --- | --- |
| `Mean_Motor_RPM` | Mean RPM of all 4 motors | Motor | Input | RPM |
| `ReqV` | Inflow velocity | Ridgidbody | Input | m/s |
| `RPMOut` | Returned RPM Value after rounding and processing | PropDataSQLite | Output | RPM |
| `VOut` | Closest Inflow velocity found in database | PropDataSQLite | Output | m/s |
| `JOut` | Advance Ratio | PropDataSQLite | Output | N/a |
| `PeOut` | Power Efficiency | PropDataSQLite | Output | % |
| `CtOut` | Coefficient of Thrust | PropDataSQLite | Output | N/a |
| `CpOut` | Coefficient of Power | PropDataSQLite | Output | N/a |
| `PropPowerOut` | Propeller power output | PropDataSQLite | Output | W |
| `TorqueOut` | Propeller Torque output | PropDataSQLite | Output | N/m |
| `ThrustOut` | Propeller Thrust output | PropDataSQLite | Output | N |

# Drag

![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/Drag_Inspector.png)

The Drag component currently treats the drone a point mass object with a given drag factor, where drag factor is the cross-sectional area to the wind multiplied by coefficient of drag. These two variables have been rolled into one to allow for easier automated incrementation for experiments looking into the effects of relative performance between drones. The drag component uses the drag equation and does not support angular drag. The drag component can be disabled without needing to change any variables or references. The built-in unity drag model or an external drag model can then be used instead.

The variable table for Drag is given below:

| Variable Name | Description | Actioner | Input / Output | Units |
| --- | --- | --- | --- | --- |
| `Drag_Factor` | A combination of coefficient of drag and drag cross sectional area | User | Input | N/a |
| `Air_Density` | Density of air in the environment | User | Input | Kg/m3 |
| `Velocity` | Velocity vector of drone | Ridgidbody | Input | m/s |
| `DragVector` | Drag force vector applied to ridgidbody | Drag | Output | N |
| `DragForce` | Drag force magnitude used for debugging | Drag | Output | N |

# Guidance

![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/Guidance_Inspector.png)

The guidance component is the most complex components, and is where logic regarding target selection, and guidance algorithms are located. They are currently 4 guidance modes available:

1. Aim for target
2. Proportional Navigation
3. Straight Line
4. Circle

Aim for target involves setting the heading of the LOS between target, and drone as the heading of the drone. Proportional navigation is accepted as being a better guidance method as it works on maintaining a collision course for a future location see &quot;Fundamentals Of Proportional Navigation&quot; (Murtaugh &amp; Criel, 1966). Straight Line adds a thrust force in the forward direction of the drone, while circle maintains a constant turn rate by adding a torque, while maintaining a constant thrust force in the forward direction. The Headings for Circle, Aim for target and Straight Line are maintained by the Heading Controller. The Heading Controller is a purely proportional controller contained within the Guidance class file. The gain for the controller is set within the class.

The modes are selected in the Drone\_Configuration Inspector using

The variable table for Guidance is given below:

| Variable Name | Description | Actioner | Input / Output | Units |
| --- | --- | --- | --- | --- |
| `ThrustOut` | Propeller Thrust output | PropDataSQLite | Input | N |
| `Time_To_wait` | Delays the drone setting off of at the start of a run/reset | Drone\_Configuration | Input | S |
| `Aim_4_Target` | If true drone will use &quot;Aim for Target guidance&quot; | Drone\_Configuration | Input | True/false |
| `PN_Basic` | If true will use proportional navigation guidance | Drone\_Configuration | Input | True/false |
| `Straight_Line` | Drone will fly in a straight line with fixed thrust | Drone\_Configuration | Input | True/false |
| `Circle` | Drone will fly with a constant turn rate at a fixed thrust | Drone\_Configuration | Input | True/false |
| `TurnRateSP` | Turn rate setpoint for Circle mode | Drone\_Configuration | Input | Deg/s |
| `NC` | Navigation Constant used by PN guidance | Drone\_Configuration | Input | m/s^2 |
| `Throttle` | Throttle Output to Drone\_Configuration | Guidance | Output | % |