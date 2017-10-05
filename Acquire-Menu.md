# Acquire Submenu
All measurement data acquisition methods are contained in this menu. 

The data acquisition methods are:

*  Rates only
*  Background
*  Initial source
*  Normalization
*  Precision
*  Verification
*  Calibration Measurements
*  Holdup
*  List Mode

Each of these data acquisition methods has at least one setup dialog box that you must fill in to acquire data. The following data entry elements are common to all data acquisition methods:

* Comment
* Count time
* Option to acquire using number of cycles or measurement precision
* Number of cycles

Precision, minimum and maximum number of cycles for measurement precision acquisition

Comments are optional.

A measurement consists of the number of good cycles requested, for example, 10 cycles of 100 seconds each or the number of cycles needed to achieve the requested precision.

The data source can be shift register, list mode device, database, disk file or manual entry. For background, normalization and verification measurements only, the data source can be ‘review disk file’, indicating that the data came from either the Shift Register Review or Radiation Review program. For List Mode acquisition, pulse/pair files may be used as input for any acquisition function.

# ## Normalization Acquire
You use the normalization measurement to determine whether the detector efficiency has changed since the initial source measurement. The type of source (AmLi or 252Cf) and the source id are specified under **Maintain | Normalization Setup**. If 252Cf is the source type, then the precision of the measured singles or doubles rate must be better than the precision limit set in Maintain | Normalization Setup for the result to be accepted. For 252Cf sources the normalization constant is the expected singles or doubles rate divided by the measured singles or doubles rate; for AmLi sources the normalization constant is the square of the ratio of the expected singles rate to the measured singles rate. For AmLi sources, if the normalization constant thus calculated differs from 1 by less than the acceptance limit specified in **Maintain | Normalization Setup**, then it is set to 1 and its error is set to 0. For 252Cf sources, if the normalization constant thus calculated differs from 1 by less than either of the acceptance limits specified in **Maintain | Normalization Setup**, then it is set to 1 and its error is set to 0.

# ## Precision Acquire
There are two kinds of measurement control, normalization and precision. To use this feature, select **Acquire | Precision**. You can use the precision test to verify that the scatter in the doubles rate in a series of cycles is the result of counting statistics only rather than counting statistics plus detector instability or electronic instability. The precision test compares the observed scatter to the theoretical scatter (the sample standard deviation to the theoretical standard deviation) using a chi-square test. The chi-square test value is the square of the ratio of sample to theoretical standard deviations. If the test ratio falls outside these limits, you will get a "Fail" message. Because there is a 1% chance of failing the test with a properly operating system, you should repeat the test if you get a failure. If you get consistent failures, the system needs repair.
Note, however, that the theoretical standard deviation is calculated from an approximate error model. You can force the precision test to fail by using a large number of cycles such that the error of the sample standard deviation is smaller than the error in the statistical error model. A reasonable range for the number of cycles is 15 to 30.

# Verification Acquire
To use this feature, select **Acquire | Verification**. You can use the verification measurement to get the assay mass and error for an item using one or more analysis methods. Enter the id of your item and select the material type most appropriate for the item. The analysis methods for the material type selected must have already been set up by selecting **Maintain | Calibration | Analysis Methods**.
Select the _Isotopics_ button to enter the isotopic composition of your item. The dialog box is the same as that obtained by selecting **Setup | Isotopics**, so you can enter the isotopic composition either here or there. Composite isotopics may also be entered by selecting the _Composite isotopics_ button. The dialog box is the same as that obtained by selecting Setup and the following options are displayed:

* Data source
* QC tests
* Print results
* Display results options
* Ending comment option
* Comments are optional.

A measurement consists of the number of good cycles requested, for example, 10 cycles of 100 seconds each or the number of cycles needed to achieve the requested precision.
The data source can be shift register, list mode device, list mode pulse/pair files, database, disk file or manual entry. For background, normalization and verification measurements only, the data source can be ‘review disk file’, indicating that the data came from either the Shift Register Review or Radiation Review program:

*    **Shift register** is the normal data acquisition mode from shift register electronics.
*    **Database** refers to the database of previously acquired measurement data.
*    **List Mode Device** refers to a PTR-32 device connected to the computer.
*    **Disk file** refers to specially formatted disk files that allow arbitrary measurement data sets to be analyzed.
*    **Manual entry** allows the user to type in a count time, measurement date and up to 200 sets of totals (singles), reals plus accidentals and accidentals.
*     **Review disk file** refers to measurement data files that have been exported by Radiation Review or iRap programs.

If you select **Database** as the data source, you will get an inverse chronological list (most recent first) of previous measurements of the same data acquisition method. When you select one of the previous measurements, the raw measurement data for that measurement are read from the database and are processed as though they came from the device. All of the parameters that are used to process the data are the current parameters in the database. This allows you, for example, to reanalyze old measurement data with different background, deadtime, calibration coefficients, etc. Measurements can only be reanalyzed one at a time.

**Disk files** are primarily intended for software diagnostics, but can also be used to import measurement data that were acquired without the use of this program. You can find the required format for these disk files in “Test data file format”. If you select "Disk file" as the data source, you will be asked to enter or select the filename for the file that contains your data. Each measurement must be in a separate file.
Manual entry is primarily intended for software diagnostics, but can also be used to import measurement data that were acquired without the use of this program.

You can acquire data with or without the quality control tests on. You should have the quality control tests on unless there is a special need to turn them off. The quality control tests that you can turn off are the accidentals/singles test and the outlier test. These are explained in **QC and Test parameters**. If the box labeled _QC tests_ is checked, the quality control tests are turned on.

If the box labeled _Print results_ is checked, the results will be printed at the end of each measurement. While a results text window is displayed, you can print it by clicking in the upper left corner of the window and then selecting _Print_ from the drop down menu. If you do not print the results at the end of each measurement, you can print them later by selecting Report.

Check the ending comment box if you want to be able to add a description of the measurement when it has completed.
You can select the detail to display and print by checking boxes for the desired options under **Setup | Facility/Inspection**.

When the doubles rate is obtained from the calculated accidentals coincidence rate, the doubles rate for a complete measurement is calculated as the average of the doubles rates for the individual cycles and differs slightly from the doubles rate calculated from the summed raw data; this method was chosen because the calculation assumes that the singles rate is constant during the data collection, and this is more likely to be true for each cycle than for the entire measurement.


# ## Rates Only Acquire
To use this feature, select **Acquire | Rates only**. A Rates only measurement is a general purpose measurement used simply to get singles, doubles, triples and scaler count rates. You can enter an item id to identify the measurement. The program does nothing with the results except save them in the database. This measurement method corrects the raw data for deadtime and normalization, and subtracts background. These measurements can later be reanalyzed as verification measurements by selecting _Database_ as the data source after selecting **Acquire | Verification**.
# ## Background Acquire
To use this feature, select **Acquire | Background**. You can make two kinds of background measurements: passive and active. The passive background is room background only. The active background is room background plus the background from the AmLi interrogating sources in active systems. When you make a passive background measurement, the background singles and error, doubles and error, triples and error, and scaler rates are saved and are subtracted from the measured rates of future measurements. When you make an active background measurement, only the singles and error and scaler rates are saved and subtracted from the singles and scaler rates of future active measurements. Every time you make a background measurement, the previous background rates are replaced with the new background rates. You can also change the background rates manually by selecting **Maintain | Background Setup**. A background measurement will replace any rates entered manually. Background measurements are corrected for deadtime.
# ## Initial Source Acquire
To use this feature, select **Acquire | Initial Source**. Except for collar detectors, you use the initial source measurement to obtain the reference count rate and date for normalization measurements. If you use an AmLi source, then the singles rate is the reference rate. If you use a <sup>252</sup>Cf source, then either the singles or doubles rate is the reference rate and the precision of the singles or doubles rate must be better than the precision limit specified in **Maintain | Normalization Setup** for the result to be accepted. After the successful completion of the initial source measurement, the reference rate and date are saved in the database; you can view these values under **Maintain | Normalization Setup**. For <sup>252</sup>Cf sources, the standard deviation of the singles or doubles rate is also saved, because this error might not be negligible.

# ## Calibration Measurements Acquire
To use this feature, select **Acquire | Calibration Measurements**. You can use calibration measurements to collect data to obtain calibration curves for verification measurements. The calibration option is useful for passive verification using the calibration curve, known alpha, and add-a-source methods, and for active verification using the calibration curve technique. The calibration option is not useful for the other verification methods such as holdup, collar and multiplicity, because the calibration procedures for them are not as simple and must be done outside this program.

For passive verifications the calibration curve relates doubles rate to effective <sup>240</sup>Pu mass. For active verifications the calibration curve relates doubles rate to <sup>235</sup>U mass. The result of a calibration measurement is the doubles rate and the effective <sup>240</sup>Pu or the <sup>235</sup>U mass. After several calibration measurements are done for a particular material type, the calibration results can be used to generate a calibration curve using the Deming least squares program.

The doubles rate for the known alpha method is the doubles rate corrected for neutron multiplication. The program will calculate the doubles rate corrected for multiplication from the measured singles and doubles rates and from the alpha weight and rho-zero values entered by selecting Maintain | Calibration | Known Alpha. You should be certain, therefore, that the alpha weight and rho-zero values for your material type are entered in the calibration parameters before you make calibration measurements for the known alpha analysis method. If you forget to do this, all is not lost. You can enter the values later and then acquire calibration data using "Database" as the data source. This way you can reanalyze your calibration measurement data with the correct alpha weight and rho-zero values.

# ##Holdup Acquire##
To use this feature, select **Acquire | Holdup**. You can use the holdup acquire measurement option to determine the assay mass and error for a glovebox that is composed of i rows and j columns for a total of i * j measurement positions. The count data are collected for each measurement position, and then averaged together to obtain a single measurement value. This single value is then used to calculate the mass of the holdup material from the calibration data. Only two analysis methods are valid for the holdup acquire feature: passive calibration curve and known alpha.

At the holdup dialog screen, enter the glovebox id, item id (which maybe the same as the glovebox id), and material type. Select any other acquire options as desired from the dialog screen. Enter the count time in seconds and the number of cycles that will be used for each glovebox measurement position. Select the _Isotopics_ button to enter the isotopic composition of your item. The dialog box is the same as that obtained by selecting **Setup | Isotopics**, so you can enter the isotopic composition either here or there. Composite isotopics may also be entered by selecting the _Composite isotopics_ button. The dialog box is the same as that obtained by selecting **Setup | Composite isotopics**, so you can enter the composite isotopic composition either here or there.

There is an entry labeled _Declared total Pu or 235U mass (g)_. If you enter a declared mass for the verification item, the program will compare the assay mass with the declared mass in the results. If you set the declared mass to zero, then the comparison of assay and declared masses is not done.

After pressing _OK_ from the holdup dialog screen, a second screen appears showing the measurement positions for the glovebox selected. Click on the corresponding position to be measured, and then click _Measure selected glovebox position_to start the measurement. Each measurement cycle is displayed on the screen with the corresponding statistical error for the doubles rate. The position measurement can be stopped prematurely by clicking on _Quit measurement with results_ to save the data acquired or by clicking on _abort measurement_ if the data are to be discarded. Once the measurement finishes, the _Select next holdup measurement position_ screen reappears. The position just measured turns a different color and displays the doubles count rate and its statistical error. Another position can now be measured or remeasured by clicking on the appropriate location.

Once all the positions have been measured, click on _Quit measurement with results_ from the _Select next holdup measurement position_ screen. This ends the measurement for the glovebox and saves the data. The results of the measurement are displayed on the screen.