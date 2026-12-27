# Apps

<figure><img src="../../.gitbook/assets/color_apps.png" alt=""><figcaption><p>Tools Screen</p></figcaption></figure>

The **Apps** page in the **Tools** group of the [Quick Menu](../user-interface/#quick-menu) is where you can select Lua script-based tools for execution. Lua scripts that are located on the SD card in the `\SCRIPTS\TOOLS` folder will be listed here. Selecting a tool will execute it in full-screen mode. By default, EdgeTX includes several tools. Other tools can be downloaded and added to the SD card as well. The following tools are included in the default EdgeTX SD card.

#### Model Locator (by RSSI)

<figure><img src="../../.gitbook/assets/color_apps_model-locator.jpg" alt=""><figcaption><p>Model Locator tool</p></figcaption></figure>

The Model Locator tool helps to find a lost model based on the RSSI (if still available). The widget produces an audio representation (variometer style) of the RSSI from the lost model. The widget will also display the RSSI in a visible colorized bar (0-100%).

#### GPS Model Locator

Only shown when the current model has a GPS sensor configured. Helps locate a lost model using its last known GPS position, distance, and heading rather than RSSI.

#### Spectrum (INT)

<figure><img src="../../.gitbook/assets/color_apps_spectrum-int.jpg" alt=""><figcaption><p>Spectrum Analyzer (INT) tool</p></figcaption></figure>

The Spectrum Analyzer tool will show the strength of signals in the 2.4GHz band. It uses the internal MULTI-Module as a 2.4GHz spectrum analyzer.

The display shows frequencies on the 2.4GHz spectrum, from 2400MHz to 2480MHz. The X (horizontal) axis shows the frequency in MHz and the Y (vertical) axis shows relative signal strength.

**T:** Frequency at the center of the plot (fixed at 2440MHz)\
**S:** Bandwidth of the plot (fixed at 80MHz)\
**T:** Position of the cursor (vertical line)

Pressing **ENT** and scrolling left and right allows the **T** value to be changed, which will move the vertical line to highlight a specific frequency.

#### Spectrum (EXT) (select radios)

Same as Spectrum (INT), but uses a compatible multi-protocol module in the external module bay instead of the internal module. Only shown on radios with an external module bay when a Multi-protocol module is configured there.

#### Ghost Module Config (select radios)

Only shown when the external module is set to Ghost. Opens the ImmersionRC Ghost module's own configuration menu.

#### Mic Recorder (select radios)

Only available on radios with a built-in microphone. Records audio to the SD card.

#### Wizard Loader

<div><figure><img src="../../.gitbook/assets/color_apps_wizard-loader.jpg" alt=""><figcaption><p>Wizard Loader tool</p></figcaption></figure> <figure><img src="../../.gitbook/assets/color_apps_wizard-loader_plane.jpg" alt=""><figcaption><p>Plane Wizard</p></figcaption></figure></div>

The Wizard Loader tool assists you in setting up a new model by running a setup wizard for a particular model type. Once the model type is selected, the wizard will take you through a series of prompts and then configure your selected model based on the information provided.

_**NOTE: The wizard does not create a new model, it only configures the currently selected model. You must manually create a new model first and then run the wizard. If you run this wizard on an already configured model, it will overwrite your model settings!**_

{% hint style="info" %}
Additional EdgeTX compatible Lua scripts can be downloaded from: [https://github.com/EdgeTX/lua-scripts](https://github.com/EdgeTX/lua-scripts)
{% endhint %}
