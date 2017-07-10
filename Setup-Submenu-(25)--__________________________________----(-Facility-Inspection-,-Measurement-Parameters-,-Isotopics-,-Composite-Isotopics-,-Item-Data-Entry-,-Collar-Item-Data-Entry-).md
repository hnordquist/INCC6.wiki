# Setup Submenu
Contains options for setting up facility and general inspection parameters, measurement (detector) parameters, isotopics, composite isotopics, item data and collar item data. Isotopics, composite isotopics, item data and collar item data can be entered while acquiring measurement data from the shift register.
# Facility/Inspection
Setup | Facility/Inspection provides a dialog box for selecting the facility, material balance area and detector id. When the detector id is selected the detector type and electronics id will also be selected, but may be changed here if necessary. The inspection number and inspector name are also entered here. There is a button that will allow you to change the system date, time and time zone.
The amount of information included in results displays and printouts is controlled here by a series of check boxes. Listed below are the choices and their default values. Selected values remain in effect until specifically changed here or in one of the report dialog boxes.
Detector parameters On
Calibration parameters On
Isotopics On
# Measurement Parameters

To use this feature, select Setup | Measurement Parameters. You must select the shift register type that matches the electronics used in your system. The choices are MSR4 or 2150, JSR-11, JSR-12, PSR or ISR, DGSR and AMSR. MSR4 refers to the Los Alamos multiplicity shift register nuclear instrument module and the commercial version of the circuit, the Canberra model 2150. The JSR-11 and JSR-12 are Canberra coincidence electronics packages that do not have multiplicity electronics. The PSR is the Los Alamos and Aquila portable shift register that has multiplicity electronics. The DGSR is the Los Alamos portable shift register that utilizes two gates to decrease the statistical error, thereby reducing the count time required to achieve the same precision with a single gate. The AMSR is the Los Alamos advanced multiplicity shift register.

Depending on which shift register type you select, in Inspection mode some of the parameters will be grayed out in this dialog box to indicate that they cannot be set from the computer by the shift register type selected. The parameters are not grayed out in Maintenance mode so that you can enter the correct values for display.
The serial port that connects the computer to the coincidence electronics can vary from system to system. You must select the port that matches the configuration of your system. The choices are COM Port 1 through COM Port 10. In simple systems the shift register port is usually COM Port 1.

The predelay can be set from 0 to 1023.75 microseconds in 0.25 microsecond steps. The usual predelay is 4.5 microseconds for conventional coincidence counting and 3 microseconds for multiplicity counting.
The gate length can be set from 0.25 to 1024 microseconds in 0.25 microsecond steps. The most common gate length is 64 microseconds for conventional coincidence counting and 32 microseconds for multiplicity counting. The second gate length applies only to the DGSR, and functions the same as the first gate length.

The most common high voltage is 1680 volts. A recommended value should be given in the detector manual or indicated with a label at the high voltage connector of the detector.
The die-away time depends on the detector design and is typically 40 to 70 microseconds. The detector manual usually gives the value. If you cannot determine the die-away time, use 50 microseconds.
The singles rates are corrected with a deadtime, where S is the measured singles rate, and A is the deadtime coefficient. The doubles rates are corrected with a deadtime, where D is the measured doubles rate, and B is the deadtime coefficient. See the detector manual for values of A and B. Deadtime coefficient A is given in units of microseconds and B is given in units of microseconds squared.
The neutron detection efficiency is typically 0.15 to 0.60. See the detector manual for the value or measure it using a calibrated 252Cf source.

The multiplicity deadtime is used to correct the triples counting rate. The value is typically 30 to 200 nanoseconds. See the detector manual for the deadtime value.

The deadtime coefficients A and B are used to correct the singles and doubles rates. For a six-channel Amptek system, A is typically 0.6 to 0.8 μs and B is typically 0.20 to 0.26 (μs)^2. See the detector manual for the deadtime values.
The deadtime coefficient C is used for an additional deadtime correction factor for the triples rate. The value for C is typically 0 to 1 * 10^-32 seconds. Get the value for C from the detector manual, if specified. Otherwise, set C = 0.

The doubles gate fraction accounts for the effect of the finite length of the coincidence gate on the doubles rate. The doubles gate fraction is typically about 0.4. Get the value from the detector manual.
The triples gate fraction accounts for the effect of the finite length of the coincidence gate on the triples rate. The triples gate fraction is approximately the square of the doubles gate fraction. Get the value from the detector manual.
The efficiency, multiplicity deadtime, doubles gate fraction, and triples gate fraction are used only for multiplicity analysis and can be ignored for conventional coincidence counting.

# Isotopics
To use this feature, select Setup | Isotopics. The plutonium isotopic composition of the verification item can either be entered from the keyboard or read in from a disk file by using the "Read isotopics from file” button. Enter the 241Am content as the weight percent of the total plutonium. Enter isotopics errors as the weight percent of the total plutonium. The normal form for displaying isotopics is the mass of Pu = 100% and the mass of 241Am is a
percentage of total Pu mass. However, there is a radio button to allow entering isotopics as the mass of Pu + 241Am = 100%. This option is only for isotopics entry from the dialog box. Isotopics displays in reports and entry from disk files is always in the form Pu = 100% and the mass of 241Am as a percentage of total Pu mass.
If you use a disk file for the plutonium isotopic composition, the file must first contain the isotopics id, then the isotopics source code, and then the isotopic data in the same order as shown in the dialog box, with the errors at the end. The dates must be in the format chosen for your windows system. You can change the date format through the control panel by clicking on the “Regional settings” icon. The disk file must be a text (ASCII) file, with the data elements separated by commas. If the isotopics id contains spaces, it must be enclosed in double quotes. For a complete description of the isotopics file format, see "Isotopics data file format".
The possible isotopics source codes are:

OD Operator declared

IA Inspector analyzed

IM Inspector measured

OA Operator analyzed

OC Operator calculated

OE Operator estimated

OS Other source

CO Composite

If the isotopics source code is CO, all the isotopic composition values and dates will be grayed out because composite isotopics can only be changed by selecting Setup | Composite Isotopics. Selecting the "Add isotopics data set" button, and then typing in the isotopics id in the dialog box that will appear will allow you to enter a new set of isotopics even if the previously displayed isotopics were grayed out because the isotopics source code was CO.
Multiple isotopic data sets may be stored in the database simultaneously, and a particular set may be selected by its isotopics id. The selected isotopics data set will be used by all verifications until another one is selected. An isotopics data set may be written to a disk file by selecting the "Write isotopics to file" button, and then selecting the disk drive, path and file name from the standard Windows Save As dialog box that will appear. A new isotopics data set may be created by typing in the desired isotopics values, then selecting the "Add isotopics data set" button, and then typing in the isotopics id in the dialog box that will appear. The isotopics values for an already existing isotopics data set may be changed by selecting the desired isotopics id, typing in the new values, and then selecting the "Save isotopics data set" button. The isotopics id for an existing isotopics data set may be changed by selecting the desired isotopics id, selecting the "Edit isotopics id" button, and then typing in the new isotopics id in the dialog box that will appear. An isotopics data set may be deleted from the database by selecting the desired isotopics id and then selecting the "Delete isotopics data set" button. This will be necessary when the maximum of 1000 isotopics data sets is reached.

# Composite Isotopics
To use this feature, select Setup | Composite Isotopics. The composite plutonium isotopic composition, consisting of up to 20 sets of isotopics, for the verification item can either be entered from the keyboard or read in from a disk file. Enter the 241Am content as weight percent of plutonium. When you have all the isotopic compositions entered correctly, select the "Calculate and Store Isotopics" button. This will cause the composite isotopics, weighted by mass, to be calculated and stored in the isotopics database using the composite isotopics id. Only isotopic compositions with a mass greater than zero will be included in the composite isotopics calculation. The composite isotopic composition is weighted by mass. If you forget to select the "Calculate and Store Isotopics" button, you will be reminded when you select OK to exit the composite isotopics dialog box.

If you use a disk file for the composite plutonium isotopic composition, the file must contain first the composite isotopics id, then the mass in grams Pu, and then the isotopic data in the same order as shown in the dialog box, with the errors at the end. Repeat the mass, isotopic data and errors for each set that makes up the isotopic composition. The dates must be in the format chosen for your windows system. You can change the date format through the control panel by clicking on the “Regional settings” icon. The disk file must be a text (ASCII) file, with the data elements separated by commas. If the composite isotopics id contains spaces, it must be enclosed in double quotes. For a complete description of the composite isotopics file format, see "Composite isotopics data file format".

Multiple composite isotopic data sets may be stored in the database simultaneously, and a particular one may be selected by its composite isotopics id. A composite isotopics data set may be written to a disk file by selecting the "Write composite isotopics to file" button, and then selecting the disk drive, path and file name from the standard Windows Save As dialog box that will appear. A new composite isotopics data set may be created by typing in the desired composite isotopics values, then selecting the "Add composite isotopics data set" button, and then typing in the composite isotopics id in the dialog box that will appear. The composite isotopics values for an already existing composite isotopics data set may be changed by selecting the desired composite isotopics id, typing in the new values, and then selecting the "Save composite isotopics data set" button. The composite isotopics id for an existing composite isotopics data set may be changed by selecting the desired composite isotopics id, selecting the "Edit composite isotopics id" button, and then typing in the new composite isotopics id in the dialog box that will appear. A composite isotopics data set may be deleted from the database by selecting the desired composite isotopics id and then selecting the "Delete composite isotopics data set" button. This will be necessary when the maximum of 1000 composite isotopics data sets is reached.
# Item Data Entry

To use this feature, select Setup | Item Data Entry. You can enter item ids to be measured, along with their material balance area, material type, isotopics, stratum id, inventory change code, I/O code, declared mass, heavy metal declared uranium mass and heavy metal declared length. You can only select a material type, isotopics id and stratum id from a drop down list. Therefore, you must have already entered the desired material types from the Material Type Add/Delete dialog box, the desired isotopics from the Isotopics dialog box and the desired stratum ids from Stratum id Add/Delete dialog box. You may also enter item from a disk file through the File | Get External Data | Item Relevant Data File option.
The possible values for the Inventory change code are:

Blank field-  PIV or IIV

RD- Received during interim (domestic)

RF- Received during interim (foreign)

RN- Received during interim

SD- Shipped/measured during interim inspection (domestic)

SF- Shipped/measured during interim inspection (foreign)

SN- Shipped/measured during interim inspection

The possible values for the I/O code are:

Blank field- PIV

X- IIV

I- Received during interim

A- Received/measured during PIV and before PIV date

C- Received/measured during PIV and after PIV date

O- Shipped/measured during interim inspection

B- Shipped/measured during PIV and before PIV date

D- Shipped/measured during PIV and after PIV date

F- Flow measurement

T- Test measurement

Z- Other

# Collar Item Data Entry

To use this feature, select Setup | Collar Item Data Entry. You can enter collar item ids to be measured, along with their rod length, rod length error, total 235U, total 235U error, total 238U, total 238U error, total number of rods, total number of poison rods, poison percent, poison percent error and poison rod type. You can only select a poison rod type. Therefore, you must have already entered the desired poison rod type from Poison Rod Type Add/Delete. For each collar item you must also have used Item Data Entry to create a corresponding entry.