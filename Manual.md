This manual is relevant from Argos_Ultimate_Edition_V2 version 2.7. (2015-02-15)
#Starting Argos
Argos is deployed as a runtime version (.exe) in each of the systems in its latest version. The Argos.exe file is system independent (K1, K5, SPUTnik) but is tailored into each system using the config file. The config file must be located in the same directory as the argos file (more on config file later in the manual). Opening the Argos.exe file automatically starts the VI , configures the input serial ports (according to the config file) and begins the measurement. 

**NOTE**: _It does not automatically log the data in the Hard disk. It must done separately through the **Write to File** button_

The graphs are not automatically displayed. The user selects the required graphs by clicking the corresponding green LEDs (detailed info in the Front Panel section).

### Starting in **Manual** mode
Argos starts by default in the Auto mode, where the hardware configuration such as Serial ports, temperature limit are set from the config file. However, for troubleshooting or other special purposes these settings can be entered manually in the VI by the user by following the below procedure : 
* STOP the VI
* click on "Hardware Settings" tab
* Click the _**SETTINGS - Config file**_ button. It should turn yellow.
* Start the VI.

#Front Panel
The front Panel is in the form of tabs with the following panes:
* Measurement
* Keithley
* Multimeter
* Troubleshoot
* Hardware Settings
* Impressum

##Measurement
This is the most important tab in practice. Most of the process parameters are monitored from this tab. The measurement tab can be visualized as 4 quadrants. 
* Q1: Temperature monitor
* Q2: Temperature Control/Logging
* Q3: System Pressure monitor  
* Q4: Process Pressure monitor (Baratron - High precision; limited range)

![Measurement Tab](https://github.com/argoskrishna/Argos-Subversions-2/blob/master/Documentation/FP_Measurement.PNG)

###Graphs
Most of the graphs in Argos is multiplexed, i.e. more than one process variable can be plotted on the same graph (simultaneously). In order to select which graphs are to be displayed the **Green LEDs** (Indicator + Control) are used. Clicking on it toggles the state ON/OFF. 

![Graph View Buttons](https://github.com/argoskrishna/Argos-Subversions-2/blob/master/Documentation/Radio_btns.PNG)

The nomenclature of graphs is as follows:
* Main   : Pressure in the main chamber
* Ld Lock: Pressure in the Load Lock (only SPUTnik) 
* VVP1   : Pressure behind the Turbopump of main chamber (and Manipulator)
* VVP2   : Pressure behind the Turbopump of Loadlock
* Manip  : Pressure in the manipulator cylinder
* ---
* Heater A  : Temperature of the heater (not sample holder) on side A
* Heater B  : Temperature of the heater (not sample holder) on side B
* Pyrometer : Temperature measured using the Pyrometer (minimum = 250°C)
* ---
* Baratron  : Pressure in the main chamber measured using an MKS Baratron.

###Timing
![Timing](https://github.com/argoskrishna/Argos-Subversions-2/blob/master/Documentation/Timing.PNG)

**Current time** displays the number of seconds lapsed from the start of the VI

The VI is executed in the form of a pseudo-infinite loop, collecting data and plotting graphs in each iteration of the loop. **Loop Time** is the time taken by the VI per iteration of the loop. The typical values are around 0.500 to 1.2 s. Very long loop time (2 s) could be a sign of one of the hardware configured wrongly. (e.g : if PID is connected to COM 4 but in the config file if it is specified as COM 1, Argos repeatedly searches PID in COM 1, leading to large Loop time.) . Long loop time can also result from long running VIs (5+ days). So it is recommended to restart Argos around once a week.

**Write interval** is discussed in the next section.

###Data Logging / Write to File
Argos allows the user to log the data to a file for further data analytics in the future (apart from the Labview in-built data-export option). Logging can be started independent of when the VI was started and also multiple times if needed. (i.e the VI can be started in the beginning of the week and the File-logging can be done explicitly during the film growth or during experiments. During the other times, the system parameters can be monitored from the live graphs). 

![log](https://github.com/argoskrishna/Argos-Subversions-2/blob/master/Documentation/save_data.PNG)

To log the data to a file, type the User ID and Sample ID and then click the **Write** Button. Choose the name and location of the file and hit OK. To stop logging click on the **Write** button again. In order to log the data with longer intervals (e.g To log the data only every 10s in a long temperature process), type the interval in the **write Interval** control. It can be changed even during the logging. "Write interval" controls the minimum amount of time between two log entries.