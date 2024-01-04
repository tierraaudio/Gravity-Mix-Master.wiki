# What is Gravity Mix & Master firmware?
Firmware is a type of software that provides low-level instructions for the Gravity Mix & Master digital hardware. It is stored in the device's memory and is responsible for controlling operations such as knob and potentiometer readout, LED illumination, display control, reading of the various environmental sensors, management of the power supply systems, real-time analysis of the device's audio for vumeter generation, and management of wired (Ethernet, USB) and wireless (WiFi, Bluetooth) communications, as well as security, and calibration and monitoring of various audio parameters.

At no time does the firmware perform digital processing of the analog audio signal to manipulate in any way the compression and expansion operations of Gravity Mix & Master. In other words, it is a 100% analog audio path.

Our firmware is developed in a programming language called C/C++, and has been developed by [TIERRA Audio](https://tierra.audio) together with [Singular Things](https://singularthings.io) for more than 3 years.

## Open API
Although the source code of our firmware is private, we are developing a free programming API based on open standards so that anyone can extend and adapt the functionality of Gravity Mix & Master based on their particular needs.

Its full specification of this API will be released during the first half of 2024.

## Version release policy
In order to maintain a robust firmware after each update, we work with short iterations of between 2-3 weeks in which we develop a bounded set of improvements over the existing version, in addition to fixing possible reported dysfunctions.

Although we have great ideas in our pipeline, we select very carefully what will be the next features to be developed based on the following criteria:

1. **Stability**: we prioritize any bugfix or improvement that makes the firmware "a more stable place to live in". No functionality will be released that has not been previously validated by our private community of professional users and influencers.

2. **Productivity**: we prioritize those features that have a real tangible impact on the music production processes of Gravity Mix & Master users, favoring their productivity through automation and an optimized user experience.

3. **Communications**: being able to connect to Gravity Mix & Master through multiple technologies in parallel is brutal, but we will always prioritize the completeness and stability of the functionalities so that we will not work on a new connectivity until the previous one is fully stable, following the order "Ethernet --> WiFi --> USB --> Bluetooth".

4. **Fireworks**: we love them, but they will always be at the bottom of any prioritized list of improvements.

# Releases

## Version 1 (January 2024)

### Basic functionality
* Operation Modes available (Stereo, Dual Mono, Mid/Side, Serial Mono, and Parallel Mono) from front panel.
* Channel selection from front panel.
* Channel linking in 'Absolute' mode from front panel.
* Full 'Threshold' control from front panel.
* Multi-resolution for 'Threshold' parameter.
* Full 'Attack' control from front panel.
* Full 'Release' control from front panel.
* Full 'Ratio' control from front panel.
* 'Compressor/Expander' mode selection from front panel.
* Full 'Expander Ratio' control from front panel.
* Full 'Knee' control from front panel.
* Full 'Make-Up' control from front panel.
* Multi-resolution for 'Make-Up' parameter.
* Full 'Blend' control from front panel.
* Multi-resolution for 'Blend' parameter.
* 'Bypass' current channel from front panel.
* 'Solo' current channel from front panel.
* 'Fast Presets' (None/A/B/C) selection from front panel for each Operation Mode + Channel.
* Quick automatic storage of 'Fast Presets'.
* Side-Chain Filters screen accesible from front panel.
* SC source selection: LINE IN | EXTERNAL.
* SC filters bypass through long press from front button.
* HPF: On/Off/Frequency.
* LPF: On/Off/Frequency.
* Notch: On/Off/Frequency + Q + Gain.
* Gain reduction VU meter.
* Input VU meter.
* Output VU meter.
* External SC VU meter.
* 'Clear peak' from front panel (VU meter).
* RGB status LED.
* Menu configuration for VU meter parameters (mode, retention time, etc).
* Real-time clock (synced over Internet).
* Switch On/Off device (main control long press).

### Communications
* Ethernet connectivity (DHCP).
* Firmware updates over Internet (Ethernet).
* Automatic network discovering service (mDNS over Ethernet).
* First version of the protocol for DAW plugin remote control and recall.

### Smart Ambience
* Real-time monitoring of audio board power rail voltages.
* Automatic brightness of front panel according to ambient light.
* Real-time audio board temperature monitoring (L+R channels).
* Self-heating of the audio board based on goal temperature.
* Real-time CPU board temperature monitoring.
* Real-time device board humidity and pressure monitoring.
* Status of the frequency response at each start-up.

# Upcoming features planned
* Channel linking in 'Relative' and 'Elastic' modes.
* Quick Copy/Save/Load/Reset of 'Fast Presets' from front panel.
* WiFi connectivity (DHCP).
* Automatic network discovering service (mDNS over WiFi).
* Automations programmed through the DAW plugin.
* Firmware updates over Internet (WiFi).
* Factory Presets by genres, producers, instruments, mixing, mastering, etc.
* Custom Presets with name.

## Other planned features
* Ethernet connectivity (Static IP).
* WiFi connectivity (Static IP).
* USB connectivity.
* Community Presets.
* Stage templates.
* Bluetooth connectivity.