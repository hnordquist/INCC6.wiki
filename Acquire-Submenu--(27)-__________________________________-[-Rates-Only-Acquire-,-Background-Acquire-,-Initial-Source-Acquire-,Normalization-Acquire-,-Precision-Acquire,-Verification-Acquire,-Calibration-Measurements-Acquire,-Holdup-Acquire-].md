# Acquire Submenu
In maintenance mode Acquire contains all measurement data acquisition methods. In Inspection mode only rates only, background, normalization, verification and holdup are available.
The data acquisition methods are rates only, background, initial source, normalization, precision, verification, calibration and holdup. Each of these data acquisition methods has at least one setup dialog box that you must fill in to acquire data. The following data entry elements are common to all data acquisition methods:

Comment

Count time

Option to acquire using number of cycles or measurement precision

Number of cycles

Precision, minimum and maximum number of cycles for measurement precision acquisition

Data source

QC tests

Print results

Display results options

Ending comment option

Comments are optional.

A measurement consists of the number of good cycles requested, for example, 10 cycles of 100 seconds each or the number of cycles needed to achieve the requested precision.
The data source can be shift register, database, disk file or manual entry. For background, normalization and verification measurements only, the data source can be ‘review disk file’, indicating that the data came from either the Shift Register Review or Radiation Review program:

    "Shift register" is the normal data acquisition mode from shift register electronics.

    "Database" refers to the database of previously acquired measurement data.

    "Disk file" refers to specially formatted disk files that allow arbitrary measurement data sets to be analyzed.

    “Manual entry” allows the user to type in a count time, measurement date and up to 200 sets of
    totals (singles), reals plus accidentals and accidentals.

    "Review disk file" refers to measurement data files that have been exported from the 
    Shift Register Review or Radiation Review program in NCC format.

If you select "Database" as the data source, you will get an inverse chronological list (most recent first) of previous measurements of the same data acquisition method. When you select one of the previous measurements, the raw measurement data for that measurement are read from the database and are processed as though they came from the shift register. All of the parameters that are used to process the data are the current parameters in the database. This allows you, for example, to reanalyze old measurement data with different background, deadtime, calibration coefficients, etc. Measurements can only be reanalyzed one at a time.

Disk files are primarily intended for software diagnostics, but can also be used to import measurement data that were acquired without the use of this program. You can find the required format for these disk files in “Test data file format”. If you select "Disk file" as the data source, you will be asked to enter or select the filename for the file that contains your data. Each measurement must be in a separate file.
Manual entry is primarily intended for software diagnostics, but can also be used to import measurement data that were acquired without the use of this program.

You can acquire data with or without the quality control tests on. You should have the quality control tests on unless there is a special need to turn them off. The quality control tests that you can turn off are the accidentals/singles test and the outlier test. These are explained in “QC and Test parameters”. If the box labeled "QC tests" is checked, the quality control tests are turned on.

If the box labeled "Print results" is checked, the results will be printed at the end of each measurement. While a results text window is displayed, you can print it by clicking in the upper left corner of the window and then selecting “Print” from the drop down menu. If you do not print the results at the end of each measurement, you can print them later by selecting Report.

Check the ending comment box if you want to be able to add a description of the measurement when it has completed.
You can select the detail to display and print by checking boxes for the desired options under Setup | Facility/Inspection.

When the doubles rate is obtained from the calculated accidentals coincidence rate, the doubles rate for a complete measurement is calculated as the average of the doubles rates for the individual cycles and differs slightly from the doubles rate calculated from the summed raw data; this method was chosen because the calculation assumes that the singles rate is constant during the data collection, and this is more likely to be true for each cycle than for the entire measurement.