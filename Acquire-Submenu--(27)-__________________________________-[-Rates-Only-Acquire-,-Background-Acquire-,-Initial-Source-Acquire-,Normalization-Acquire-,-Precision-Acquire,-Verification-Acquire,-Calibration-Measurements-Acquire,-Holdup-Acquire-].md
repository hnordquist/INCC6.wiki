# Acquire Submenu
In maintenance mode Acquire contains all measurement data acquisition methods. In Inspection mode only rates only, background, normalization, verification and holdup are available.
The data acquisition methods are rates only, background, initial source, normalization, precision, verification, calibration and holdup. Each of these data acquisition methods has at least one setup dialog box that you must fill in to acquire data. The following data entry elements are common to all data acquisition methods:

Comment

Count time

Option to acquire using number of cycles or measurement precision

Number of cycles

Precision, minimum and maximum number of cycles for measurement precision acquisition

Comments are optional.
A measurement consists of the number of good cycles requested, for example, 10 cycles of 100 seconds each or the number of cycles needed to achieve the requested precision.
The data source can be shift register, database, disk file or manual entry. For background, normalization and verification measurements only, the data source can be ‘review disk file’, indicating that the data came from either the Shift Register Review or Radiation Review program:

# Normalization Acquire
You use the normalization measurement to determine whether the detector efficiency has changed since the initial source measurement. The type of source (AmLi or 252Cf) and the source id are specified under Maintain | Normalization Setup. If 252Cf is the source type, then the precision of the measured singles or doubles rate must be better than the precision limit set in Maintain | Normalization Setup for the result to be accepted. For 252Cf sources the normalization constant is the expected singles or doubles rate divided by the measured singles or doubles rate; for AmLi sources the normalization constant is the square of the ratio of the expected singles rate to the measured singles rate. For AmLi sources, if the normalization constant thus calculated differs from 1 by less than the acceptance limit specified in Maintain | Normalization Setup, then it is set to 1 and its error is set to 0. For 252Cf sources, if the normalization constant thus calculated differs from 1 by less than either of the acceptance limits specified in Maintain | Normalization Setup, then it is set to 1 and its error is set to 0.

To use this feature, select Acquire | Initial Source. Except for UNCL detectors, you use the initial source measurement to obtain the reference count rate and date for normalization measurements. If you use an AmLi source, then the singles rate is the reference rate. If you use a 252Cf source, then either the singles or doubles rate is the reference rate and the precision of the singles or doubles rate must be better than the precision limit specified in Maintain | Normalization Setup for the result to be accepted. After the successful completion of the initial source measurement, the reference rate and date are saved in the database; you can view these values under Maintain | Normalization Setup. For 252Cf sources, the standard deviation of the singles or doubles rate is also saved, because this error might not be negligible. | Composite Isotopics, so you can enter the composite isotopic composition either here or there.

There is an entry labeled "Declared total Pu or 235U mass (g)". If you enter a declared mass for the verification item, the program will compare the assay mass with the declared mass in the results. If you set the declared mass to zero, then the comparison of assay and declared masses is not done.
You will get as many results sets as you have selected analysis methods. For passive verification measurements there is an automatic comparison of different analysis methods when two or more have been selected. The accepted verification result will be the “normal” method unless the result from the “backup” method differs by more than n standard deviations from the normal method, where n is a test parameter that can be set by selecting Maintain | QC and Test Parameters. If the two methods differ by more than the test limit then the backup result is accepted. The accepted result will be highlighted.

If the Curium Ratio analysis method is selected, a second dialog box will appear after the ‘Verification Measurement’ dialog box. This is the Curium Ratio dialog box. The following facility supplied parameters should be entered into their respective cells:

    Monthly batch identification-                                           Monthly batch id
    Input batch identification-                                             Input batch id
    Value of declared total uranium mass in grams (if provided)-            Declared U (g)
    Value of declared 235U mass in grams (if provided)-                     Declared U235 (g)
    Curium-to-plutonium mass ratio-                                         Cm (g) / Pu (g) ratio
    Curium-to-plutonium mass ratio error-                                   Cm/Pu ratio error
    Curium-to-plutonium mass ratio analysis date-                           Cm/Pu ratio date
    Curium-to-uranium mass ratio-                                           Cm (g) / U (g) ratio
    Curium-to-uranium mass ratio error-                                     Cm/U ratio error
    Curium-to-uranium mass ratio analysis date-                             Cm/U ratio date

If the plutonium isotopics are known, an effective half-life for the Pu can be entered (Pu effective half-life (yr)). The default value is the half-life of 240Pu. The effective half-life can be calculated using the following equation:
# Precision Acquire
There are two kinds of measurement control, normalization and precision. To use this feature, select Acquire | Precision. You can use the precision test to verify that the scatter in the doubles rate in a series of cycles is the result of counting statistics only rather than counting statistics plus detector instability or electronic instability. The precision test compares the observed scatter to the theoretical scatter (the sample standard deviation to the theoretical standard deviation) using a chi-square test. The chi-square test value is the square of the ratio of sample to theoretical standard deviations. If the test ratio falls outside these limits, you will get a "Fail" message. Because there is a 1% chance of failing the test with a properly operating system, you should repeat the test if you get a failure. If you get consistent failures, the system needs repair.
Note, however, that the theoretical standard deviation is calculated from an approximate error model. You can force the precision test to fail by using a large number of cycles such that the error of the sample standard deviation is smaller than the error in the statistical error model. A reasonable range for the number of cycles is 15 to 30.
# Verification Acquire
To use this feature, select Acquire | Verification. You can use the verification measurement to get the assay mass and error for an item using one or more analysis methods. Enter the id of your item and select the material type most appropriate for the item. The analysis methods for the material type selected must have already been set up by selecting Maintain | Calibration | Analysis Methods.
Select the "Isotopics" button to enter the isotopic composition of your item. The dialog box is the same as that obtained by selecting Setup | Isotopics, so you can enter the isotopic composition either here or there. Composite isotopics may also be entered by selecting the "Composite isotopics" button. The dialog box is the same as that obtained by selecting Setup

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


# Rates Only Acquire
To use this feature, select Acquire | Rates only. A "Rates only" measurement is a general purpose measurement used simply to get singles, doubles, triples and scaler count rates. You can enter an item id to identify the measurement. The program does nothing with the results except save them in the database. This measurement method corrects the raw data for deadtime and normalization, and subtracts background. These measurements can later be reanalyzed as verification measurements by selecting “Database” as the data source after selecting Acquire | Verification.
# Background Acquire
To use this feature, select Acquire | Background. You can make two kinds of background measurements: passive and active. The passive background is room background only. The active background is room background plus the background from the AmLi interrogating sources in active systems. When you make a passive background measurement, the background singles and error, doubles and error, triples and error, and scaler rates are saved and are subtracted from the measured rates of future measurements. When you make an active background measurement, only the singles and error and scaler rates are saved and subtracted from the singles and scaler rates of future active measurements. Every time you make a background measurement, the previous background rates are replaced with the new background rates. You can also change the background rates manually by selecting Maintain | Background Setup. A background measurement will replace any rates entered manually. Background measurements are corrected for deadtime.
# Initial Source Acquire
To use this feature, select Acquire | Initial Source. Except for UNCL detectors, you use the initial source measurement to obtain the reference count rate and date for normalization measurements. If you use an AmLi source, then the singles rate is the reference rate. If you use a <sup>252</sup>Cf source, then either the singles or doubles rate is the reference rate and the precision of the singles or doubles rate must be better than the precision limit specified in Maintain | Normalization Setup for the result to be accepted. After the successful completion of the initial source measurement, the reference rate and date are saved in the database; you can view these values under Maintain | Normalization Setup. For <sup>252</sup>Cf sources, the standard deviation of the singles or doubles rate is also saved, because this error might not be negligible.