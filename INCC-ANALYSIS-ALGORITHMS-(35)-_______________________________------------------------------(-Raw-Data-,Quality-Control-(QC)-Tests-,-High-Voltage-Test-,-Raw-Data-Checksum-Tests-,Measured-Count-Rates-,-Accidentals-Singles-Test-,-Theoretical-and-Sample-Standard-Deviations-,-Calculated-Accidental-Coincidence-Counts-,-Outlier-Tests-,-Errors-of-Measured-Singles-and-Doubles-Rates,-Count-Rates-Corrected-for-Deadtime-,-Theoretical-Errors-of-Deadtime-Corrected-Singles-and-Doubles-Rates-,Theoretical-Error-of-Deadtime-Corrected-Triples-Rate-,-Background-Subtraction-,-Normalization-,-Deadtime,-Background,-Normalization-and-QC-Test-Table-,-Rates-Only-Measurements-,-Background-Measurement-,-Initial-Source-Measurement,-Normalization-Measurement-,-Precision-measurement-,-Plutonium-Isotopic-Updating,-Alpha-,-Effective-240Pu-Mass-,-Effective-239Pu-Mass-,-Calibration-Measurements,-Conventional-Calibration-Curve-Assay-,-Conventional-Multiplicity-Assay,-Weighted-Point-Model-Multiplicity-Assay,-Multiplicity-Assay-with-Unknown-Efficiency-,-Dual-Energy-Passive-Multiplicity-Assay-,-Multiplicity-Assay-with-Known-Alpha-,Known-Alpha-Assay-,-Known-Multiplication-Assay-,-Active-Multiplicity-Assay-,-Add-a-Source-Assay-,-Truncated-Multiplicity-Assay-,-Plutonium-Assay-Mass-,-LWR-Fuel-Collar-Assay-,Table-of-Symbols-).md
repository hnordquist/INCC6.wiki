# Introduction

This section of the User's Manual presents the data analysis techniques used by the
International Neutron Coincidence Counting (INCC) software. The underlying principles of neutron 
coincidence and multiplicity counting, both of which are routine techniques for the nondestructive 
assay of plutonium, are discussed in detail in Refs. 19 and 20. The add-a- source technique is 
described in Ref. 11 and the truncated multiplicity technique is described in Ref. 17.

With the exception of routine error propagations, references are provided for the derivations of 
the analysis equations.

The INCC software has many test parameters that can be changed by the user. When default values are 
specified here, they refer to the INCC initial values that can be edited by the user from dialog 
boxes.

Unless otherwise specified in this report, mass is in units of grams, time in units of seconds, and 
rate in units of 1/seconds. Also, unless otherwise specified, “error” is equivalent to
“standard deviation”. 
# Raw Data

The raw data depend on the type of shift register electronics used. All shift register
electronics provide the counting time in seconds, singles (totals) counts, real-plus-accidental 
(R+A) coincidence counts and accidental (A) coincidence counts. In addition, multiplicity 
electronics provide two multiplicity distributions, the (R+A) distribution and the (A) 
distribution. The electronics collect multiplicities from 0 to 255, but INCC only uses and saves 
multiplicities from 0 to 127. Some electronics also collect data from two auxiliary scalers. A 
measurement consists of one or more cycles, each of which produces a raw data
set. All data from all cycles are individually saved for analysis.
# Quality Control (QC) Tests
The tests defined as QC tests are:
High voltage test
Raw data checksum tests:

    1. Singles count test
    2. Accidental coincidence count test
    3. Real-plus-accidental coincidence count test Accidentals/singles test

Outlier test
These tests are described in subsequent sections.
# High Voltage Test
When the shift register electronics package is able to set the high voltage under software control, the software compares the high voltage output with the high voltage requested. If the two values agree within 1% (default), the test passes. If not, the measurement cycle with the failed high voltage test is rejected; in this case, an error message is generated and the cycle data are not further processed. This test can be disabled if you are in maintenance mode by selecting Maintain | QC and Test Parameters from the Main Menu, and setting the "High voltage test limit" parameter to 1000.
# Raw Data Checksum Tests
These tests are performed only for multiplicity electronics and the tests depend on the type of multiplicity electronics. For circuits that don’t use the fast accidental sampling technique, there must be exact agreement for the following three equations.

1. Singles count test:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_1.png)

2. Real-plus-accidental coincidence count test:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_2.png)

3. Accidental coincidence count test:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_3.png)


These tests are performed at the end of each measurement cycle. If there is exact agreement,
the tests pass; otherwise, an error message is generated and the cycle data are not further 
processed. Failure of the checksum tests indicates an electronic failure unless the multiplicity 
distributions have multiplicities above 127, in which case the checksum tests can be turned off to 
allow conventional coincidence counting with multiplicity electronics.

For multiplicity electroncis that use the fast accidental sampling technique [e.g., the Advanced 
Multiplicity Shift Register (AMSR)] , the accidental coincidence count test (number 3 above) is not 
done, the real-plus-accidental coincidence count test is done as shown in test number 2 above, and 
the singles count test is done using the following
equation:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_4.png)

# Measured Count Rates

Measured count rates are rates without deadtime, background, or normalization corrections. The measured singles, doubles, and triples rates (S<sub>m</sub>, D<sub>m</sub>, and T<sub>m</sub>, respectively) are [19]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_5.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_6.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_7.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_8.png)

For electronics that do not have multiplicity circuits, Tm is set to zero.

The measured doubles rate can also be obtained by using the calculated, rather than the measured, 
accidental coincidence counts; this method is shown in the section titled “Calculated Accidental 
Coincidence Counts.” The method shown above is the default method.

The auxiliary measured count rates are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_9.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_10.png)

for auxiliary scalers 1 and 2, respectively.

Accidentals/Singles Test

The measured accidental coincidence rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_11.png)

and the accidental coincidence rate calculated from the singles rate is 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_12.png) where 

G = coincidence gate length,

therefore the ratio

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_14.png)


should be unity within statistical errors. Set

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_15.png)

The accidentals/singles test passes if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_16.png)

 where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_17.png)
is the accidentals/singles precision limit in percent (default = 0.1 %) or if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_18.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_19.png)
is the accidentals/singles outlier limit in standard deviations (default = 3) and

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_20.png)
is an empirical estimate of the standard deviation of z.

The accidentals/singles test is not done if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_22.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_23.png)
 is the accidentals/singles test rate limit (default: 1000 counts/s). The test is also not done for background measurements.

# Theoretical and Sample Standard Deviations
Standard deviations can be obtained from theoretical equations (default) or from the observed scatter of the determined quantities (sample standard deviations). If sample standard deviations are selected, the standard deviation of quantity x for individual cycles is [23]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_24.png)

and the standard deviation of the mean is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_25.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_26.png)
= number of cycles that pass the high voltage, checksum
and accidentals/singles tests

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_27.png)
= value of quantity x for cycle n

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_28.png)
= average value of x over N<sub>c</sub> cycles

If N<sub>c</sub> = 1, then the sample standard deviation is set to zero.
# Calculated Accidental Coincidence Counts
Calculations of the measured doubles rate can be based on the calculated, rather than the measured, accidental coincidence counts, which can be obtained from the singles counts [20]:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_29.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_30.png)

The measured doubles rate is then
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_31.png)

and the error calculation method is presently forced to sample standard deviations.

If N<sub>c</sub> ≤ 100 (default), this procedure is followed at the end of each cycle:

1. Calculate the average doubles and triples rates for all completed cycles.

2. Find the largest deviates from the average for both the doubles rates and the triples rates.

3. If the largest deviate for the doubles rate is greater than three standard deviations (default) from the average, tag the corresponding cycle as an outlier.

4. If the largest deviate for the triples rate is greater than three standard deviations (default) from the average, tag the corresponding cycle as an outlier.

5. Calculate the average doubles and triples rates for all completed cycles not tagged as outliers.

6. Using all completed cycles not tagged as outliers, repeat from step 2 until no new outliers are found.

If N<sub>c</sub> > 100 (default), this procedure is done once at the end of the measurement:

1. Calculate the average doubles and triples rates for all completed cycles.

2. For each cycle where the doubles rate is greater than three standard deviations (default) from the average, tag the corresponding cycle as an outlier.

3. For each cycle where the triples rate is greater than three standard deviations (default) from the average, tag the corresponding cycle as an outlier.

4. Calculate the average doubles and triples rates for all completed cycles not tagged as outliers.
For verification measurements, the outlier test is performed on the effective <sup>240</sup>Pu mass rather than on the doubles and triples rates when sample standard deviations are selected as the error calculation method. However, for add-a-source measurements, the outlier test is always performed on the doubles and triples rates.
# Errors of Measured Singles and Doubles Rates

The theoretical error of the measured singles rate is [3]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_32.png)

where the theoretical doubles gate fraction is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_33.png)

where 
P = predelay 

τ = detector die away time

The theoretical error of the measured doubles rate is [3]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_36.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_37.png)

# Count Rates Corrected for Deadtime
The deadtime correction for the singles and doubles rates uses the deadtime expression

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_38.png)

where A and B are deadtime coefficients. The deadtime corrected singles rate is [2]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_39.png)

and the deadtime corrected doubles rate is [2]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_40.png)

The deadtime corrected triples rate is [21, 22]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_41.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_42.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_43.png)
= triples deadtime coefficient

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_44.png)

where the multiplicity deadtime coefficients αn and βn are given by

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_45.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_46.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_47.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_48.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_49.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_50.png)

if ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_51.png)

then 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_52.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_53.png)

The count rates of the auxiliary scalers are not corrected for deadtime.

# Theoretical Errors of Deadtime Corrected Singles and Doubles Rates
The theoretical error of the deadtime corrected singles rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_54.png)

and, ignoring the correlation between Sm and Dm, the theoretical error of the deadtime corrected doubles rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_58.png)

# Theoretical Error of Deadtime Corrected Triples Rate

Before including the multiplicity deadtime parameter C, the error of the deadtime corrected triples rate is obtained [3] from the multiplicity singles, doubles, and triples variance-covariance matrix (3 x 3)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_59.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_60.png)
= variance-covariance matrix for the real-plus-accidental multiplicity
distribution (128 x 128)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_61.png)
= variance-covariance matrix for the accidental multiplicity
distribution (128 x 128)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_62.png)
= matrix of partial derivatives of the singles, doubles, and triples rates
with respect to the real-plus-accidental multiplicities (3 x 128)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_63.png)
= transpose of X (128 x 3)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_64.png)
= matrix of partial derivatives of the singles, doubles, and triples rates
with respect to the accidental multiplicities (3 x 128)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_65.png)
= transpose of Y (128 x 3)

Using the multinomial model, the elements of the ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_60.png) matrix are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_66.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_67.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_68.png)

The elements of the U<sub>A</sub> matrix are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_69.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_69.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_71.png)

The elements of the X matrix are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_72.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_73.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_74.png)

where the subscripts s, d, and t refer to singles, doubles, and triples, respectively, and the subscript i refers to real-plus-accidental multiplicities from 0 to 127.

The elements of the Y matrix are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_75.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_76.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_77.png)

where the subscripts s, d, and t refer to singles, doubles, and triples, respectively, and the subscript i refers to accidental multiplicities from 0 to 127.

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_78.png)

the variance of the singles rate is set to

Ignoring errors in the term ()1+CSm in the equation for the deadtime corrected triples rate, the error matrix for the deadtime corrected triples rate is calculated from the scalar product


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_79.png)
In the resulting matrix

# Background Subtraction
The singles, doubles, and triples rates with deadtime correction and background subtraction are, respectively:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_83.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_84.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_85.png)

where B<sub>s</sub>, B<sub>d</sub>, and B<sub>t</sub> are the background singles, doubles, and triples rates, respectively.

The corresponding errors of the singles and doubles rates are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_89.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_90.png)

respectively. The error of the background triples rate is ignored, so

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_91.png)

The count rates of the auxilliary scalers with background subtraction are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_92.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_93.png)

where B<sub>x1</sub> and B<sub>x2</sub> are the background rates for auxilliary scalers 1 and 2, respectively.
There is no error analysis for the auxilliary scalers.

# Normalization

The normalization constant K is a correction factor for the doubles rate that accounts for any change in detector efficiency. Because the singles, doubles, and triples rates are proportional to ε, ε2, and ε3, respectively, where ε is the detector efficiency, the normalization constants for the singles and triples rates are ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_96.png) and ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_97.png) , respectively.

The normalized singles rate (following deadtime correction and background subtraction) is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_98.png)

and the error is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_99.png)

The normalized doubles rate (following deadtime correction and background subtraction) is 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_100.png)


The normalized triples rate (following deadtime correction and background subtraction) is 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_102.png)

and (ignoring the error of the normalization constant) the normalized error matrix is calculated from the scaler product ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_103.png)

so the error of the triples rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_104.png)

The count rates for the auxiliary scalers are not normalized.

# Deadtime, Background, Normalization and QC Test Table
The table below lists all the measurement types in the INCC program and indicates whether deadtime, background and normalization corrections are done, and whether the accidentals/singles (A/S) and outlier tests are performed. An “x” means that the correction is made or the test is performed.

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_105.png)

Except for truncated multiplicity measurements.

# Rates Only Measurements
A rates only measurement produces the singles, doubles, and triples rates and the auxilliary scaler rates as its only results. The singles, doubles, and triples rates are corrected for deadtime, background, and normalization. The auxilliary scaler rates are corrected for background, but not for deadtime or normalization. The accidentals/singles test and the outlier test are performed.

# Background Measurement
A background measurement determines the singles, doubles, and triples rates and the two auxilliary scaler rates for room background. Previous background rates are automatically replaced with the new ones. A warning message is generated if the doubles background rate exceeds 1 count/s (default) or if the triples background rate exceeds 1 count/s (default).
Background measurements of the singles, doubles, and triples rates are corrected for deadtime, but not for background or normalization. Background measurements of the rates for the auxilliary scalers are not corrected for deadtime, background, or normalization.
The accidentals/singles test is not done, but the outlier test is performed.

# Initial Source Measurement
The initial source measurement determines the doubles rate and error for a reference 252Cf source. These values and the measurement date are saved automatically and are used for the analysis of future normalization measurements. The reference 252Cf source must be measured long enough to reach a precision for the doubles rate of 0.3 % (default) or the results are not accepted. If the measurement does not reach the required precision, a recommended measurement time is calculated and displayed:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_106.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_107.png)
= recommended measurement time

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_108.png)
= actual measurement time

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_109.png)
= doubles rate corrected for deadtime and background

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_110.png)
= theoretical standard deviation of the doubles rate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_111.png)
= required precision (relative standard deviation of the doubles rate)

The factor of 1.1 ensures that the required precision will be reached in all practical initial source measurements. Initial source measurements are corrected for deadtime and background, but are not normalized. The accidentals/singles and outlier tests are performed.

# Normalization Measurement
The normalization measurement determines whether the detection system is stable by comparing the observed doubles rate from a 252Cf source with that expected from the source based on the initial source measurement. The expected doubles rate is calculated from the reference doubles rate, the reference measurement date, and the half life of 252Cf. The normalization constant is:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_112.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_113.png)
is the observed doubles rate and ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_114.png)
is the expected doubles rate:

where
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_115.png)
= reference 252Cf doubles rate,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_116.png)
= half life of 252Cf (2.645 years[25]; 1 year = 365.24219 days[26]),

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_117.png)
= time from reference measurement to normalization measurement.

The error of the normalization constant is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_118.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_119.png)
are the theoretical standard deviations of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_120.png) and


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_121.png)

The reference <sup>252</sup>Cf source must be measured long enough to reach a precision for the doubles rate of 0.3 % (default) or the results are not accepted. If the measurement does not reach the required precision, a recommended measurement time is calculated and displayed:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_122.png)

where

t<sub>rec</sub> = recommended measurement time 

t<sub>m</sub> = actual measurement time 

p<sub>req</sub> = required precision (relative standard deviation of the doubles rate)

The factor of 1.1 ensures that the required precision will be reached in all practical normalization measurements.

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_123.png)

or 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_124.png)

where pk1 is the test limit in standard deviations (default = 3) and pk2 is the test limit in percent (default = 4 %). If the test passes, the normalization constant is set to 1 and its error is set to zero.

If the test fails, the recommended new normalization constant and error displayed are K and σ()K. The user chooses whether to use the new normalization constant.

Normalization measurements are corrected for dead time and background, but are not normalized. The accidentals/singles and outlier tests are performed.

The normalization test passes if

# Precision measurement
The precision measurement tests the short term stability of the detection system by determining whether the observed scatter in a series of doubles rates measurements is statistically consistent with the expected scatter. The tested value is chi squared [23]:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_129.png)

where

Dm = measured doubles rate for one cycle, σnmD() = theoretical standard deviation of Dm for cycle n Nc = number of cycles
The upper and lower chi squared limits are calculated from the degrees of freedom (number of cycles - 1) and the confidence interval (default = 99 %) using the chi squared algorithm from Ref. 24.

The doubles rates are not corrected for deadtime, background, or normalization. The outlier test is not done, but the accidentals/singles tests is performed.
The precision test passes if the measured chi squared value falls between the upper and lower chi squared limits. A pass/fail message is produced.

# Plutonium Isotopic Updating
The updating calculations obtain the plutonium isotopic composition and 241Am content on the 
measurement date from the plutonium isotopic composition and 241Am content at specified dates.

### Single component updating
This refers to a plutonium item with a single isotopic composition. The plutonium isotopics and 
241Am content are given as weight percents of plutonium on specified dates. The symbol
definitions are:

D<sup>M</sup> = date of measurement 

D<sup>P</sup> = date of plutonium analysis 

D<sup>A</sup> = date of americium analysis 

m<sub>Pu</sub><sup>M</sup> = plutonium mass on measurement date

m<sup>P</sup><sub>uP</sub> = plutonium mass on plutonium analysis date

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_141.png)

fi  = decay fraction for isotope i from plutonium analysis date to americium analysis date

gi  = decay fraction for isotope i from americium analysis date to measurement date

hi  = decay fraction for isotope i from plutonium analysis date to measurement data 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_145.png)  = weight percent of plutonium for isotope i on measurement date



![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_146.png)  = weight percent of plutonium for isotope i on plutonium analysis date



![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_147.png) = weight percent of plutonium for isotope i on americium analysis date

The plutonium isotopic masses on the plutonium analysis date are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_148.png)

and the decay fractions are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_149.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_150.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_151.png)

The plutonium isotopic masses on the measurement date are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_152.png)

the plutonium mass on the measurement date is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_153.png)

and the plutonium isotopic composition in weight percent on the measurement date is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_154.png)

The plutonium mass on the americium analysis date is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_155.png)

Accounting for the beta decay of 241Pu to 241Am and the alpha decay of 241Am, the 241Am mass on the date of measurement is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_156.png)

the 0.002% alpha decay of <sup>241</sup>Pu is ignored and the growth of <sup>241</sup>Am is calculated as shown in Ref. 29. Thus, the <sup>241</sup>Am weight percent on the measurement date is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_157.png)

The errors of the updated plutonium isotopic weight percents are set to the approximate values

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_158.png)

and the error of the updated 241Am weight percent is set to the approximate value

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_159.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_160.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_161.png)

### Multiple component updating
Composite items can be specified to have different isotopic compositons, with a plutonium mass specified for each composition. Multiple component updating calculates an isotopic composition for the entire item. The symbol definitions are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_162.png)
= number of components

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_163.png)
= mass of isotope i (as defined above) for component j on the date of measurement

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_164.png)
= weight percent of plutonium for isotope i in composite item on date of measurement

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_165.png)
= mass of isotope i in the composite sample on the date of measurement

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_166.png)
= total plutonium mass for the composite sample on the date of measurement.

The values of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_163.png) and are calculated from the equations above. Then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_167.png)

and

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_168.png)

so

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_169.png)
(i = 1 to 6)

There is presently no error propagation in the composite isotopics calculation, so the composite isotopics errors are set to zero.

There is presently no error propagation in the composite isotopics calculation, so the composite isotopics errors are set to zero.

# Alpha
The alpha value used in the known alpha multiplication correction procedure is calculated from [20]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_170.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_171.png)
= alpha weighting factor (default = 0)

f<sub>i</sub>= mass of plutonium isotope i as a fraction of total plutonium mass

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_172.png)
= mass of 241Am as a fraction of total plutonium mass


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_173.png)
= constants (i = 1 to 9):

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_174.png)

# Effective 240Pu Mass
The effective <sup>240</sup>Pu mass is defined as [20]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_175.png)

where

f<sub>i</sub>  = mass of plutonium isotope i as a fraction of total plutonium mass

m<sub>Pu</sub>  = total plutonium mass

The effective <sup>240</sup>Pu mass fraction is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_177.png)

# Effective <sup>239</sup>Pu Mass
The effective <sup>239</sup>Pu mass is defined as [4]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_178.png)
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_179.png)

where
f<sub>i</sub>  = mass of plutonium isotope i as a fraction of total plutonium mass

f<sub>Am241</sub> = mass of 241 Am as a fraction of total plutonium mass

m<sub>PU</sub> = total plutonium mass

# Calibration Measurements
For calibration measurements, the count rates are corrected for deadtime, background, and normalization. The accidentals/singles and outlier tests are performed. No additional analysis is done for calibration measurements except for the known alpha analysis method, where the multiplication corrected doubles rate and error are calculated as shown in the section “Known Alpha Assay.”
# Conventional Calibration Curve Assay
This technique uses a calibration curve of doubles rate vs effective <sup>240</sup>Pu mass for passive assay and doubles rate vs 235U for active assay. Howver, there is one exception. See the section on passive uranium measurements below. The assay mass and error are determined from the doubles rate and error. The doubles rate is corrected for deadtime, background, and normalization and the accidentals/singles and outlier tests are performed before the calibration curve is solved for effective <sup>240</sup>Pu mass. Four types of calibration curves can be used:

1. D=a+bm+cm<sup>2</sup>+dm<sup>3</sup>
2. D=am<sup>b</sup>

3. ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_183.png)

4. D=a(1-e<sup>-bm</sup>)

where 

D = doubles rate 

abcd,,, = calibration coefficients

and, to simplify the notation in this section,
m = effective <sup>240</sup>Pu mass or <sup>235</sup>U mass

The solutions of these equations are shown below.

Calibration curve type 1:
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_181.png)

Case 1: b=c=d=0

There is no definite solution and an error message is generated.

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_188.png) ;
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_189.png)

The solution is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_190.png)

case 3:
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_190.png)

If
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_192.png)

there is no real solution and an error message is generated. Otherwise, there are two real solutions:
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_194.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_195.png)

The assay mass is taken as the lower value that falls between the upper and lower mass limits (default values: 10<sup>8</sup> and -10<sup>8</sup>, respectively). If both values are outside the mass limits, an error message is generated.

case 4:  ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_196.png)

The procedure, following Ref. 4, is as follows:
Write the cubic equation in the form
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_197.png)

where

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_198.png)
,  ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_199.png) , 
 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_200.png)

calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_201.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_202.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_203.png)

if 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_204.png)

set ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_205.png)
otherwise, if 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_206.png)
and

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_207.png)

set ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_205.png)

Case 4a: k=0

There are three real solutions:

let

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_213.png)

if ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_214.png)
set ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_215.png)

let ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_216.png)

then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_217.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_218.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_219.png)



For case 4 the assay mass is taken as the lowest value that falls between the upper and lower mass limits (default values: 108 and -108, respectively). If all values are outside the mass limits, there is no assay result and an error message is generated.

For cases 2, 3, and 4, the mass error is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_220.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_221.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_222.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_223.png)
= doubles rate error

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_224.png)
= error of calibration coefficient i

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_225.png)

Calibration curve type 2: D=am<sup>b</sup>
= covariance of calibration coefficients i and j

If a=0 or b=0, there is no definite solution and an error message is generated. if 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_228.png)
 there is no solution and an error message is generated. Otherwise,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_229.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_230.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_231.png)

where ln()m is the natural logarithm of m.

If m=0, then the mass error is set to

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_235.png) 

If the assay mass is outside the upper and lower mass limits (default values: 10<sup>8</sup> and -10<sup>8</sup>, respectively, there is no assay result and an error message is generated.

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_231.png)

If a=0, there is no definite solution and an error message is generated. If abD−=0 there is no solution and an error message is generated. Otherwise,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_237.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_238.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_239.png)

If z<0, an error message is generated.

Calibration curve type 4: D=(1-e<sup>-bm</sup>)

If a=0 or b=0, there is no definite solution and an error message is generated.

otherwise

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_241.png)

if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_242.png)

there is no solution and an error message is generated. The mass error is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_243.png)

where

If z<0, an error message is generated. 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_244.png)

Heavy Metal Correction

For the measurement of MOX fuel assemblies a heavy metal correction can be applied to the measured singles and doubles rates. This correction is in the form of

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_245.png)



where HMfactor and HMref are empirically determined values from fits to data and g is the declared heavy metal content per unit length which includes the uranium and plutonium mass. This correction factor is then applied to the singles and doubles rate as:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_246.png)

These corrected singles and doubles rates are then applied to the conventional calibration curve assay as described above.
Passive Uranium Measurements
When uranium is measured in the passive mode, the doubles rate is determined by the spontaneous fission of <sup>238</sup>U (in the absence of multiplication). The <sup>238</sup>U mass is determined from a normal passive calibration curve. The <sup>235</sup>U mass is then obtained using the entered <sup>235</sup>U enrichment of the sample:

U235 = U238 * e / (1 - e)

where e is the fractional enrichment of the material.

# Conventional Multiplicity Assay
The point model multiplicity assay equations are [19]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_247.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_248.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_249.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_250.png)

where

S,D,T = singles, doubles, and triples rates, respectively

m = effective <sup>240</sup>Pu mass 

M = neutron multiplication 

α = (α,n) to spontaneous fission neutron ratio

 ε = detection efficiency

f(d)f(t), = doubles and triples gate fractions, respectively 

ν(s1)v(s2)v(s3) = 1st, 2nd, and 3rd factorial moments of the <sup>240</sup>Pu spontaneous

fission neutron multiplicity distribution (defaults = 2.154, 3.789,
and 5.211, respectively [8]) 

ν(i1)v(i2)v(i3) = 1st, 2nd, and 3rd factorial moments of the 239Pu neutron induced
fission neutron multiplicity distribution {defaults (2 MeV values) =
3.163, 8.240, and 17.321, respectively [9]} 

F0 = <sup>240</sup>Pu spontaneous fission rate per unit mass (default = 473.5 g-1 s-1)
[(1020 neutrons per s per g <sup>240</sup>Pu [20]) / νs1 = 1020 / 2.154 = 473.5]

Eliminating m and α from these equations gives an equation for M:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_259.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_260.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_261.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_262.png)

This cubic equation is solved by iteration using Newton’s method with the following procedure:

1) Set M=1

2) Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_264.png)

3) Set  M = z and repeat from step 2 until  M - z
< 10<sup>-9</sup>

Then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_267.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_268.png)

let ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_269.png) 
represent the variance-covariance matrix for effective <sup>240</sup>Pu assay mass, multiplication, and alpha:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_270.png)

then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_271.png)

where  ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_272.png)
is the error matrix for singles, doubles, and triples

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_273.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_274.png)

etc., and Z<sup>t</sup> is the transpose of Z. Let

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_277.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_278.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_279.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_280.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_281.png)

then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_282.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_283.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_284.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_285.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_286.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_287.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_288.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_289.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_290.png)

Thus, the errors of the effective <sup>240</sup>Pu assay mass, multiplication, and alpha are, respectively,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_291.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_292.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_293.png)

An empirical multiplication correction factor [19] is included for multiplicity assay to correct for variable multiplication that is not accounted for by the point multiplicity model. This correction factor has the form

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_294.png)

where a<sub>mc</sub>, b<sub>mc</sub>, and c<sub>mc</sub> are calibration parameters (default values = 1, 0, and 0, respectively). There is no error analysis for this correction factor, so the effective <sup>240</sup>Pu assay mass is corrected to

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_298.png)

with error

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_299.png)

# Weighted Point Model Multiplicity Assay
As described in [32] and [3]], the standard point model multiplicity equations [19] are modified as shown:

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_300.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_301.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_302.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_303.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_304.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_305.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_306.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_307.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_308.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_309.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_310.png)

and where

S, D, T = singles, doubles, and triples rates, respectively,

m = effective <sup>240</sup>Pu mass,

M = neutron multiplication, α = ratio of ()n,

α to spontaneous fission neutrons,

F0 = <sup>240</sup>Pu spontaneous fissions per gram per second,

 ε = neutron detection efficiency,

f<sub>d</sub>, f<sub>t</sub> = doubles and triples gate fractions, respectively,

ν<sub>s1</sub>, ν<sub>s2</sub>, ν<sub>s3</sub> = 1st, 2nd, and 3rd factorial moments of the <sup>240</sup>Pu spontaneous fission
neutron distribution,

ν<sub>i1</sub>, ν<sub>i2</sub>, ν<sub>i3</sub> = 1st, 2nd, and 3rd factorial moments of the neutron distribution from
the neutron induced fission of <sup>239</sup>Pu,

and where w<sub>d</sub>, w<sup>α</sup><sub>D</sub>, w<sub>t</sub>, and w<sup>α</sup><sub>T</sub> are the variable-multiplication weighting factors. The spontaneous fission and ()n,α contributions to the doubles and triples rates are all different functions of the multiplication and therefore have different weighting factors. The singles rate is proportional to the multiplication and so does not need weighting factors. When the four weighting factors are set to unity, the weighted point model equations become the standard point model equations.

# Multiplicity Assay with Unknown Efficiency
This method assumes that the detection efficiency is unknown, but that the neutron multiplication in negligible (M= 1). Then the point model multiplicity equations are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_318.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_319.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_320.png)

where the symbols are defined in the section “Conventional Multiplicity Assay.” Thus,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_321.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_322.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_323.png)

Neglecting the errors of the singles and doubles rates, the assay errors are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_324.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_325.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_326.png)

# Dual Energy Passive Multiplicity Assay
The dual energy technique is included in the INCC code for evaluation. It has not yet been experimentally verified. The dual energy technique allows the average (α,n) neutron energy to be different from the fission spectrum neutron energy. The ring ratio (the ratio of the singles count rate of the inner to outer ring of 3He tubes) is used to estimate the average (α,n) neutron energy. The dual energy multiplicity equations [29] are an extension of the standard point model multiplicity equations:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_327.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_328.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_329.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_330.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_331.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_332.png)

S, D, T = singles, doubles, and triples rates, respectively,

m = effective <sup>240</sup>Pu mass,

M = neutron multiplication, α = ratio of ()n,


εf = detection efficiency for fission spectrum neutrons 

εα = detection efficiency for (α,n) neutrons 

f<sub>d</sub>, f<sub>t</sub> = doubles and triples gate fractions, respectively

ν<sub>s1</sub>, ν<sub>s2</sub>, ν<sub>s3</sub> = 1st, 2nd, and 3rd factorial moments of the <sup>240</sup>Pu spontaneous fission neutron multiplicity distribution (defaults = 2.154, 3.789,
and 5.211, respectively [8])

ν<sub>i1</sub>, ν<sub>i2</sub>, ν<sub>i3</sub> = 1st, 2nd, and 3rd factorial moments of the neutron distribution from
the neutron induced fission of <sup>239</sup>Pu, fission neutron
multiplicity distribution induced by 2 MeV neutrons {defaults =
3.163, 8.240, and 17.321, respectively [9]}

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_335.png)
1st, 2nd, and 3rd factorial moments of the <sup>239</sup>Pu fission neutron
multiplicity distribution induced by (α,n) neutrons

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_336.png)
= probability that an (α,n) neutron will induce a fission

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_337.png)
(α,n) neutron source rate

F<sub>0<sub>
<sup>240</sup>Pu spontaneous fission rate per unit mass (default = 473.5 g<sup>-1</sup> s<sup>-1</sup>)
[(1020 neutrons per s per g <sup>240</sup>Pu [2]) / ν<sub>s1</sub> = 1020 / 2.154 = 473.5]

The quantity α is the ratio of (α,n) neutrons to spontaneous fission neutrons, so

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_338.png)

Eliminating m and α from the equations for S, D, and T produces an equation for M for a specified (α,n) neutron energy En. The quantities ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_339.png) and ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_340.png) depend on the (α,n) neutron energy.

The solution of the dual energy multiplicity equations proceeds as follows:

1. Solve the standard point model multiplicity equations for m, M, and α, as shown in the section “Passive Multiplicity Assay.”
2. Calculate the total neutron source rate from fission (S<sub>f</sub>) using the standard model:\

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_342.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_343.png)

3. Calculate the ring ratio (r<sub>r</sub>) for (α,n) neutrons:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_344.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_344.png)
= neutron detection efficiencies for fission spectrum neutrons in the inner and
outer detector rings, respectively

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_345.png)
= singles rates for the inner and outer rings of the detector, respectively

The singles rates Si and So are obtained from the auxilliary scalers AUX1 and AUX2 of the multiplicity electronics, respectively, and are not deadtime corrected.

4. Get the (α,n) neutron energy En from the ring ratio using the table of ring ratio vs neutron energy. Use linear interpolation between points. If the ring ratio is below the minimum or above the maximum on the table, use the minimum or maximum energy, respectively.

5. Get ε<sub>α</sub> from E<sub>n</sub> using the table of neutron detection efficiency vs neutron energy. Use linear interpolation between points.

6. Get the ratio (r<sub>p</sub>) of the first fission probability for (α,n) neutrons (p<sub>α</sub> ) to the fission probability for fission spectrum neutrons (p<sub>f</sub>) from the table of relative fission probability vs neutron energy. Use linear interpolation between points.

7. Calculate the factorial moments of the neutron multiplicity distribution from fissions induced by (α,n) neutrons with energy En:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_347.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_348.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_349.png)

These equations were obtained by least squares fitting to data from Ref. 9.

8. Solve the dual energy multiplicity equation for multiplication: fMgggg()=−=14230

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_350.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_351.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_352.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_353.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_354.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_355.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_356.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_357.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_358.png)

a. Set M = 1.

b. Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_360.png)

calculate


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_361.png)

d. If

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_362.png)

set 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_363.png)

and repeat from step b.

e. Calculate h1, h2, h3, h4, g1, and g2.

f. Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_364.png)

g. Calculate the estimated effective <sup>240</sup>Pu mass (m’):

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_365.png)

9 if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_366.png)

calculate the estimated total neutron source rate from fission

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_367.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_368.png)

then set m = m’, and repeat from step 3.

10. Let the values and errors from the solution of the standard multiplicity equations be M0, σ(M0), α0, σ(α0), m0, and 
σ(m0) for the multiplication, alpha, and effective 240Pu mass, respectively. Then set

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_369.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_370.png)

and

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_371.png)

where M, α, and m are the corresponding values obtained from the dual energy multiplicity equations.

# Multiplicity Assay with Known Alpha
This method assumes that the detection efficiency is unknown, but that the materials are pure such that the alpha value calculated from the isotopic values is correct. The point model multiplicity assay equations [19] given in the section “Conventional Multiplicity Assay” are solved from the efficiency, multiplication, and 240Pu effective mass. The point model multiplicity equations are rewritten in the form:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_372.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_373.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_374.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_375.png)

Eliminating m and ε from these equations gives a quadratic equation for M:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_376.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_377.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_378.png)

The solutions for the multiplication are solved with the quadratic equation:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_379.png)

where M+ and M- are the two solutions.

Then the two solutions for the efficiency and <sup>240</sup>Pu effective mass are:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_380.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_381.png)

The solution with valid ranges for the M, ε, and m is chosen as the answer. The ranges are:

M > 1,

0 < ε < 1,

m > 0.

For cases in which there are two valid solutions, the solution with the efficiency closest to the reported efficiency of the counter will be chosen. Also, it is possible to have cases where there will be no solutions. These may occur when the alpha value is significantly different then the alpha value calculated from the isotopic values. In this case the initial assumptions are violated and the solutions are not valid.

The calculation of the errors is very complicated. To simplify the analysis, only the triples rate will be assumed to contribute to the error. The quadratic equation for the multiplication is rewritten in the form: 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_382.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_383.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_384.png)

The error in M due only to T is:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_385.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_386.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_387.png)

The error in ε is:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_388.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_389.png)

The error in m is:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_390.png)

# Known Alpha Assay

where the symbols are defined in the section “Conventional Multiplicity Assay.” If α is known, eliminating m from these equations produces an equation for M:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_391.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_392.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_393.png)

where ρ0 is the doubles/singles ratio for a non multiplying sample containing only <sup>240</sup>Pu. Although, theoretically,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_395.png)

ρ0 is not restricted to this value, but is entered as one of the known alpha calibration parameters.
Solving the quadratic equation for M gives

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_396.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_397.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_398.png)

The multiplication corrected doubles rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_399.png)

and the calibration curve is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_400.png)

where a<sub>kα</sub> and b<sub>kα</sub>  are calibration constants. Theoretically,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_403.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_404.png)

but ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_402.png) is usually obtained by least squares fitting, using multiplication corrected doubles rate vs effective <sup>240</sup>Pu mass for a series of pure plutonium standards.

Neglecting the correlation between S and D, the error of the multiplication corrected coincidence rate is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_406.png)

An estimate of the error of α is presently not included in the calculation of the error of D<sub>c</sub>.

The multiplication corrected calibration curve

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_407.png)= ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_401.png) + ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_402.png) m

is solved for effective 240Pu mass and error as shown in the section “Conventional Calibration Curve Assay.”
### Heavy Metal Correction
For the measurement of MOX fuel assemblies a heavy metal correction can be applied to the measured singles and doubles rates. 

where HMfactor and HMref are empirically determined values from fits to data and g is the declared heavy metal content per unit length which includes the uranium and plutonium mass. This correction factor is then applied to the singles and doubles rate as follows:

S'=KS

These corrected singles and doubles rates are then applied to the known alpha assay as described above.

# Known Multiplication Assay
This method assumes that alpha is unknown, but that the multiplication is a known function of the effective 239Pu mass. Presently, only a quadratic dependence of multiplication on effective 239Pu mass is supported and no error analysis is done. Eliminating alpha from the point model equations for the singles and doubles rates from the section “Conventional Multiplicity Assay” gives:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_408.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_409.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_410.png)= = effective <sup>239</sup>Pu mass

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_411.png) = calibration parameters

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_412.png)

and where the other symbols are defined in the section “Conventional Multiplicity Assay.” The factor kM is a function of the isotopic composition only, so the known multiplicity equation can be solved for effective <sup>239</sup>Pu mass using Newton’s method as follows:

1. Set z=0

2. Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_415.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_416.png)

3. Set

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_417.png)

4. if

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_418.png)

set ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_419.png) and go to step 2.
After the effective <sup>239</sup>Pu mass is obtained,

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_420.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_421.png)

# Active Multiplicity Assay
Active multiplicity assay uses the measured doubles and triples rates to determine the neutron leakage multiplication of uranium samples. It does not presently determine the 235U mass in the sample. In an active system the doubles (D) and triples (T) rates are given by the point model equations [30]:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_422.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_423.png)

F = <sup>235</sup>U fission rate

ε = neutron detection efficiency

M = neutron multiplication

f<sub>d</sub>, f<sub>t</sub> = doubles and triples gate fractions, respectively

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_425.png)=  first, second, and third factorial moments of the neutron
multiplicity distribution from the fission of <sup>235</sup>U induced by thermal neutrons (defaults = 2.414, 4.638, and 6.818, respectively [9])

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_426.png)

Eliminating F from the equations for D and T produces the following equation for the neutron multiplication:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_427.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_428.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_429.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_430.png)

The cubic equation for M is solved by iteration as follows:

a) Set M = 3

b) Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_431.png)

c) If

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_432.png)

set M = z and repeat from step b).

# Add-a-Source Assay
Add-a-source assay is the same as calibration curve assay except that the doubles rate is multiplied by an add-a-source correction factor obtained from the <sup>252</sup>Cf add-a-source measurements. The add-a-source correction factor is [26]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_433.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_434.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_435.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_436.png)= calculated doubles rate for the add-a-source with an empty drum on the
measurement date

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_437.png)= doubles rate measured for the add-a-source plus the assay drum

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_438.png)= doubles rate measured for the assay drum without the add-a-source

The accidentals/singles and outlier tests are done for all measurements. Background is subtracted and the count rates are normalized.

The calculated add-a-source doubles rate for an empty drum on the measurement date is 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_439.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_440.png)= initial (reference) doubles rate for the add-a-source with empty drum

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_441.png)

The initial add-a-source doubles rate is the average of the doubles rates for up to 20 positions:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_442.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_443.png)= number of add-a-source positions

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_444.png) = initial (reference) add-a-source doubles rate for the i-th position.

Similarly, the doubles rate for the drum plus the add-a-source is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_445.png) 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_446.png) 


where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_447.png) = background subtracted doubles rate and error for the i-th position
for the add-a-source plus the assay drum.

The background error is ignored in the calculation of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_448.png), which is always the sample standard deviation of the doubles rate measured at position i for the add-a-source plus assay drum.

The measured net add-a-source doubles rate for the i-th position is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_449.png)

and the error is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_450.png)

The calculated empty drum add-a-source doubles rate for the i-th position at the time of measurement is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_451.png)

so the ratio of the calculated empty drum to measured net doubles rates at the i-th position is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_452.png)

the error of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_453.png) is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_454.png)

The error of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_455.png) is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_456.png)

The doubles rate and error for the calibration curve assay are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_457.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_458.png)

respectively.

# Truncated Multiplicity Assay
The probabilities of obtaining 0, 1, or 2 real (correlated) pulses in the real-plus-accidental gate are [28]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_459.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_460.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_461.png)

respectively, where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_462.png)+ and ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_463.png) are the measured number of events with multiplicity n in the real-plus-accidental and accidental gates, respectively. The measured rates for the occurrence of real multiplicities of 0, 1, or 2 in the real-plus-accidental gate are called the measured zeros rate (Mm0), ones rate (M<sub>m1</sub>), and twos rate (M<sub>m2</sub>), respectively:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_464.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_465.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_466.png)

and t<sub>m</sub> is the measurement time.
Deadtime corrections are not done for truncated multiplicity analysis. Approximate errors are calculated for the zeros, ones, and twos rates. If theoretical standard deviations are selected, the following equations are used; otherwise, the sample standard deviations are calculated. The zeros rate error is approximated by weighting the singles rate error by the zeros/singles ratio:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_467.png)

where C<sub>S</sub> is the singles count and t<sub>m</sub> is the measurement time. The ones rate error and twos rate error are calculated from the multiplicity distributions assuming that the multiplicity counts are Poisson distributed and uncorrelated and that the singles rate error is negligible. Then from the equations above for M<sub>m1</sub> and M<sub>m2</sub>

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_469.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_470.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_471.png)

For assay measurements, the measured singles, zeros, ones, and twos rates for an item are corrected for background as follows:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_472.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_473.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_474.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_475.png)


where S, M<sub>0</sub>, M<sub>1</sub>, and M<sub>2</sub> are the background corrected rates and the superscripts item and bkgd refer to the item plus background rates and the background rates, respectively. The corresponding errors are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_476.png)

and likewise for M<sub>0</sub>, M<sub>1</sub>, and M<sub>2</sub>.

The real gate multiplicity probabilities for the spontaneous fission of <sup>240</sup>Pu are [28]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_477.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_478.png)

where 

ε = neutron detection efficiency

f<sub>d</sub> = doubles gate fraction 

s<sub>n</sub> = probability of multiplicity n from the spontaneous fission of <sup>240</sup>Pu [24]:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_481.png)

### Truncated multiplicity assay with add-a-source
When truncated multiplicity is used in an add-a-source system, the ones rate is multiplied by a weighting factor to produce the doubles rate (D) used in the add-a-source calibration curve. Theoretically, the weighting factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_482.png)

but w<sub>aas</sub> is not restricted to this value; rather, it is an add-a-source calibration parameter (default = 1.2). The weighting factor does not have an assigned error, so

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_484.png)

The doubles rate derived from the ones rate is used for add-a-source analysis only when this doubles rate is below a threshold value called the “Truncated multiplicity doubles rate upper limit” (default = 100 counts/s). For doubles rates above this value, the standard add-a-source analysis is done.
### Assay calculation: unknown efficiency
This is the same as the assay calculation with known efficiency, except that the efficiency is determined from the measured twos/ones ratio. Let

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_492.png) = measured efficiency

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_493.png)

then ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_492.png) is obtained by iteration using Newton’s method:

1. Set ε = 0.5

2. Calculate

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_494.png)

and 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_495.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_496.png) is a truncated multiplicity calibration parameter (default = 1) that doesn’t have an assigned error.

3. Set ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_497.png)

4. if ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_498.png)
 set

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_499.png)

and go to step 2

Then the assay effective <sup>240</sup>Pu mass is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_500.png)

and the value of alpha is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_501.png)

For typical multiplicity detector parameters, numerical studies show that to within about 20%

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_502.png)

Because the error of M2dominates the error of ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_503.png), the approximate error for ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_504.png) is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_505.png)

Similarly, the approximate error of alpha is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_506.png)

# Plutonium Assay Mass
Plutonium assay mass is calculated from the effective 240Pu mass and the plutonium isotopic composition:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_507.png)

where

m<sub>240e</sub> = effective <sup>240</sup>Pu mass

and the effective <sup>240</sup>Pu mass fraction is [20]

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_508.png)

where

f<sub>i</sub> = mass of plutonium isotope i as a fraction of total plutonium mass.
If the plutonium assay mass is not between the upper and lower mass limits in the calibration parameter set, then a warning message is generated.

The plutonium mass error is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_509.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_510.png) = standard deviation of
m<sub>240e</sub>

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_511.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_512.png) = standard deviation of mass fraction of plutonium isotope i

All calibration parameter sets (except for truncated multiplicity) have a calibration parameter labeled “Sigma(x) (%)” (default = 0), which is used to account for sources of error beyond counting statistics errors and calibration errors. The extra mass error is combined quadratically with the plutonium mass error above to produce the final plutonium assay mass error:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_513.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_514.png) = Sigma(x) (%) = extra error as percent of
m<sub>Pu</sub>
# LWR Fuel Collar Assay
The assay of light water reactor (LWR) fuel using the LWR collar detector is performed as described in Ref. 31. The calibration equation is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_515.png)

where m<sub>235</sub> is the <sup>235</sup>U mass per unit length of fuel, a and b are calibration parameters, and D<sub>c</sub> is the corrected doubles rate:

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_516.png)

where D is the measured doubles rate and where the k<sub>i</sub> are correction factors described below. In this section all rates are corrected for deadtime and background. The calibration equation is solved for m<sub>235</sub> as shown in the section “Conventional Calibration Curve Assay.”
The six correction factors are:

k0             americium-lithium (AmLi) source yield factor

k1             efficiency factor

k2             detector response factor

k3             poison factor

k4             uranium factor

k5             miscellaneous effects factor

The source yield factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_517.png)

where
Δ<sub>t1</sub> = assay measurement date - calibration date

T<sub>1/2</sub> = <sup>241</sup>Am half life (433.6 years)


where

Y = neutron yield of the AmLi source used for the measurement (applied source)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_518.png)

Y<Sub>MRC95</sub> = neutron yield of the reference AmLi source MCR95
The relative yields r<sub>y</sub> for a number of sources are listed in Table II of Ref. 31.
The standard deviation of k<sub>0</sub> is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_519.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_525.png)

and ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_526.png) 
is obtained from the normalization measurement; the measurement of MRC95
used to obtain the relative source yield is not the same measurement used to obtain the reference 
MRC95 singles rate for normalization measurements.

If

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_527.png)

where p<sub>collar</sub> is the acceptance limit for the collar normalization measurement in percent, then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_528.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_529.png)


The detector response factor k<sub>2</sub> is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_530.png)

where
D<sub>ref_collar</sub> = doubles rate for the reference collar on the cross calibration date with the
reference fuel assembly.
and


D<sub>applied_collar</sub> = doubles rate for the applied collar on the cross calibration date with the 
reference fuel assembly.

The standard deviation of k2 is estimated to be

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_531.png)


The detector response factors for a number of collars are listed for BWR and PWR
assemblies with and without cadmium liners in Tables XII-XV in Ref. 31.

The poison factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_532.png)


where

n<sub>poison</sub>                      =         number of poison rods in the assay fuel assembly 

N<sub>ref</sub>              =         total number of rods in the reference fuel assembly 

N<sub>assay </sub>         =         total number of rods in the assay fuel assembly

A<sub>c</sub>, B<sub>c</sub>, C<sub>c</sub>  = calibration constants

λ<sub>a</sub>  =         poison absorption factor (also a calibration constant)

G                     =         weight percent gadolinium in the poison rods

E<sub>en</sub>                         =         weight percent 235U enrichment of the fuel

The standard deviation of k<sub>3</sub> is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_533.png)
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_534.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_535.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_536.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_537.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_538.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_539.png)


The enrichment is calculated from

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_540.png)


where mU<sub>235</sub> and mU<sub>238</sub> are the declared masses of <sup>235</sup>U and <sup>238</sup>U in the fuel, respectively.

Then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_541.png)

where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_542.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_543.png)

The poison absorption factor λa does not have an assigned error; the other errors in the poison correction factor are quantities entered with the calibration parameters or with assay item data.

The uranium factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_544.png)

where
m<sub>U</sub>                            =         total uranium mass (g)
L<sub>fuel</sub>                          =         fuel length (cm)
D<sub>c</sub>, E<sub>c</sub>                     =         calibration constants

The total uranium mass and standard deviation are calculated from

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_545.png)

and 

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_546.png)

respectively.

The standard deviation of k<sub>4</sub> is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_547.png)

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_548.png)

where

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_549.png)

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_550.png)

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_551.png)

 ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_552.png)

The errors needed for the uranium correction factor error calculation are quantities entered with the calibration parameters or with assay item data.

The miscellaneous effects factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_553.png)

where ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_554.png) is the factor for the i-th effect and Neffects is the number of effects.
The standard deviation of k<sub>5</sub> is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_555.png)

The total collar correction factor is

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_556.png)

For the calculation of the error of kcollar, the normalization measurement date is set equal to the assay date: 

Δt<sub>2</sub> = assay measurement date – AmLi source MRC95 reference date

this simplifies database operations in the INCC code and has zero or negligible effect on the error in practical 
situations.

Let

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_557.png)

then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_558.png)
 
where

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_559.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_560.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_561.png)

However, if

k<sub>1</sub>=1

and

σ(k<sub>1</sub>)

then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_562.png)

The standard deviation of k<sub>collar</sub> is then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_563.png)


![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_564.png)

where 

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_565.png)

where
 
![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_566.png)

The standard deviation of the corrected doubles rate Dc is then

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_567.png)

where σ(D) is the standard deviation of the measured doubles rate.
The assay <sup>235</sup>U mass per unit length of fuel and the standard deviation (m<sub>235</sub> and )(<sup>235</sup>mσ) are then obtained from Dc and )(σD<sub>c</sub>) as shown in the section “Conventional Calibration Curve Assay.”

The total assay <sup>235</sup>U mass ![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_571.png) is
calculated from

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_572.png)

the standard deviation is calculated as

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_573.png)

where the weak correlation between m235 and Lfuel through the uranium correction factor k<sub>4</sub> is ignored as insignificant in practical situations.

Finally, the declared minus assay mass difference and standard deviation are

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_574.png)

and

![](https://github.com/hnordquist/INCC6/blob/master/Help/ImagesExt/image9_575.png)

where the weak correlation between mu<sub>235</sub> and m<sup>total</sup><sub>235</sub> through the poison correction factor k<sub>3</sub> and the uranium correction factor k<sub>4</sub> is ignored as insignificant in practical situations. Because the k<sub>3</sub> and k<sub>4</sub> correction factors are insensitive to the <sup>235</sup>U mass, the assay solution for m<sup>total</sup><sub>235</sub> is not iterated

# Table of Symbols
The following symbols are used in more than one section of this document and are not necessarily defined in each section.

A       =                    deadtime coefficient for the singles and doubles rates

B   =                        deadtime coefficient for the singles and doubles rates

C =                          deadtime coefficient for the triples rate

C<sub>A</sub> =                                     accidental coincidence counts

C<sub>R+A</sub>=                                 real-plus-accidental coincidence counts 

C<sub>S</sub>       =     singles counts (totals) counts 

C<sub>X1</sub>   = counts in 1st auxiliary scaler

C<sub>X2</sub>=                                    counts in 2nd auxiliary scaler



R<sup>R+A</sup><sub>n</sub>=     real-plus-accidental coincidence counts with multiplicity n


C<sup>A</sup><sub>n</sub> = accidental coincidence counts with multiplicity n

D = doubles rate corrected for deadtime, background and normalization

D<sub>b</sub> = doubles rate corrected for deadtime and background

D<sub>d</sub> = doubles rate corrected for deadtime

D<sub>m</sub> = measured doubles rate (no corrections)

F<sub>0</sub> = 240Pu spontaneous fission neutrons per second per gram of 240Pu

f<sub>240e</sub> = mass of effective <sup>240</sup>Pu as a fraction of plutonium mass

f<sub>d</sub> = doubles gate fraction

f<sup>theor</sup><sub>d</sub> = theoretical doubles gate fraction

f<sub>i</sub> = mass of plutonium isotope i as a fraction of plutonium mass

f<sub>t</sub> = triples gate fraction

G =coincidence gate length

K =normalization constant

m =effective <sup>240</sup>Pu mass (short notation)

M =neutron multiplication

m<sub>239e</sub> =effective <sup>239</sup>Pu mass

m<sub>240e</sub> =effective <sup>240</sup>Pu mass

m<sub>Pu</sub>= total plutonium mass

S =singles rates corrected for deadtime, background and normalization

S<sub>b</sub> =singles rate corrected for deadtime and background

S<sub>d</sub> =singles rate corrected for deadtime

S<sub>m</sub> =measured singles rate (no corrections)


T = triples rates corrected for deadtime, background, and normalization

T<sub>1/2</sub> = half life

T<sub>b</sub> = triples rate corrected for deadtime and background

T<sub>d</sub> = triples rate corrected for deadtime

t<sub>m</sub> = measurement time in seconds

T<sub>m</sub> = measured triples rate (no corrections)

V<sub>sdt</sub> = singles, doubles, and triples multiplicity error matrix with deadtime,
background and normalization corrections

V<sup>sd</sup><sub>dt</sub>  = singles, doubles, and triples multiplicity error matrix with deadtime and
background corrections

α = alpha value [ratio of (α,n) to spontaneous fission neutrons]

αn = multiplicity deadtime coefficient for multiplicity n

βn = multiplicity deadtime coefficient for multiplicity n

δmult  = multiplicity deadtime

Δt  = time difference

ε = neutron detection efficiency

ν<sub>s1</sub>, ν<sub>s2</sub>, ν<sub>s3</sub> = , 2nd, and 3rd factorial moments of the neutron emission multiplicity

distribution for the spontaneous fission of <sup>240</sup>Pu

ν<sub>i1</sub>, ν<sub>i2</sub>, ν<sub>i3</sub> = , 2nd, and 3rd factorial moments of the neutron emission multiplicity

distribution for the neutron induced fission of <sup>239</sup>Pu

σ(x) = standard deviation of x

σx = standard deviation of x (short notation)