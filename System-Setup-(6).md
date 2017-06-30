# System Setup
1. Start the INCC program, select View and click on Maintain to get into the Maintenance Menu.
2. Select Maintain | Material Type Add/Delete, and prepare a list of material types to match your items. You can change this list at any time.
3. Select Maintain | Calibration | Analysis Methods, and check the analysis methods you want to use for each material type. You can change the selections at any later time.
4. Select Maintain | Background Setup, and set all background rates to zero.
5. Select Maintain | Normalization Setup, select the type of normalization and set the normalization constant to one and the error to zero. Enter the reference 252Cf doubles rate or the reference AmLi singles rate and its measurement date. Check the box if you are using an add-a-source 252Cf source as the reference source, and enter the measurement position. If you do not know these values yet, enter arbitrary values temporarily. You cannot do a normalization test until these values are known and entered here.
6. Select Setup | Measurement Parameters.
a. Select the type of shift register electronics used by your system and the serial port to which the shift register is connected.
b. Enter the predelay, gate length, and high voltage. Some of these may be manual settings (outside the program), depending on the type of shift register electronics used.
c. Enter the detector die-away time and the deadtime coefficients A and B.
d. If any of your planned measurements involve multiplicity analysis, enter the efficiency, multiplicity deadtime, and the doubles and triples gate fractions.
7. Select Maintain | QC and Test Parameters. Set the entries to their default values: (from top to bottom) 1000, 0.1, 4, 3, 100, 10, box checked, 3, 1, 1, 99 and 1.
8. Select Maintain | Archive, and make sure that your database and data sets will be saved as long as you need them.
9. If you are using an add-a-source system, select Maintain | Add-a-source Setup, and enter the add-a-source parameters for either the CompuMotor or PLC.
10. You will need a set of calibration parameters for each analysis method for each material type that you will verify. If you already have these values, select Maintain | Calibration and select an analysis method and enter your parameters for each material type. Repeat for all other analysis methods you will use. If you do not have these values yet, you can not verify until you get the calibration parameters.