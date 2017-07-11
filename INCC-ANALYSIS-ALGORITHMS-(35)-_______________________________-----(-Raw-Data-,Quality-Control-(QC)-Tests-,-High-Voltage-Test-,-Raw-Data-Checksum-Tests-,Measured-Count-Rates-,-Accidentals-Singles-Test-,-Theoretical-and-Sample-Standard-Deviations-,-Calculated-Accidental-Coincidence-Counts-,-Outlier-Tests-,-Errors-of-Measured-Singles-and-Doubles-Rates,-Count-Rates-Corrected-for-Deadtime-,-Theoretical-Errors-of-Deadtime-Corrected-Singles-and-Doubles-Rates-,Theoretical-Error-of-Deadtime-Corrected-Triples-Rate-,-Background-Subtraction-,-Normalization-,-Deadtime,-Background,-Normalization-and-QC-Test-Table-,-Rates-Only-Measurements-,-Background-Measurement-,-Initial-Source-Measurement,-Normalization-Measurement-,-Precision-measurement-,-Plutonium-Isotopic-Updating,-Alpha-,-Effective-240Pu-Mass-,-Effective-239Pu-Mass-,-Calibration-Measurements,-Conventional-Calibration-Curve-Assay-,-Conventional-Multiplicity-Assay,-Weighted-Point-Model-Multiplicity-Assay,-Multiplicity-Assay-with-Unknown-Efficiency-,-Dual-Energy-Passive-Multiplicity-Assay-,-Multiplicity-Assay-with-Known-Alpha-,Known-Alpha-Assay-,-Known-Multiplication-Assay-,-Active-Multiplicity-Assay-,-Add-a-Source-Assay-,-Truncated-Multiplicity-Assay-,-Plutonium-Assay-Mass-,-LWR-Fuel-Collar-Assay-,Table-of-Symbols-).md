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
