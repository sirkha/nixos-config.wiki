# Opinionated Boot Flow

1. BCM2711 Boots, reads OTP and loads the second stage loader from the EEPROM.
2. Second stage bootloader initializes hardware and reads the EEPROM configuration file.
3. Second stage bootloader steps through the boot modes from the BOOT_ORDER aprameter in the EEPROM config file. Boot order set as:

    * SD CARD
    * NETWORK
    * RESTART

4. Second stage bootloader looks on the SD Card or TFTP server for the appropriate firmware file (start4.elf) and runs it.
5. Start.elf reads config.txt from boot partition and generates a device tree and kernel command line as configured.
6. Start.elf starts the platform firmware (Towboot) on the boot partition.
7. The platform firmware boots as configured or selected by the user, passing the device tree and kernel command line.


# Network boot

Network boot serves as a back-up if the SD CARD boot has failed. Network boot should:

1. Send an alert (via messaging service) that something has gone wrong
2. Attempt to repair the SD CARD platform firmware installation.
3. If the repair was successful, reboot, otherwise boot an equivalent platform firmware image from the network.