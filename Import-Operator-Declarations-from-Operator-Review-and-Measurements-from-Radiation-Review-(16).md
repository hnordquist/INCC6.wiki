# Import Operator Declarations from Operator Review and Measurements from Radiation Review
INCC can calculate the mass and display results for verification measurement data files, and display results for background and normalization measurement data files imported from Radiation Review. These files were created from measurements made by Shift Register Collect or Multi-Instrument Collect running in unattended mode. These results will remain in the database, and can be reviewed or reanalyzed at any time, just as you would with any other measurement. The results from background and normalization measurements will replace previously existing values in the database and should be used with caution.
The measurement data files created by Radiation Review must reside in the common database directory. The format of these binary files is described in “Radiation Review Measurement Data File format” under the Input Files section of this document.
Each file includes all the cycles for one verification, background or normalization measurement.
Note: All cycles in a verification or normalization measurement must have the same count time. Background measurements may have cycles with different count times because all the cycles will be summed into one cycle.
Import procedure:
1. The INCC import function is initiated by Integrated Review.
2. The operator declaration file created by Operator Review for INCC is read. Isotopic data sets are created for each unique set of isotopics and an entry is made in the item data entry table for each unique item id. Composite isotopics cannot be created from multiple sets of isotopics. This file contains the following parameters:
Material balance area.
Item id
Stratum id
Inventory change code
I/O code
Material type
Declared mass (g)
Isotopics source code
Isotopics id
238Pu %
240Pu %
241Pu %
239Pu %
242Pu %
Pu date (YYYYMMDD)
241Am %
Am date (YYYYMMDD)
238Pu error
239Pu error
240Pu error
241Pu error
242Pu error
241Am error
3. The header for each Radiation Review file in the common database directory with an extension of .NCC is read. The files are sorted chronologically.
4. If no detector id has been created for a measurement, a warning message is displayed, and that measurement is skipped. In other words, you must go into INCC and create the detector before you import any measurements from that detector. This is necessary because there are several detector parameters such as gate length, dead time, efficiency ,etc. and calibration parameters that are needed to calculate mass.
5. Each measurement that passes step 4 is displayed in chronological order, one line per measurement, in a selection screen with the following information:
Detector id Item id Meas. Type Date Time Filename
6. The user selects as many measurements as desired, and they are processed in chronological order. The default is to select all measurements. The last processed background and normalization measurements will be saved in the database and used with subsequent verification measurements.
7. At this point there are two options. If the detector dependent “auto import” box was not checked, as each measurement is processed, the appropriate acquire dialog box is displayed, enabling the user to specify the desired details for that measurement. Steps 7, 8 and 9 only apply if “Auto import” was not checked.
Background measurements
Enter a comment if desired
From a checkbox select to use or not use QC tests
From a checkbox select to print or not print results
From a checkbox select to enter or not enter an ending comment
From a separate dialog box choose whether this is a passive or active measurement
Normalization measurements
Enter a comment if desired
From a checkbox select to use or not use QC tests
From a checkbox select to print or not print results
From a checkbox select to enter or not enter an ending comment
Source id (display only)
Verification measurements
Select Material Balance Area (defaults to current MBA)
Select or enter Item Id (defaults to the one in the file header)
Select Stratum Id (defaults to one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Select Material Type (defaults to the one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Enter declared mass (defaults to the one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Select Inventory Change Code (defaults to the one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Select I/O Code (defaults to the one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Select isotopics or composite isotopics by clicking on the button (defaults to the one corresponding to the item id in the file header if previously set through the Item Data Entry dialog box)
Enter a comment if desired
From a checkbox select to use or not use QC tests
From a checkbox select to print or not print results
From a checkbox select to enter or not enter an ending comment
If the “Auto import” checkbox has been checked, then as each measurement is processed only the dialog box for selecting active or passive is displayed for background measurements, no dialog boxes are displayed for normalization measurements, and if the item data for the item id of the current measurement have been previously entered then no dialog boxes are displayed for verification measurements. The “Auto import” checkbox is accessible in maintenance mode by selecting Maintain | Unattended Measurements Setup.
8. In manual mode a results text window is optionally printed for each selected measurement in the same format as for other measurements. The data source will be “Review disk file”.
9. In manual mode, if ‘Ending comment’ was selected then a dialog box will be displayed with the measurement results and a box for entering the ending comment.
10. If this is a verification measurement then the following data for this measurement will be appended to the file for Integrated Review to reconcile and display:
Pass/Fail status (pass specified as green, fail specified as yellow)
Detector id
Item id
Measurement start time
Measurement start date
Calculated mass (g) from the primary analysis method
Calculated mass error
Declared - assay mass (g)
Declared - assay mass (%)
Isotopics source code
If the analysis method is curium ratio, the following data for this measurement will be appended to the file for Integrated Review to reconcile and display:
Pu Pass/Fail status (pass specified as green, fail specified as yellow)
Total U Pass/Fail status (pass specified as green, fail specified as yellow)
235U Pass/Fail status (pass specified as green, fail specified as yellow)
Detector id
Item id
Measurement start time
Measurement start date
Calculated Pu mass (g)
Calculated Pu mass error
Declared - assay Pu mass (g)
Declared - assay Pu mass (%)
Calculated total U mass (g)
Calculated total U mass error
Declared - assay total U mass (g)
Declared - assay total U mass (%)
Calculated 235U mass (g)
Calculated 235U mass error
Declared - assay 235U mass (g)
Declared - assay 235U mass (%)
11. The import files created by Operator Review and Radiation Review for INCC will be deleted so that these operator declarations and measurements will not get imported again the next time there is an import.
12. When all measurement files have been processed, INCC automatically will exit.