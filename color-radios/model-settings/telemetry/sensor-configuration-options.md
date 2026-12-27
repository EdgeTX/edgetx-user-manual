# Sensor Configuration Options

The below options can be configured for sensors:

* **Name:** Name of the sensor - up to 4 characters.
* **Type:** Options are **custom** or **calculated**. Custom sensors are defined by the hardware. Calculated sensors are a sensors whose value is calculated using other sensors values. See below for more information on calculated sensors.
* **ID:** This number indicates what type of sensor it is. It contains two parts. The first part is the ID number which defines the sensor type. The second part is the instance number for the hardware. If multiple sensors of the same type are configured, the instance numbers must be unique.
* **Unit:** The unit for the sensor. This unit is used when the sensor value is displayed on the screen or read aloud.
* **Precision:** Specifies the number of digits after the decimal point when the sensor value is displayed on the screen. The number is truncated based on this setting.
* **Ratio:** Specifies the ratio value to multiply with the sensor value as needed by some sensors. When **Unit** is set to **rpms**, this field is replaced by **Blades** - the number of rotor blades used to calculate RPM from the raw sensor pulses.
* **Offset:** Specifies the offset value to add to the sensor value. When **Unit** is set to **rpms**, this field is replaced by **Multiplier**, used instead of an offset to scale the RPM value.
* **Auto Offset:** When selected, the first received value is used as offset. You can use the [Reset telemetry](../../reset-telemetry.md) option to reset the offset on already configured sensors.
* **Positive:** When selected, the value of the sensor will be displayed only when it is a positive number. Displays zero when the sensor value becomes a negative number.
* **Filter:** When selected, the sensor value becomes a rolling average of the last 5 received values.
* **Logs:** When selected, the value of this sensor will be saved in the log file. SD Card logging is configured in [Special Functions](../special-functions.md) or Global Functions.

Calculated sensors contain the additional configuration options:

* **Formula:** Type of calculation to use. Options include:
  * **Add:** Add the values of up to 4 designated sensors.
  * **Average:** Calculates the average value of up to four designated sensors.
  * **Minimum:** Find the minimum value of up to 4 designated sensors.
  * **Maximum:** Find the maximum value of up to 4 designated sensors.
  * **Multiply:** Multiplies the value of 2 sensors.
  * **Totalize:** Calculate the cumulative value of one sensor.
  * **Cell:** This is the formula for FrSKY Lipo battery sensor. It uses the **Cell sensor** field to select the source sensor, and displays the cell voltage specified by the number in "Cell index" field.\
    If you specify "Lowest" in "Cell index" field, the voltage of the cell with the lowest is displayed.\
    If you specify "Highest" in "Cell index" field, the voltage of the cell with the highest is displayed.\
    If you specify "Delta" in "Cell index" field, the voltage difference between lowest and highest cell is displayed
  * **Consumpt:** Calculates the power consumption (mAh) by cumulatively adding the values of the sensor selected in the **Current sensor** field.
  * **Distance:** Calculates the distance between the receiver and the radio using the sensors selected in the **GPS sensor** and **Alt sensor** fields.
* **Source 1, 2, 3, 4:** For the Add, Average, Minimum, Maximum, Multiply, and Totalize formulas, these are the sensors that will provide the argument values used in the formula defined above. (The Cell, Consumpt, and Distance formulas instead use their own dedicated source fields, described above.)
* **Global variables as a source:** For the Add, Average, Minimum, Maximum and Multiply formulas, a global variable can be used as a source instead of a sensor. The value is used as it is displayed, including its decimals. An inverted global variable is subtracted, or for Multiply, the result is divided by it (shown as **/GV1**). For example, multiplying the battery voltage by **/GV1**, with GV1 set to the number of cells, gives the average cell voltage.
* **Persistent:** When selected the sensor values will be saved when switching between models or powering down the radio.

<figure><img src="../../../.gitbook/assets/color_telemetry_calculated-sensor.png" alt=""><figcaption><p>Calculated sensor that divides the battery voltage by a global variable</p></figcaption></figure>
