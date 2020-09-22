# TODO

* Measure the power consumption.
* Figure out why signal from Oslo island ferries cannot be received.
* Move shell to its own CDC-ACM device, provide pure NMEA data on the first device.

# Ideas for a future versions

* Add some LEDs, this could be used to show heartbeat, for easier indication of link activity.
* Add an LNA and a bandpass filter ([this one](https://github.com/peterantypas/ais_transponder) uses BGA2869).
* Use 30 MHz crystal, this is standard for the receiver.
* Perhaps find a receiver that does not require Windows to configure.
* Use USB ESD protection chip in SOT-23 package so it is not such a pain to solder.
* Calculate the matching network for 162 MHz, combine it with the splitter.
* Use 14-pin connector for debugging, compatible with STLINK-V3. Check if a crystal is needed to use UART, maybe add an MCU crystal anyway.

# More ideas

* Add BLE support, figure out if the available bandwidth is enough for AIS. Maybe use nRF52840 after figuring out how one can solder it. Otherwise consider '833/QFN40.


