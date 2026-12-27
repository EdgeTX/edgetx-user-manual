# Set-up wireless trainer with a Multi -protocol module

#### Prerequisites

In order to setup a wireless trainer connection with the Multi-protocolm Module, you will need the following:

* A student radio with a FrSky D16 capable TX module
* An instructor radio with:
  * A Multi-protocol module to serve as the RX
  * An additional TX module to use to communicate with the model (protocol does not matter, but must match the protocol use by the RX on the model)

#### Setup

Ensure that the model is bound to the desired TX module and operational on the instructor radio.

On the Instructor radio, configure the **Trainer** section of **Radio Setup**. See [Trainer](../color-radios/radio-settings/trainer.md) section for more information on how to set this page up.

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer_color_v3.png" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer_bw_v3.png" alt=""><figcaption></figcaption></figure></div>

On the Instructor radio, configure the **Trainer** section of **Model Settings**. For the **Mode**, select **Master/Multi**

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer-mode_color_v3.png" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer-mode_bw_v3.png" alt=""><figcaption></figcaption></figure></div>

On the Instructor radio, configure the special function _**Trainer**_. Designate a switch to activate the mode and make sure the function is enabled.

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_special-function_color_v3.png" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_special-function_bw_v3.png" alt=""><figcaption></figcaption></figure></div>

**Instructor radio:** Configure the **Internal RF** and **External RF** sections in **Model Settings**. The multi-protocol module receives the signal from the Student radio, so set it as follows:

* **Mode**: _**MULTI**_, _**FrSkyRX**_
* **RF Protocol** (**Subtype** on B\&W radios): _**Multi**_
* **Receiver**: a receiver number. Both the Instructor and Student radios need to use this same receiver number.

The other TX module should be configured to communicate with the model.

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_internal-rf_frskyrx_color_v3.png" alt="" width="360"><figcaption><p>Instructor radio (color)</p></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_external-rf_frskyrx_bw_v3.png" alt=""><figcaption><p>Instructor radio (B&#x26;W)</p></figcaption></figure></div>

**Student radio:** Configure either the **Internal RF** or **External RF** (whichever module will be used) to transmit to the Instructor radio using the FrSky D16 protocol. If the Student radio uses a multi-protocol module, set it as follows:

* **Mode**: _**MULTI**_, _**FrSky X**_
* **RF Protocol** (**Subtype** on B\&W radios): _**CH\_16**_. This is the FrSky D16 protocol with 16 channels. For the EU-LBT version, select _**EU\_16**_.
* **Receiver**: the same receiver number as on the Instructor radio.

If the Student radio uses a FrSky module instead, select _**D16**_ and the same receiver number.

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_internal-rf_frskyx_color_v3.png" alt="" width="360"><figcaption><p>Student radio (color)</p></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_external-rf_frskyx_bw_v3.png" alt=""><figcaption><p>Student radio (B&#x26;W)</p></figcaption></figure></div>

**Bind the two radios:** On the Instructor radio, select **Bind** (**\[Bnd]** on B\&W radios) next to the receiver number of the multi-protocol module, which acts as the receiver. Then select **Bind** (**\[Bnd]**) next to the receiver number on the Student radio. The Instructor radio's module detects which FrSky protocol the Student radio uses while binding.

On the Student radio, no configuration of the **Trainer** section in the **Model Settings** or **Radio Setup** is necessary, leave the **Mode** option in the **Trainer** section of **Model Settings** configured to **Off**.

<div><figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer-off_color_v3.png" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/howto_wireless-trainer_trainer-off_bw_v3.png" alt=""><figcaption></figcaption></figure></div>

**Trainer mode is now configured.**

You can test this by watching the channel monitor on the Instructor radio, activating trainer mode via the configured switch and moving the sticks on the student radio. If configured correctly, you should see the stick movements from the student radio on the channel monitor on the Instructor radio.
