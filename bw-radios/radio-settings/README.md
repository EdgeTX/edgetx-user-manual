# Radio Settings

### Tools

Pressing the **\[SYS]** button from the Main view will open the **Tools** screen.

The **Tools** page in Radio Settings is where you can select Lua script-based tools for execution. Lua scripts that are located on the SD card in the **Tools** folder will be listed here. Selecting a tool will execute it. By default, EdgeTX includes several tools. Other tools can be downloaded and added to the SD card as well. The following tools are included in the default EdgeTX SD card.

### Wizard Loader

<div><figure><img src="../../.gitbook/assets/bw128_tools_wizard-loader.png" alt=""><figcaption><p>Setup Wizard</p></figcaption></figure> <figure><img src="../../.gitbook/assets/bw128_tools_wizard-loader_throttle.png" alt=""><figcaption><p>Setup Wizard Configuration menu</p></figcaption></figure></div>

The Wizard Loader tool assists you in setting up a new model by running a setup wizard for a particular model type. Once the model type is selected, the wizard will take you through a series of prompts and then configure your selected model based on the information provided.

_**NOTE: The wizard does not create a new model, it only configures the currently selected model. You must manually create a new model first and then run the wizard. If you run this wizard on an already configured model, it will overwrite your model settings!**_

{% hint style="info" %}
Additional EdgeTX compatible Lua scripts can be downloaded from: [https://github.com/EdgeTX/lua-scripts](https://github.com/EdgeTX/lua-scripts)
{% endhint %}

### PWM output (select radios)

This tool is built into the firmware, so it does not need a script on the SD card. It outputs the value of a channel as a servo signal, for example to test a servo. Only available on the RadioMaster MT12. Select the channel to use as the source, or **---** to turn the output off. The output stops when you leave the tool.

Pressing the **\[PAGE>]** button will take you to the **SD Card** screen.
