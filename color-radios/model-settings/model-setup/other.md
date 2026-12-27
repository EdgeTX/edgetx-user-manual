# Other

<figure><img src="../../../.gitbook/assets/color_model-settings_other.png" alt=""><figcaption><p>Other settings</p></figcaption></figure>

### ADC Filter

Enables/disables the ADC filter for this model. The _**global**_ option will take the value designated in the radio settings, which is on by default.<br>

{% hint style="info" %}
The ADC filter is a filter for the proportional channels (sticks, pots, sliders), smoothing out smaller fast movements that occur due to noise in the system electronics. Normally, this filter **should be disabled** for models with flight controllers.
{% endhint %}

### USB Mode

Sets what happens when a USB cable is plugged into the USB data port while this model is active. Options are: **Global**, **Ask**, **Joystick**, **Storage**, and **Serial**. **Global** is the default and uses the **USB Mode** set in [Radio Settings](../../radio-settings/radio-settings/). Any other option takes priority over the radio setting, for example to always use **Joystick** with a simulator model.

### **Beep when centered**

Allows you to turn on / off the center beep function for the individual sticks, pots, and sliders by selecting them (yellow).
