# Introduction

### overview

INCC is a general purpose neutron coincidence counting program that runs on personal computers running any Microsoft Windows operating system. It is intended for nondestructive passive and active neutron verification applications. Passive neutron verification techniques include calibration curve, known alpha, known multiplication, add-a-source, multiplicity, curium ratio and truncated multiplicity. Active techniques include calibration curve, multiplicity, collar and active/passive. You can use all of these techniques with INCC. Active multiplicity presently determines the neutron multiplication of a uranium item, but does not determine the uranium mass.

You can verify items using multiple verification techniques at the same time by selecting multiple analysis methods. For example, you might verify plutonium items using the passive calibration curve and the known alpha techniques simultaneously. Collar verifications cannot be combined with other verification techniques. You can group verification measurements by inspection number.

You can use any of the common coincidence electronics packages: the Canberra JSR-11 and JSR-12, the Canberra JSR-14 in either PSR or JSR-12 mode, the Los Alamos MSR4 multiplicity module, the Canberra 2150 multiplicity module (a commercial version of the MSR4), the Los Alamos and Aquila portable shift register (PSR), the Los Alamos intelligent shift register (ISR), the Advanced Multiplicity Shift Register (AMSR) and the Los Alamos dual gated shift register (DGSR). To use the Canberra JSR-14, you must use the Canberra program to set the high voltage mode to “portable”.

All measurement results are stored in both database and text files. You can save and restore the entire database or measurement data, measurement (detector) parameters and calibration parameters for transfer between computers. You can import Stratum Authority and Item Relevant Data files from IFSS, SPAN and NMAX. You can export files for the Operator-Inspector Measurement Database and Logsheet and you can export Performance Monitoring files. You can review, create reports and print any measurement data and results at any time.

When the program is started you will be warned if the hard disk is more than 90 percent full.
If you see this warning you need to free up some disk space. If the hard disk becomes 95 percent full, measurement data acquisition will be disabled in order to protect the database from becoming corrupted when the hard disk is completely full.

You can develop calibration curves with the INCC program. To do this, collect data from calibration standards and fit the data with the Deming least squares fitting program which can be called by the INCC program. The resulting calibration coefficients are automatically transferred to calibration files and you are ready for verification measurements. You can only use Deming for the passive and active calibration curve, known alpha, and add-a-source analysis methods.

You can plot calibration curves with the calibration and verification measurement data to produce graphical summaries of calibration and verification results.
You can write a summary of verification results or all measurement results, one measurement per line, in comma separated variable format for input to a spreadsheet program such as EXCEL.
Measurement control options are included for quality control tests. They include normalization and precision tests to check the detector efficiency and stability, and raw data tests and outlier tests to check for data consistency.
You can calculate the mass and display results for verification measurement data files imported from Radiation Review. You can also process and display results for background and normalization measurement data files imported from Radiation Review. 

These files are created from measurements made by Shift Register Collect or Multi-Instrument Collect (MIC) running in unattended mode. The results will remain in the database, and can be reviewed or reanalyzed at any time. If the mass has previously been calculated using the import function, you can display the results for the verification or normalization measurement corresponding to a peak on a graph in Radiation Review by simply clicking on or near the peak and requesting INCC data display.
Clicking on Tools | Select Another Review Tool will provide the user with the ability to have Radiation Review display the peak corresponding to the most recently displayed INCC verification measurement.