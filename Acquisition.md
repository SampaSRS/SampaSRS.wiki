Here you can find details regarding the system setup.

## Configuring the acquisition 

Two different files are used to configure the acquisition:

- AcqConfig.conf

Inside this file global directories and configuration files are defined, such as the location to save data, detector map, fec address and others.

- config.txt

The file _config.txt_ contains the different I2C commands to configure each SAMPA. An example is provided but different applications will have different configuration files. The list of commands and registers can be found below and at `include/sampasrs/slow_control.hpp`.

### List of commands 

The list of commands available until now can be found below. This commands can be added to a _config.txt_ file. Several commands require arguments to work.

* `start/stop` (start or stop the data transmission by SAMPA)
* `reset_fec` (reset the Front-End Card)
* `reset_sampas`(default reset for the chips - clear all configs and set the same initial timestamp)
* `reset_sampasHigh` (reset with different logic level - used just for tests)
* `trigger_1hz` (1 Hz internal trigger)
* `trigger_2.5khz` (2.5 kHz internal trigger)
* `trigger_external` (External trigger provided by the FEC - uses SRS NIM signal)
* `trigger_freq arg:freq` (Constant trigger with at selected freq)
* `word_length arg:samples` (Number of samples sent by each channel after a trigger)
* `zero_suppression arg:threshold` (Broadcast the same zero suppression threshold for all channels)
* `set_zero_suppression arg:sampa channel threshold` (Set the zero suppression threshold for each channel)
* `pedestal_subtraction arg:sampa channel threshold` (Set the zero suppression offset for each channels)
* `set_all_sampas` (Generic broadcast command)
* `pretrigger arg:samples` (Number of pre-samples - latency, max 192)
* `reduce_links arg:17` (17 Reduces the numbers of output links for operation with multiple hybrids - Works with hybrid V3)

The SAMPA still has a large list of registers not yet implemented in the software, but they can be accessed using the same logic via I2C. To consult this list, refer to the specific chip manual.



## Running the acquisition

To start an acquisition first configure the system using `sampa_control`. 

    ./sampa_control config.txt

Open another terminal and execute `sampa_gui` to acquire data. You can choose to save the file or not. 

    sudo ./sampa_gui

Start the acquisition in the `sampa_control` terminal using the command `start` 

## Hardware configuration:

### Hybrid
If you are looking at the hybrid board with the SW1 switch facing up, you will see the following configuration (POL is the first switch close to the SW1 footprint):


|POL | CTS | CG0 | CG1 | clkcfg[0] | clkcfg[1] | clkcfg[4] | HADD2 | HADD3|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|

| Polatiry  | POL |
| ------------- | ------------- |
| Positive  | low  |
| Negative  | high  |

| Gain  | Shaping time | CTS | CG0 | CG1 |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 30 mV/fC  | 160 ns  | low | high | high |
| 20 mV/fC  | 160 ns  | low | low | high |
| 4 mV/fC  | 300 ns  | high | low | low |

| clkSO (MHz)  | ADC sampling (MHz) | clk_config[0] | clk_config[1] | clk_config[4] |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 320  | 20  | high | high | low |
| 320  | 10  | high | high | high |
| 320  | 05  | high | low | high |
| 160  | 20  | low | high | low |
| 160  | 10  | low | high | high |
| 160  | 05  | high | low | low |
| 080  | 10  | low | low | high |
| 080  | 05  | low | low | low |

| HADD_2 | HADD_3 | SAMPAs |
| ------------- | ------------- | ------------- |
| low | low | [0-3]  |
| high | low | [4-7]  |
| low | high | [8-11]  |
| high | high | [12-15]  |

Transmission line - Emphasis
Depending on the length of the transmission line of the differential signal pairs some modifications may be made to the hybrids to achieve communication (modifications should be made at your own risk). Resistors R185 and R186 (numbers for hybrid V3 - both 0Ω) adjust the emphasis of the multiplexer.








