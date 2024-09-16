Here you can find details regarding the system setup.

## Configuring the acquisition 

Two different files are used to configure the acquisition:

- AcqConfig.conf

Inside this file global directories and configuration files are defined, such as the location to save data, detector map, fec address and others.

- config.txt

The file _config.txt_ contains the different I2C commands to configure each SAMPA. An example is provided but different applications will have different configuration files. The complete list of commands and addresses can also be found at `include/sampasrs/slow_control.hpp`.


## Running the acquisition

To start an acquisition first configure the system using `sampa_control`. 

    ./sampa_control config.txt

Open another terminal and execute `sampa_gui` to acquire data. You can choose to save the file or not. 

    sudo ./sampa_gui

Start the acquisition in the `sampa_control` terminal using the command `start` 

* The list of registers available until now in the code can be found [here](./acquisition/sampa_registers)
