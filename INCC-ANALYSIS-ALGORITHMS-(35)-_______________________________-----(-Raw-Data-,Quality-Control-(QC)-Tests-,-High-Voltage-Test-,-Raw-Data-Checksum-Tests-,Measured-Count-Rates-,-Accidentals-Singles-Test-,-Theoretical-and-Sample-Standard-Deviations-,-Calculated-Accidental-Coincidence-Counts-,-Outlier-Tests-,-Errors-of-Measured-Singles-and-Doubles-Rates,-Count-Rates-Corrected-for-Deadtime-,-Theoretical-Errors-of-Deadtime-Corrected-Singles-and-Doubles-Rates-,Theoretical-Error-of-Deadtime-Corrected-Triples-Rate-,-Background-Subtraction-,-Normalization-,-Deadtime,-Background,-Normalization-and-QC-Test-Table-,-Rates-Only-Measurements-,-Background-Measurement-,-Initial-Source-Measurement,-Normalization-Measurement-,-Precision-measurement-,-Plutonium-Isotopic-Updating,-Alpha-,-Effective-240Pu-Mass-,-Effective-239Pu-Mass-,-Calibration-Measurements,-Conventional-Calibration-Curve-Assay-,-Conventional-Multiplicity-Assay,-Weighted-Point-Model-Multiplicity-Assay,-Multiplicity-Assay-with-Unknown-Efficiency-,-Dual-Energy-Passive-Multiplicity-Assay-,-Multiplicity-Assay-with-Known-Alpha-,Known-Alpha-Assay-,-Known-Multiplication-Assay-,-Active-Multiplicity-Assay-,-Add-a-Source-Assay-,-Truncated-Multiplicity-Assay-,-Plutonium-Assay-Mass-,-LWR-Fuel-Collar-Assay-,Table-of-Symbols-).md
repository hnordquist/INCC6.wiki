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
