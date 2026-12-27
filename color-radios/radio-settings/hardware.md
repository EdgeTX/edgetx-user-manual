# Hardware

<figure><img src="../../.gitbook/assets/color_hardware.png" alt=""><figcaption><p>Hardware Screen</p></figcaption></figure>

The **Hardware** screen is where you configure hardware specific-settings for your radio. It contains the following configuration options:

**Battery meter range** - Sets the maximum and minimum voltage for the battery meter. This should be set based on the type of battery you are using.

**Battery Calibration** - Set this value to match the transmitter battery voltage.

**Check RTC voltage** - When enabled, checks the RTC battery at startup and warns you if the battery voltage is low.

{% hint style="info" %}
The value at the side of the toggle is the current voltage of the RTC battery. To make the reading more accurate, a small load is placed on the battery, which may cause the value to start to fluctuate or "jitter" on each measurement cycle. If this jitter is excessive, it may be a sign the battery nearly flat.
{% endhint %}

**ADC Filter** - Enables or disables the ADC Filter. This filter can also be enabled/disabled per model in the model settings.

{% hint style="info" %}
The ADC filter is a filter for the proportional channels (sticks, pots, sliders), smoothing out smaller fast movements that occur due to noise in the system electronics. Normally, this filter should be _disabled_ for models with flight controllers.
{% endhint %}

**Mute if no sound: -** When enabled, puts the transmitter in mute mode until a sound needs to be played. This prevents interference noise from high-powered TX modules from coming out of the transmitter speakers.

**Trainer lead** (select radios) - Sets the type of trainer cable that you use. Only available on the FlySky PL18, PL18EV, PL18U, EL18, NV14, NB4+, PA01 and ST16.

* **Crossover** - The default. Use this with the trainer lead supplied with the radio.
* **Standard** - Use this with a standard straight trainer lead.

### **Internal RF Type**

Select the module type for the internal module bay. Options are: **Multi, XJT, ISRM, CRSF**. When **CRSF** is selected, you can also select the baud rate. You can read more about baud rates [here](https://www.expresslrs.org/2.0/quick-start/transmitters/tx-prep/).

**Antenna** (select radios) - On radios with a switchable internal/external antenna, sets which antenna is used. Options are **Internal**, **Ask** (prompt on startup), **Per model** (configured individually on each model's [Internal / External RF](../model-settings/model-setup/internal-external-rf.md) page), **Internal + External**, and **External**.

### **External RF Sample Mode**

Options are Normal and OneBit. The default setting of **Normal** should be used by most users. Only users of X9D+ and X7 radios may want to use **OneBit** mode.

{% hint style="info" %}
The X9D+ and X7 radios have a slow inverter that causes problems with the reception of fast UART signals, resulting in telemetry warnings and issues with LUA scripts using the CRSF protocol. A 10k resistor on the circuit board could be replaced to fix the issue, but this was not always effective. EdgeTX has developed OneBit Mode, which changes the UART sampling behavior to ignore slow leading edges, allowing the CRSF protocol to be run at the full 400k baud rate without hardware modifications to the radio.
{% endhint %}

### **Bluetooth**

{% hint style="info" %}
_**Note:** This option is only visible on custom compiled versions of EdgeTX with the **Bluetooth** flag enabled._
{% endhint %}

**Mode - mode that the bluetooth module will be used in. The options are:**

* **---** - Off
* **Telemetry** - used for sending telemetry data over bluetooth.
* **Trainer** - used for bluetooth trainer mode

**Name -** the name the bluetooth device will be seen as.

**Settings Cog Icon** - when selected will show you:

* **PIN Code** - PIN code for bluetooth device in the radio (visible in **Telemetry** mode only)
* **Local addr -** Identifying address of the bluetooth device in the radio.
* **Dist addr -** Identifying address of bluetooth device that radio is connected to.

### **Serial Port**

Displays a list of available auxiliary serial ports that can be configured and used. The listed ports are based on the ports that are available in the particular radio hardware. The ports listed below are for example only and may not be present in your radio.

* **AUX1** - First available auxiliary serial port can be configured with the below options:
  * **OFF** - Turned off.
  * **Telem Mirror** - The same telemetry data that goes to the external module bay is sent to the serial port.
  * **Telemetry In** - Receive telemetry data over the serial port.
  * **SBUS Trainer** - Connect the Instructor and Student radios over the serial port.
  * **SBUS Trn Inv.** (select radios) - Same as SBUS Trainer, but with inverted signal polarity for hardware that requires it. Not available on all radios.
  * **LUA** - Send/receive data to/from Lua script.
  * **GPS** - Receive GPS telemetry data over the serial port.
  * **CLI** - Send commands to the radio via the command line.
  *   **External Module** - This allows configuring the external access mod on runtime rather than by compilation option. First, configure the hardware port (only available on `AUX1` as `AUX2` has no TX DMA)\
      [![Screenshot 2022-10-15 at 20 46 59](https://user-images.githubusercontent.com/1050031/196003113-a1e4a38e-c007-4b49-b691-d806ff5e7600.png)](https://user-images.githubusercontent.com/1050031/196003113-a1e4a38e-c007-4b49-b691-d806ff5e7600.png)

      Then the module can be chosen:\
      [![Screenshot 2022-10-15 at 20 47 42](https://user-images.githubusercontent.com/1050031/196003145-41fd9f94-22b6-4646-b77a-ade379d15965.png)](https://user-images.githubusercontent.com/1050031/196003145-41fd9f94-22b6-4646-b77a-ade379d15965.png)
  * **AUX2** - Second available auxiliary serial port (depending on hardware), which has the same options as AUX1, except for External Module
  * **USB-VCP** - Virtual COM Port. This is one of the options presented when connecting your radio to the PC with most radios. Is often set to 'CLI' for radios with internal ExpressLRS RF modules in order to do firmware updates.

{% hint style="warning" %}
Do not exceed 3.3V on the AUX serial port TX/RX pins - this warning is shown under each AUX port (but not USB-VCP) on the Hardware screen.
{% endhint %}

* **Port Power** - Enables or disables the power output on the power supply pins next to serial ports that are available on some radios (presently only TX16S has this feature).

### Inputs

**Calibration** - For calibrating your physical radio controls (sticks, pots, sliders & 6-position switch). The radio will prompt you through the calibration steps.

{% hint style="info" %}
For your gimbal/axis calibration, use a left-to-right & up-to-down movement for the gimbals, not a circular movement! Additionally, use the normal amount of pressure at the endpoints. Excessive endpoint pressure will cause the gimbal/axis to be miscalibrated.
{% endhint %}

{% hint style="info" %}
If your radio has a 6 position switch (not to be confused with customizable switches - these do not need calibrating), the procedure for calibrating this is to press each button in sequence from left to right, with a one second pause between each press, when prompted to calibrate analog inputs such as gimbals/axis, pots and sliders.
{% endhint %}

#### Axis, Pots, and Switches Buttons

<div><figure><img src="../../.gitbook/assets/color_hardware_axis.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/color_hardware_pots.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/color_hardware_switches.png" alt=""><figcaption></figcaption></figure></div>

Selecting one of the Axis, Pots, or Switches buttons will open the configuration screen. On these screens, you will see all the physical radio controls pre-defined by EdgeTX. Here you can add a 3 character label to the control as well as change the type of control as needed. Additionally, controls listed under the Pots screen can also be configured to be inverted.

**Customizable Switches** (select radios) - Opens the radio-wide configuration screen for the customizable switches, similar to the per-model [Customizable Switches](../model-settings/model-setup/customizable-switches.md) page. Only shown on radios with customizable switch hardware.

<figure><img src="../../.gitbook/assets/color_radio-settings_hardware_customizable-switches.png" alt=""><figcaption><p>Radio-wide Customizable Switches Screen</p></figcaption></figure>

### Debug

<div><figure><img src="../../.gitbook/assets/color_hardware_analogs.png" alt=""><figcaption><p>Analog Debug Screen</p></figcaption></figure> <figure><img src="../../.gitbook/assets/color_hardware_keys.png" alt=""><figcaption><p>Switches Test Screen</p></figcaption></figure></div>

The debug section allows for testing and debugging of the analog controls and keys.

**Analogs** - These screens will show you the data for your analog controls (Sticks, Sliders, Pots, 6-position switch) and the touch screen on your radio. There are four views - Calibrated analog, Filtered Raw Analog with deviation, Unfiltered raw analog, and Min Max and range.

**Keys** - This screen will show you the digital data for your keys, switches, trims, and the rotary encoder (roller).

**Customizable Switches** (select radios) - Shows the physical and logical state of the customizable switches, as well as the LED state or color (if the handset supports RGB customizable switches). Only shown on radios with customizable switch hardware.

<figure><img src="../../.gitbook/assets/color_radio-settings_hardware_debug_customizable-switches.png" alt=""><figcaption><p>Customizable Switches Debug Screen</p></figcaption></figure>
