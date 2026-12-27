# Additional Radio settings

Selecting one of the buttons on the **Radio Settings** screen will take you to one of the additional setting screens below. Some buttons are only shown on radios with the matching hardware.

Many of the additional settings here are self-explanatory. Only those settings needing clarification will be mentioned below.

### Sound

<figure><img src="../../../.gitbook/assets/color_radio-settings_sound.png" alt=""><figcaption><p>Sound Options</p></figcaption></figure>

**Mode** - configures when to play sounds.

* **All -** Beeps when the buttons are pressed and sounds are played when there are alerts or warnings.
* **No Key -** No beeps when buttons are pressed or the scroll wheel is turned but does play sounds when there are alerts or warnings. Also plays sounds triggered by special functions.
* **Alarm -** Only plays alarm or warning sounds. Also plays sounds triggered by special functions.
* **Quiet -** No Beeps or sounds are played.

**Volume**

The master volume for the radio.

**Beeps volume / Beeps length / Beeps pitch**

Sliders/fields controlling the volume, length, and pitch of the radio's key-press and alert beeps.

**Wav volume**

The volume for alerts and warnings and sounds that are played with the **Play track** special function

**Background volume**

The volume for background .wav files (music) that are played with the **BGMusic** special function

**Control**

A switch, pot, slider or other source that sets the volume directly. Set it to **---** to use the **Volume** slider above. "Overridden by SF/GF" is shown next to it while a **Volume** special function or global function is active, as that function takes priority.

### Variometer

<figure><img src="../../../.gitbook/assets/color_radio-settings_variometer.png" alt=""><figcaption><p>Variometer options</p></figcaption></figure>

**Volume**

The volume for variometer beeps.

**Pitch at Zero / Pitch at Max**

The tone frequency (Hz) played at zero vertical speed and at maximum vertical speed respectively.

**Repeat Zero**

The time before the tone repeats in milliseconds.

{% hint style="info" %}
Note: In order for the variometer to function, it must be turned on via the **Vario** special or global function. See [Special Functions](../../model-settings/special-functions.md) for more information on how to configure this.
{% endhint %}

### Haptic

<figure><img src="../../../.gitbook/assets/color_radio-settings_haptic.png" alt=""><figcaption><p>Haptic (vibration) options</p></figcaption></figure>

**Mode** - configures when the radio vibrates.

* **All -** Vibrates when the buttons are pressed and when there are alerts or warnings.
* **No Key -** No vibrations when buttons are the pressed or scroll wheel is turned but does vibrate when there are alerts or warnings.
* **Alarm -** Only vibrates for alarms or warning sounds.
* **Quiet -** No vibrations are made.

### Alarms

<figure><img src="../../../.gitbook/assets/color_radio-settings_alarms.png" alt=""><figcaption><p>Alarm options</p></figcaption></figure>

#### Sound Off

An "alarms disabled" visual warning is displayed when the transmitter is turned on if the sound mode is set to quiet.

#### Check RSSI on Shutdown

Checks if a receiver is still connected to the radio on attempted shutdown. Makes a audio and visual alert if one is detected.

#### Trainer Shutdown Alarm

Checks if there is a trainer signal still active on attempted shutdown. Makes an audio and visual alert if one is detected.

### Backlight

<figure><img src="../../../.gitbook/assets/color_radio-settings_backlight.png" alt=""><figcaption><p>Backlight options</p></figcaption></figure>

**Mode**

* **Off** – Always off.
* **Keys** – Turns on when buttons are pressed.
* **Ctrl** – Turns on when sticks, switches, and knobs are used.
* **Both** – Turns on when buttons, sticks, switches, and knobs are used.
* **ON** – Always on.

#### Time

The length in seconds that the backlight is on. The minimum value is 5 seconds. The maximum value is 600 seconds.

#### Alarm

The backlight turns on when there are alarms or warnings.

#### Backlight ON brightness / Backlight OFF brightness

Sliders that set the backlight brightness level used while the backlight is "on" (per the Mode setting above) and while it is "off" (dimmed) respectively.

#### Control

A switch, pot, slider or other source that sets the brightness, between the OFF brightness and the ON brightness. Set it to **---** to use the ON brightness setting. "Overridden by SF/GF" is shown next to it while a **Backlight** special function or global function is active, as that function takes priority.

#### Keys Backlight (select radios)

Toggles a separate backlight for the radio's buttons. Only available on radios with backlit buttons (e.g. the Jumper T18).

### Status LED (select radios)

<figure><img src="../../../.gitbook/assets/color_radio-settings_status-led.png" alt=""><figcaption><p>Status LED options (shown on a RadioMaster TX15)</p></figcaption></figure>

Sets the color that the radio's status LED shows for each state. Only available on radios whose status LED can show more than one color, and only the colors that the LED can show are listed.

* **Error** - Used while a warning or error message is displayed, such as a throttle or switch warning.
* **Ready** - Used when the radio is ready, but no RF module is transmitting.
* **Transmitting** - Used when the internal or external RF module is transmitting.

The defaults are red for **Error**, blue for **Ready** and green for **Transmitting**. If the LED cannot show one of these colors, another color is used.

Radios with a dimmable status LED also have these settings:

* **Brightness** - The brightness of the status LED.
* **Control** - A switch, pot, slider or other source that sets the brightness. Set it to **---** to use the **Brightness** slider. The LED is never turned off completely.

### GPS

<figure><img src="../../../.gitbook/assets/color_radio-settings_gps.png" alt=""><figcaption><p>GPS options</p></figcaption></figure>

{% hint style="info" %}
The GPS configuration settings are only for when a GPS has been installed on the radio, not the model's GPS.
{% endhint %}

#### Time Zone:

The time offset from UTC where the radio is being used. Can be configured in 15 minute increments.

#### Adjust RTC

Adjust the transmitter's real-time clock to match the time determined by the GPS.

#### Coordinate Format

The GPS coordinate format that will be displayed.

### Enabled Features

<figure><img src="../../../.gitbook/assets/color_radio-settings_enabled-features.png" alt=""><figcaption><p>Enabled Features</p></figcaption></figure>

The **Enabled Features** section of Radio Settings allows you to configure the _**Global**_ _**settings**_ for which pages are visible in the Quick Menu. The configuration setting for the active model will show to the right of the toggle switch. The model configuration will override the global configuration.

{% hint style="info" %}
_**Note:**_ Turning off a page only hides the page and does not change the items already configured in that page.

**EXCEPTION:** Turning off the Global / Special Functions page will disable configured global / special functions for that model.
{% endhint %}

### Manage Models

<figure><img src="../../../.gitbook/assets/color_radio-settings_manage-models.png" alt=""><figcaption><p>Manage Models settings</p></figcaption></figure>

**Model quick select** - Affects Manage Model screen. Both options require you first to select the desired model using the scroll wheel or short tap.

* When OFF: short/long tap (short/long ENTER) on the selected model will show the menu, where you can "Select model" to set it to active.
* When ON: short tap (short ENTER) on the selected model will set it active immediately. To activate the menu, make a long tap or long ENTER.

**Label select** - '**Multi select**' or '**Single select**' (Multi select is the default). If Single select is chosen then only a single label can be selected.

**Label matching** - '**Match all**' or '**Match any**' (Match all is the default). Match all is the current logic - only models having all selected labels are shown. Match any will show models with any of the selected labels.

**Favorites matching** - Only available when '**Match any'** is selected for Label matching. Options are '**Must match**' and '**Optional match**' (Must match is the default). Only applies when 'Favorites' is in one of the selected labels. If 'Must match' is selected then only shows models that have Favorites AND the other selections. If 'Optional match' is selected then models that match Favorites OR any of the other labels are shown.

### Key Shortcuts

<figure><img src="../../../.gitbook/assets/color_radio-settings_key-shortcuts.png" alt=""><figcaption><p>Key Shortcuts settings</p></figcaption></figure>

**Key lock (select radios)** - When enabled, holding the two keys named in the option's label together (e.g. "Key lock (SYS+MDL hold)") locks the radio's keys. Hold the same keys again to unlock them. The sticks, switches and trims still work while the keys are locked. The specific key combo shown varies by radio model. Only available on radios with a suitable layout or sufficient hardware keys.

**Short Press / Long Press** - Sets what a short press and a long press of the **\[SYS]**, **\[MDL]** and **\[TELE]** buttons will open. You can choose a page from the Quick Menu, an app, or the Quick Menu itself. The same page cannot be assigned to more than one shortcut. The defaults are:

| Button      | Short press                  | Long press              |
| ----------- | ---------------------------- | ----------------------- |
| **\[SYS]**  | Open Quick Menu              | Tools - Apps            |
| **\[MDL]**  | Model Setup - Model Settings | Manage Models           |
| **\[TELE]** | UI Setup - Current Screen    | Tools - Channel Monitor |

**Reset** - Sets all of the shortcuts back to the defaults.

### Quick Menu Favorites

<figure><img src="../../../.gitbook/assets/color_radio-settings_quick-menu-favorites.png" alt=""><figcaption><p>Quick Menu Favorites settings</p></figcaption></figure>

Selects up to 12 pages or apps to show in the **Favorites** group at the start of the Quick Menu. The **Favorites** group is only shown when at least one favorite is configured.
