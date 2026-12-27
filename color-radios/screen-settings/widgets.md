# Widgets

{% hint style="info" %}
After a widget has been setup, long pressing on the widget will give you the two menu options: **Full screen** and **Widget** settings. For some widgets, full-screen mode will offer additional functionality. To exit out of full-screen mode, long-press the RTN / Back button.
{% endhint %}

Below are descriptions and configuration options for widgets included with EdgeTX.

### BattAnalog

<figure><img src="../../.gitbook/assets/color_widget_battanalog_full-size_v3.png" alt=""><figcaption><p>BattAnalog Widget</p></figcaption></figure>

Displays a graphical representation of the charge level of a battery. It can automatically detect the cell count of the battery. It works with telemetry where only the total battery voltage is received. The configurable options are:

* **Voltage Sensor** - Sensor for the battery voltage to use.
* **Battery Type** - Type of battery, used to calculate the remaining battery percentage. Options are: LiPo, LiPo-HV (high voltage), Li-Ion, LifePO4
* **Cell Count** - Number of cells in the battery. Options are: Auto Detection (Default), or 1 to 14 cells
* **Show Voltage as:** - Selects the voltage to show as the main value. Options are: Single Cell (average), Total Voltage
* **Text Color** - Opens the color picker to choose the color for the text.
* **Generate Telemetry Cell** - When enabled, creates a telemetry sensor named "cell" with the average cell voltage, so that you can use it elsewhere, such as in logical switches.

### BattCheck

<figure><img src="../../.gitbook/assets/color_widget_battcheck_2x1_v3.png" alt=""><figcaption><p>BattCheck Widget</p></figcaption></figure>

Displays a graphical representation of the charge level of a battery. The percentage is based on the cell with the lowest voltage. It works with telemetry where individual cell voltage is received, such as FLVSS liPo Voltage Sensor. The configurable options are:

* **Cells Sensor** - Sensor for the cell voltages to use.
* **Text Color** - Opens the color picker to choose the color for the text.
* **Show Voltage as:** - Selects the voltage to show as the main value. Options are: Single Cell, Total Voltage. The single cell shown is the one with the lowest voltage, although the radio calls this option "Single Cell (average)".
* **Battery Type** - Type of battery, used to calculate the remaining battery percentage. Options are: LiPo, LiPo-HV (high voltage), Li-Ion, LifePO4

{% hint style="info" %}
The version of this widget for the FlySky NV14, EL18 and NB4+ has these options instead: **Sensor**, **Color**, **Shadow**, **LowestCell** (shows only the voltage of the lowest cell) and **Lithium\_Ion** (for Li-Ion batteries).
{% endhint %}

### **Event Demo**

<div><figure><img src="../../.gitbook/assets/color_widget_event-demo_v3.png" alt=""><figcaption><p>Event Demo Widget</p></figcaption></figure> <figure><img src="../../.gitbook/assets/color_widget_event-demo_fullscreen_v3.png" alt=""><figcaption><p>Event Demo Widget Full Screen</p></figcaption></figure></div>

Demonstrates handling of key and touch events in full screen mode. For demo purposed only. The configurable options are:

* **size** - Changes the size of the box in full screen mode.

### **Flights**

<figure><img src="../../.gitbook/assets/color_widget_flights_v3.png" alt=""><figcaption><p>Flights Widget</p></figcaption></figure>

Counts your number of flights. It gives you an audio notification when a flight has been counted, and announces the total number of flights for the model when the flight has ended.

The configurable options are:

* **Type** - The rules used to detect a flight. See the table below.
* **Arm Switch Position** - Designated Arm/Safe switch, and the position in which the model is armed.
* **Motor Channel** - Channel for the motor.
* **Text color** - Opens the color picker to choose the color for the text.
* **Min flight duration (sec)** - Minimum flight duration for the flight to be counted. The default is 30 seconds.
* **Enable sounds** - When enabled, plays the sounds and announcements.
* **Auto debug** - When enabled, shows status information if the widget is large enough.
* **count above 1000 (use GV8)** - When enabled, global variable GV8 is used as well, so that more than 999 flights can be counted.

| Type                    | A flight starts when                                                 | A flight ends when                   |
| ----------------------- | -------------------------------------------------------------------- | ------------------------------------ |
| 1. Plane with Telemetry | Telemetry is received, the arm switch is on and the motor is running | Telemetry is lost                    |
| 2. Plane no Telemetry   | The arm switch is on and the motor is running                        | The arm switch is off                |
| 3. Heli \[RPM]          | Telemetry is received and the `Hspd` sensor is above 500 rpm         | The `Hspd` sensor is 500 rpm or less |
| 4. Heli \[Arm]          | Telemetry is received and the arm switch is on                       | Telemetry is lost                    |
| 5. By switch            | The arm switch is on                                                 | The arm switch is off                |
| 6. DLG \[Height]        | Telemetry is received and the `VSpd` sensor shows a launch           | The `Alt` sensor is below 2 m        |

_**Additional notes regarding this widget:**_

A flight is counted once the start conditions have been met for the minimum flight duration. For the DLG type, this is always 1 second. The flight is considered ended when the end condition has been met for 8 seconds.

The number of flights is stored in global variable GV9, in flight mode FM0. **Do NOT use this widget if your model uses GV9 for something else**, or GV8 when **count above 1000 (use GV8)** is enabled! To correct the number of flights, change the value of the global variable.

Each flight is also added to the `flights-history.csv` file on the SD card.

### Gauge

<figure><img src="../../.gitbook/assets/color_widget_gauge_v3.png" alt=""><figcaption><p>Gauge Widget</p></figcaption></figure>

Shows a bar graph for the source value. The configurable options are:

* **Source** - Source for the gauge.
* **Min** - Minimum value for the gauge. This value will be 0%
* **Max** - Maximum value for the gauge. This value will be 100%
* **Color** - Opens the color picker to choose the color for the gauge text and bar.

### **Gauge Rotary**

<figure><img src="../../.gitbook/assets/color_widget_gauge-rotary_v3.png" alt=""><figcaption><p>Gauge Rotary Widget</p></figcaption></figure>

A configurable analog style gauge with a needle. Also shows the minimum and maximum values that were read by the gauge with green and red needles. The configurable options are:

* **Source** - Source for the gauge.
* **Min** - The minimum (lowest) gauge value. When both **Min** and **Max** are -1, the widget chooses the range based on the name of the source.
* **Max** - The maximum (highest) gauge value.
* **HighAsGreen** - **Enable** for a sensor where high values are good. **Disable** for sensor where low values are good.
* **Precision** - The number of decimals to display, 0 or 1.

### **Ghost**

<figure><img src="../../.gitbook/assets/color_widget_ghost.jpg" alt=""><figcaption><p>Ghost Widget Normal Mode and VTX Mode</p></figcaption></figure>

The Ghost widget will display RF receiver or video transmitter telemetry data based on the mode that is configured.

In normal mode, the widget provides RF Mode (RFMD), Frame Rate (FRATE), Link Quality (RQLY), and Transmit Power (TPWR)

In video mode, the widget provides Video Band (VBAN), Video Frequency (VFRQ), Video channel (VCHAN), and Video Power (VPWR)

The configurable options are:

* **VTX** - When enabled, the widget shows the video mode.

### **LibGUI Demo**

<figure><img src="../../.gitbook/assets/color_widget_libgui-demo_v3.png" alt=""><figcaption><p>LibGUI Demo Widget</p></figcaption></figure>

This widget is a demo for the LibGUI library. This library is not normally run by itself. Instead, it provides interactive functions to other Lua scripts that use it. The widget must be run in full-screen mode to demo the library's functionality.

### **Model info**

<figure><img src="../../.gitbook/assets/color_widget_model-info_v3.png" alt=""><figcaption><p>Model Info Widget</p></figcaption></figure>

Displays the selected model name and picture (if configured in model settings). The configurable options are:

* **Color** - Opens the color picker to choose the color for the name text.
* **Size** - Size for the name text. Options are STD (Default), BOLD, XXS, XS, L, XL, LXL, XXL
* **Fill background?** - Adds a solid background color to the widget when enabled
* **BG Color** - Opens the color picker to choose the color for the background.
* **Use Theme Color** - When enabled, overrides the text color with the text color of the configured theme.

### **Outputs**

<figure><img src="../../.gitbook/assets/color_widget_outputs_v3.png" alt=""><figcaption><p>Outputs Widget</p></figcaption></figure>

Shows the channel output values in a bar graph. The number of channels that are displayed is dependent on the size of the widget. The configurable options are:

* **First channel** - selects the first channel to display in the widget.
* **Last channel** - selects the last channel to display in the widget.
* **Fill background** - Adds a solid background color to the widget when enabled
* **BG Color** - Opens the color picker to choose the color for the background.
* **Text Color** - Opens the color picker to choose the color for the text.
* **Color** - Opens the color picker to choose the color for the output bars.

### Serial Power Port Demo

<figure><img src="../../.gitbook/assets/color_widget_serial-power-demo_v3.png" alt=""><figcaption><p>Serial Power Port Demo Widget</p></figcaption></figure>

A demo widget to show you how the power port can be used. It must be run in full screen mode. The configurable options are:

* **Color** - Opens the color picker to choose the color for the text.

### **SOARETX**

<figure><img src="../../.gitbook/assets/color_widget_soaretx_v3.png" alt=""><figcaption><p>SoarETX Widget</p></figcaption></figure>

The EdgeTX version of the SoarOTX tool. It is a package of sailplane models for EdgeTX transmitters. It provides Lua scripts for timing and scorekeeping, graphing of log data (e.g. altitude graphs), and model configuration.

For more information about the configuration and use of this widget please see [https://github.com/jfrickmann/SoarOTX/wiki/SoarETX-for-color-radios](https://github.com/jfrickmann/SoarOTX/wiki/SoarETX-for-color-radios).

A demo of this tool can be seen here: [https://www.youtube.com/watch?v=5NSvxUNKM\_c](https://www.youtube.com/watch?v=5NSvxUNKM_c)

### **Text**

<figure><img src="../../.gitbook/assets/color_widget_text_v3.png" alt=""><figcaption><p>Text Widget</p></figcaption></figure>

Displays a user-customizable text field. The configurable options are:

* **Text** - Text to display
* **Color** - Opens the color picker to choose the color for the text.
* **Size** - Size for the text. Options are STD (Default), BOLD, XXS, XS, L, XL, LXL, XXL
* **Shadow** - When enabled, adds a shadow to the text.
* **Alignment** - Alignment of the text in the text box. Options are: Left, Center, Right

### **Timer**

<figure><img src="../../.gitbook/assets/color_widget_timer_v3.png" alt=""><figcaption><p>Timer Widget</p></figcaption></figure>

Displays the selected timer. No configurable options other than timer selection.

### **Timer2**

<figure><img src="../../.gitbook/assets/color_widget_timer2_v3.png" alt=""><figcaption><p>Timer2 Widget</p></figcaption></figure>

Displays the selected timer with the timer text scaled based on the select widget size and has the following configuration options:

* **Text Color** - Opens the color picker to choose the color for the text.
* **Timer** - Timer to display.
* **Use Days** - Shows days when the time value is over 24 hours when enabled.
* **Header** - Selects what is shown above the time. Options are: Timer Name & Number, Timer Name, Timer Number, No Header. This option isn't available on radios with a 320x240 or 320x480 screen.

### **TxGPStest**

<figure><img src="../../.gitbook/assets/color_widget_txgpstest_full-size_v3.png" alt=""><figcaption><p>TxGPSTest Widget</p></figcaption></figure>

Displays GPS Information in text format. There are no configurable options.

### **Value**

<figure><img src="../../.gitbook/assets/color_widget_value_v3.png" alt=""><figcaption><p>Value Widget</p></figcaption></figure>

Displays a numeric value of the defined source as text. The configurable options are:

* **Source** - source for the text to be displayed
* **Color** - Opens the color picker to choose the color for the text. User can choose between RGB and HSV color model to choose the color. You can also select one of the configured theme system colors.
* **Shadow** - When enabled, adds a shadow to the text.
* **Align Label** - Aligns the label text. Options include: **Left**, **Center**, **Right**
* **Align Value** - Aligns the value text. Options include: **Left**, **Center**, **Right**

### Value2

<figure><img src="../../.gitbook/assets/color_widget_value2_full-size_v3.png" alt=""><figcaption><p>Value2 Widget</p></figcaption></figure>

Displays a numeric value of the defined telemetry source as text. The text will scale based on the size of the widget grid that is selected. The widget will detect the end of the flight (by no longer receiving telemetry) and will then display the min and max values of the configured telemetry sensor.

The configurable options are:

* **Source** - Telemetry source for the text to be displayed
* **Text Color** - Opens the color picker to choose the color for the text. User can choose between RGB and HSV color model to choose the color. You can also select one of the configured theme system colors.
* **Suffix** - Appends a text label after the configured telemetry name label.
* **Show Min / Max** - When enabled, shows the min and max values of the sensor.
* **Background Enabled** - Adds a solid background color to the widget when enabled.
* **Background Color** - Opens the color picker to choose the color for the background.
