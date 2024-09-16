Here you can find details regarding the system setup.

## Configuring the acquisition 

Two different files are used to configure the acquisition:

- AcqConfig.conf

Inside this file global directories and configuration files are defined, such as the location to save data, detector map, fec address and others.

- config.txt

The file _config.txt_ contains the different I2C commands to configure each SAMPA. An example is provided but different applications will have different configuration files. The list of commands and addresses can also be found below and at `include/sampasrs/slow_control.hpp`.

### List of commands 

The list of commands available until now can be found below. This commands can be added to a _config.txt_ file.

* start
* stop
* reset_fec
* reset_sampas
* reset_sampasHigh
* trigger_1hz
* trigger_2.5khz
* trigger_external
* trigger_freq
* word_length
* zero_suppression
* set_zero_suppression
* pedestal_subtraction
* set_all_sampas
* pretrigger

The SAMPA still has a large list of registers not yet implemented in the software, but they can be accessed using the same logic via I2C. To consult this list, refer to the specific chip manual.


## Running the acquisition

To start an acquisition first configure the system using `sampa_control`. 

    ./sampa_control config.txt

Open another terminal and execute `sampa_gui` to acquire data. You can choose to save the file or not. 

    sudo ./sampa_gui

Start the acquisition in the `sampa_control` terminal using the command `start` 



