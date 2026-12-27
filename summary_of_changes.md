# Summary of changes since v2.12

Below is a summary of changes that affect the user interface and/or how EdgeTX functions. It does not cover all bug fixes. For a _**complete**_ list of changes (including bug fixes), please read the release notes.

#### Generally

* New hardware support:
  * BETAFPV NexRadio 14 ([#8057](https://github.com/EdgeTX/edgetx/pull/8057))
* Volume and backlight brightness can be controlled directly by a pot, slider, switch or other source, with the new **Control** option in the radio settings ([color](color-radios/radio-settings/radio-settings/additional-radio-settings.md), [monochrome](bw-radios/radio-settings/radio-setup.md)) ([#6684](https://github.com/EdgeTX/edgetx/pull/6684))
* The colors that the status LED shows for error, ready and transmitting can be changed, and its brightness can be set on radios that support it (select radios) ([#7806](https://github.com/EdgeTX/edgetx/pull/7806))
* The USB mode can be set for each model ([color](color-radios/model-settings/model-setup/other.md), [monochrome](bw-radios/model-select/setup.md)) ([#7956](https://github.com/EdgeTX/edgetx/pull/7956))
* **When an input is reversed, its trim is now reversed as well.** Check the trims of models with reversed inputs after updating ([#7943](https://github.com/EdgeTX/edgetx/pull/7943))
* The subtrim, minimum and maximum of an output can use any source, such as a pot, slider or channel, and not only a global variable ([#7861](https://github.com/EdgeTX/edgetx/pull/7861))
* Global variables can be used in calculated telemetry sensors ([#2096](https://github.com/EdgeTX/edgetx/pull/2096))
* Up to 99 telemetry sensors (was previously 75) on radios based on H7 microcontrollers ([#8008](https://github.com/EdgeTX/edgetx/pull/8008))
* New **No Keys** special function, which locks the keys. The key lock option in the radio settings must also be enabled ([color](color-radios/model-settings/special-functions.md), [monochrome](bw-radios/model-select/special-functions.md)) ([#7565](https://github.com/EdgeTX/edgetx/pull/7565))
* Some special functions have longer names: **Instant Trim**, **Set Failsafe**, **Range Check**, **Module Bind** and **Racing Mode** ([#2145](https://github.com/EdgeTX/edgetx/pull/2145))
* You are asked for confirmation before an input or mix line is deleted ([#7111](https://github.com/EdgeTX/edgetx/pull/7111))
* When choosing a source or switch by moving it, trims that are set up as 3-position switches are also detected ([#7024](https://github.com/EdgeTX/edgetx/pull/7024))
* For the backlight, trims now count as controls and not as keys ([#7515](https://github.com/EdgeTX/edgetx/pull/7515))
* Audio played by special functions at startup waits until the Lua scripts have been loaded ([#7526](https://github.com/EdgeTX/edgetx/pull/7526))
* The radio can correct a clock that runs fast or slow. It works out the correction when you set the time by hand twice, at least a day apart ([#7763](https://github.com/EdgeTX/edgetx/pull/7763))
* New **Accl** source for G-force on radios with a motion sensor that reports it ([#8023](https://github.com/EdgeTX/edgetx/pull/8023))
* The options for FrSky ACCESS modules and receivers have moved to Lua tools on the SD card, so the SD card contents need to be updated together with the firmware. The **Power Meter** tool has been removed ([#8114](https://github.com/EdgeTX/edgetx/pull/8114))
* Support for more than one battery sensor over CRSF ([#7571](https://github.com/EdgeTX/edgetx/pull/7571))
* The vertical speed (`VSpd`) is worked out from the altitude of FlySky barometric sensors ([#8036](https://github.com/EdgeTX/edgetx/pull/8036))
* Multi-protocol module: telemetry from Futaba receivers and S.BUS2 sensors ([#8106](https://github.com/EdgeTX/edgetx/pull/8106))
* New radio languages: Arabic ([#8031](https://github.com/EdgeTX/edgetx/pull/8031)) and Slovak ([#6830](https://github.com/EdgeTX/edgetx/pull/6830))
* New Lua functions and options: haptic strength ([#3408](https://github.com/EdgeTX/edgetx/pull/3408)), switch warning positions ([#7081](https://github.com/EdgeTX/edgetx/pull/7081)), storing your own data with the model ([#7562](https://github.com/EdgeTX/edgetx/pull/7562)), touch state ([#7647](https://github.com/EdgeTX/edgetx/pull/7647)), RGB LED layout ([#7864](https://github.com/EdgeTX/edgetx/pull/7864)), charging state ([#8072](https://github.com/EdgeTX/edgetx/pull/8072)), setting and deleting telemetry sensors ([#8105](https://github.com/EdgeTX/edgetx/pull/8105)) and access to any multi-protocol module protocol ([#8103](https://github.com/EdgeTX/edgetx/pull/8103))
* Lua scripts can be run from a serial terminal ([#7578](https://github.com/EdgeTX/edgetx/pull/7578)), and tools that are only available as compiled `.luac` files are listed ([#8025](https://github.com/EdgeTX/edgetx/pull/8025))

### **Color Screen Radios**

* The main menu ([Quick Menu](color-radios/user-interface/#quick-menu)) has been reorganized into **Model Setup**, **Radio Setup**, **UI Setup** and **Tools** ([#5685](https://github.com/EdgeTX/edgetx/pull/5685)):
  * [**Themes**](color-radios/screen-settings/themes.md) has moved from Radio Setup to UI Setup
  * [**Apps**](color-radios/tools/apps.md) and [**Storage**](color-radios/tools/storage.md) have moved from Radio Setup to [Tools](color-radios/tools/), which also has Flight Reset, Channel Monitor, Logical Switch Monitor, Statistics and Debug
  * The icon in the upper left corner of any page opens the Quick Menu, and the **X** in the upper right corner closes the page
* New [Key Shortcuts](color-radios/radio-settings/radio-settings/additional-radio-settings.md#key-shortcuts) settings, to choose what the **\[SYS]**, **\[MDL]** and **\[TELE]** buttons open. The key lock option has moved here ([#6753](https://github.com/EdgeTX/edgetx/pull/6753))
* New [Quick Menu Favorites](color-radios/radio-settings/radio-settings/additional-radio-settings.md#quick-menu-favorites), for quick access to the pages you use most ([#6753](https://github.com/EdgeTX/edgetx/pull/6753)). Lua tools can be used as shortcuts and favorites as well ([#7083](https://github.com/EdgeTX/edgetx/pull/7083))
* The [Outputs widget](color-radios/screen-settings/widgets.md#outputs) can be limited to a range of channels, with the new **Last channel** option ([#7098](https://github.com/EdgeTX/edgetx/pull/7098))
* Long pressing a widget in the top bar opens its settings directly ([#8065](https://github.com/EdgeTX/edgetx/pull/8065))
* A curve that is used but has not been defined is highlighted as a warning ([#8117](https://github.com/EdgeTX/edgetx/pull/8117))
* The [About](color-radios/radio-settings/about.md) page shows the type of microcontroller. On some radios with an early STM32F429, it also warns about USB problems ([#8199](https://github.com/EdgeTX/edgetx/pull/8199))
* The type of [trainer lead](color-radios/radio-settings/hardware.md) can be set (FlySky PL18, PL18EV, PL18U, EL18, NV14, NB4+, PA01 and ST16) ([#7961](https://github.com/EdgeTX/edgetx/pull/7961))
* Voice and motion control, with new sources for models and voice navigation of the menus (HelloRadioSky V16) ([#7501](https://github.com/EdgeTX/edgetx/pull/7501))
* Battery and RF module voltage and current, and a new charging screen (HelloRadioSky V16) ([#7496](https://github.com/EdgeTX/edgetx/pull/7496))
* Support for the optional touch panel modification (FlySky ST16) ([#7334](https://github.com/EdgeTX/edgetx/pull/7334))

### Monochrome Screen Radios

* New [PWM output](bw-radios/radio-settings/) tool, which outputs a channel as a servo signal (RadioMaster MT12) ([#6528](https://github.com/EdgeTX/edgetx/pull/6528))
* The page keys move the cursor when editing names ([#7802](https://github.com/EdgeTX/edgetx/pull/7802))
* FlySky AFHDS3: module type, region, options and sensors (BETAFPV NexRadio 14) ([#8180](https://github.com/EdgeTX/edgetx/pull/8180))
* USB charging can be turned off while the radio is on (BETAFPV NexRadio 14) ([#8057](https://github.com/EdgeTX/edgetx/pull/8057))
