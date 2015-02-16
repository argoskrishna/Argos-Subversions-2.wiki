This manual is relevant from Argos_Ultimate_Edition_V2 version 2.7. (2015-02-15)
#Starting Argos
Argos is deployed as a runtime version (.exe) in each of the systems in its latest version. The Argos.exe file is system independent (K1, K5, SPUTnik) but is tailored into each system using the config file. The config file must be located in the same directory as the argos file (more on config file later in the manual). Opening the Argos.exe file automatically starts the VI , configures the input serial ports (according to the config file) and begins the measurement. 

**NOTE**: _It does not automatically log the data in the Hard disk. It must done separately through the **Write to File** button_

The graphs are not automatically displayed. The user selects the required graphs by clicking the corresponding green LEDs (detailed info in the Front Panel section).

### Starting in **Manual** mode
Argos starts by default in the Auto mode, where the hardware configuration such as Serial ports, temperature limit are set from the config file. However, for troubleshooting or other special purposes these settings can be entered manually in the VI by the user by following the below procedure : 
1. STOP the VI
2. click on "Hardware Settings" tab
3. click the _* SETTINGS - Config file*_ button. It should turn yellow.
4. Start the VI.
1. 
The front Panel is in the form of tabs with the following panes:
* Measurement
* Keithley
* Multimeter
* Troubleshoot
* Hardware Settings
* Impressum


