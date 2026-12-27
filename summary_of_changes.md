---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/2n2y0XsJcrhXt3asceP0/summary_of_changes
---

# Summary of changes since v2.11

Below is a summary of changes that affect the user interface and/or how EdgeTX functions. It does not cover all bug fixes. For a _**complete**_ list of changes (including bug fixes), please read the release notes.

#### Generally

* New hardware support:
  * HelloRadioSky V14 LCD variant ([#7477](https://github.com/EdgeTX/edgetx/pull/7477)) and V15 ([#7868](https://github.com/EdgeTX/edgetx/pull/7868))
  * iFlight Commando 14 ([#7493](https://github.com/EdgeTX/edgetx/pull/7493))
  * Jumper T15 Pro ([#6592](https://github.com/EdgeTX/edgetx/pull/6592)), T15 H7 ([#7849](https://github.com/EdgeTX/edgetx/pull/7849)), T18 H7 ([#7888](https://github.com/EdgeTX/edgetx/pull/7888)) and T22 ([#7419](https://github.com/EdgeTX/edgetx/pull/7419))
  * RadioMaster TX15 ([#6484](https://github.com/EdgeTX/edgetx/pull/6484)), TX16S MK3 ([#7016](https://github.com/EdgeTX/edgetx/pull/7016)), GX15 ([#7642](https://github.com/EdgeTX/edgetx/pull/7642)) and GX10 ([#8022](https://github.com/EdgeTX/edgetx/pull/8022))
  * SenduWing H17 ([#7765](https://github.com/EdgeTX/edgetx/pull/7765))
* Radios based on STM32F2 microcontrollers are no longer supported, and need to stay on v2.11. These are the BETAFPV LiteRadio 3 Pro, FrSky QX7 (the QX7 ACCESS is still supported), X9D, X9D+ (the X9D+ 2019 is still supported), X9 Lite, X9 Lite S, X-Lite and X-Lite S, Jumper T12, T-Lite and T-Pro (the T-Pro V2 and T-Pro S are still supported), and RadioMaster T8 and TX12 (the TX12 MK2 is still supported) ([#6225](https://github.com/EdgeTX/edgetx/pull/6225))
* Faster startup on radios based on STM32F4 microcontrollers ([#6183](https://github.com/EdgeTX/edgetx/pull/6183))
* Sticks can now be inverted in the hardware settings ([#6394](https://github.com/EdgeTX/edgetx/pull/6394))
* Optional key lock, which locks and unlocks the keys when you hold down two keys together. The keys to hold are shown next to the option in the radio settings (select radios) ([#7561](https://github.com/EdgeTX/edgetx/pull/7561))
* Customizable switches can now also be configured in the radio's hardware settings, and models can use that configuration by setting the switch type to `Global`. More switches can be customized on some radios, such as SA and SD on the RadioMaster GX12 ([#6095](https://github.com/EdgeTX/edgetx/pull/6095))
* Up to 15 global variables (was previously 9) on radios based on H5/H7 microcontrollers ([#6597](https://github.com/EdgeTX/edgetx/pull/6597))
* Serial ports on radios based on H5/H7 microcontrollers can now be used for both inverted and non-inverted SBUS trainer signals ([#7133](https://github.com/EdgeTX/edgetx/pull/7133))
* Multi-protocol module: up to 16 channels for Spektrum/DSM (was previously 12). This also needs up to date module firmware ([#7632](https://github.com/EdgeTX/edgetx/pull/7632))
* Support for Lemon RX DSMP V2 features ([#7469](https://github.com/EdgeTX/edgetx/pull/7469))
* Editing the date and time is easier, as the clock no longer changes the value while you are editing it ([#7767](https://github.com/EdgeTX/edgetx/pull/7767))
* Lua tools can now be kept entirely within their own folder in `/SCRIPTS/TOOLS`, with `main.lua` as the startup script ([#6448](https://github.com/EdgeTX/edgetx/pull/6448))
* New Lua functions to read the stick mode, switch information and CPU load ([#6470](https://github.com/EdgeTX/edgetx/pull/6470), [#6859](https://github.com/EdgeTX/edgetx/pull/6859), [#7822](https://github.com/EdgeTX/edgetx/pull/7822))

### **Color Screen Radios**

* Some menus and pages have been renamed or moved ([#5685](https://github.com/EdgeTX/edgetx/pull/5685)):
  * In the main menu, **Screens Settings** is now called [**UI Setup**](color-radios/screen-settings/)
  * In Radio Settings, the **Tools** tab is now called [**Apps**](color-radios/radio-settings/apps.md), and the **SD Card** tab is now called [**Storage**](color-radios/radio-settings/storage.md)
  * [**Heli Setup**](color-radios/model-settings/model-setup/heli-setup.md) has moved from its own tab to a button on the Model Settings page
* Model notes, when the model has them, are also available as a tab alongside the other model pages ([#6737](https://github.com/EdgeTX/edgetx/pull/6737))
* New GPS model locator app, which shows the last known position of your model as a QR code that you can scan with your phone ([#6431](https://github.com/EdgeTX/edgetx/pull/6431), [#7273](https://github.com/EdgeTX/edgetx/pull/7273), [#7794](https://github.com/EdgeTX/edgetx/pull/7794))
* New mic recorder app on radios with a built-in microphone, for recording your own audio files, with options to trim the start and end ([#7328](https://github.com/EdgeTX/edgetx/pull/7328), [#7704](https://github.com/EdgeTX/edgetx/pull/7704), [#7706](https://github.com/EdgeTX/edgetx/pull/7706))
* Spectrum analyzer now has peak hold ([#6451](https://github.com/EdgeTX/edgetx/pull/6451))
* New 1 x 6 main view layout ([#6660](https://github.com/EdgeTX/edgetx/pull/6660))
* Theme colors for the main menu can be changed ([#6799](https://github.com/EdgeTX/edgetx/pull/6799))
* Color picker has a set of fixed colors to choose from, in addition to the theme colors ([#6182](https://github.com/EdgeTX/edgetx/pull/6182))
* New `LXL` font size, between `XL` and `XXL` ([#7150](https://github.com/EdgeTX/edgetx/pull/7150))
* USB charging can be turned off while the radio is on (RadioMaster TX15, TX16S MK3 and GX15) ([#7564](https://github.com/EdgeTX/edgetx/pull/7564))
* Tilt inputs (`TltX` and `TltY`) can be inverted on radios with a gyro ([#7505](https://github.com/EdgeTX/edgetx/pull/7505))
* Ambient light sensor value is shown on the analogs debug page (RadioMaster TX16S MK3) ([#7030](https://github.com/EdgeTX/edgetx/pull/7030))

### Monochrome Screen Radios

* Added **Model quick select** option, which returns you to the main view after selecting a model ([#6688](https://github.com/EdgeTX/edgetx/pull/6688))
* The same sources can now be selected as on color screen radios. Previously, some were not available in inputs, logical switches and global functions ([#6685](https://github.com/EdgeTX/edgetx/pull/6685))
* When editing the color of a customizable switch, the switch LED shows a preview of the color ([#6716](https://github.com/EdgeTX/edgetx/pull/6716))
