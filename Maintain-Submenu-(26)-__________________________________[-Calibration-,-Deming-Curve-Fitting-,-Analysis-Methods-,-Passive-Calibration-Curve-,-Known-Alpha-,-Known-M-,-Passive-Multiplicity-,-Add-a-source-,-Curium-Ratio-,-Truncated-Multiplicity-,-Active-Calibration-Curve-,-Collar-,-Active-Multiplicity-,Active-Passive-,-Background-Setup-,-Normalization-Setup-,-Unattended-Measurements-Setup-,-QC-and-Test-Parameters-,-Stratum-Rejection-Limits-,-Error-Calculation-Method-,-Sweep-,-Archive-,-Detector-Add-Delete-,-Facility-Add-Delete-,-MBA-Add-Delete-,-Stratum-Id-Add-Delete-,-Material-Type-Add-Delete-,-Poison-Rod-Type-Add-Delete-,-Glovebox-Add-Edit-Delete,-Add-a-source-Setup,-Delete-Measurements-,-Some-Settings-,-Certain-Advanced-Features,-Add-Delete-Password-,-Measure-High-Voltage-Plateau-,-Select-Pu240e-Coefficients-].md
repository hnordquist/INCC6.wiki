# Maintain Submenu
The Maintain submenu is only available in Maintenance mode. It contains options for setting up calibration, background, normalization, QC and test parameters, stratum rejection limits, error calculation method, archive parameters and add-a-source parameters. It also provides the ability to add and delete detectors, facilities, material balance areas, strata, material types, poison rod types and gloveboxes. Finally, it provides a way of deleting unwanted measurements from the database.
# Calibration
Calibration contains calibration parameter edit options for each analysis method, and an option to call the Deming Curve Fitting program to calculate and automatically store calibration parameters in the INCC database.
# Deming Curve Fitting
To use this feature, select Maintain | Calibration | Deming Curve Fitting. You can fit your calibration data with the Deming least squares fitting program starting from this dialog box. First select the material type and the analysis method for which you want to obtain calibration parameters. If you want to verify items of a certain type using more than one analysis method, you must determine the calibration parameters for each analysis method separately. Calibration for multiplicity, active/passive, or known multiplication analysis is more complex than fitting a curve, and cannot be done within this program.
After you select the "OK" button you will get a list of calibration measurement data sets for the material type and analysis method you chose. Select the data sets you want to include in the least squares fit and then select the "OK" button. This program will now start the Deming least squares fitting program and load your data sets. Do the least squares fit using a function appropriate for the selected analysis method. See the Deming user's manual or Deming online help for information on the Deming code. When you are finished with the Deming fit, the calibration parameters will be automatically installed in the INCC database, and you will be returned to this program. You can check the results by selecting your analysis method under Maintain | Calibration and then selecting your material type. The calibration parameters obtained from the Deming program should be displayed in the dialog box.
# Analysis Methods
To use this feature, select Maintain | Calibration | Analysis Methods. A set of verification measurement data can be analyzed with many different analysis methods. Seven passive methods (calibration curve, known alpha, known M, multiplicity, add-a-source, curium ratio and truncated multiplicity) and four active methods (calibration curve, collar, multiplicity and active/passive) are provided. For each material type that you will verify, select the analysis methods you want to use by clicking in their boxes. Except for the collar analysis method, any material type can be analyzed with one or more analysis methods. You will get as many results sets as you have selected analysis methods. For passive verification measurements there is an automatic comparison of different analysis methods when two or more have been selected. The accepted verification result will be the “normal” method unless the result from the “backup” method differs by more than n standard deviations from the normal method, where n is a test parameter that can be set by selecting Maintain | QC and Test Parameters. If the two methods differ by more than the test limit then the backup result is accepted. The accepted result will be highlighted. If a user selects two or more passive analysis methods an additional dialog box will be displayed for the user to select one “normal” and one “backup” analysis method.
## For each material type and analysis method you select, you must enter appropriate calibration parameters under Maintain | Calibration in the main menu.
# Passive Calibration Curve
To use this analysis method select Maintain | Calibration | Passive Calibration Curve. There is a calibration parameter set for each material type. A set consists of the upper and lower mass limits, the curve type, the coefficients, the variances, the covariances, and an extra error term (sigma x).

### The curve types are:
      1. D = a + bm + cm^2 + dm^3

      2. D = am^b

      3. D = am / (1 + bm)

      4. D = a (1 - e^-bm)

Where D is the doubles rate, m is the mass of effective <sup>240</sup>Pu or 235U, and a, b, c, and d are calibration coefficients.

You can enter the parameters from the keyboard or use the Deming code to enter the parameters automatically. The extra error term (sigma x) is always zero unless you change it from the keyboard. This error is used to account for extra error sources, for example, error sources not accounted for by the curve fitting process. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.
The polynomial curve type can have more than one solution for a specified doubles rate. In this case the software selects the smallest mass that is within the upper and lower mass limits. If there is no solution within the mass limits, then the software selects the smallest positive mass. If there is no positive mass, then the least negative mass is selected.

There are also two heavy metal correction parameters for MOX "collar" measurements and a checkbox to enable these parameters which are usually not used. The correction factor is applied to the doubles as follows:

    K4 = 1 + heavy metal weighting factor * (heavy metal reference – declared heavy metal content)

Where:

Declared heavy metal content = (declared Pu + declared U) / declared length
Then:

    Doubles = K4 * doubles
    Doubles error = K4 * doubles error

The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Known Alpha
To use this analysis method select Maintain | Calibration | Known Alpha. There is a calibration parameter set for each material type. A set consists of the alpha weight, the rho-zero value, the extra error term (sigma x), and the coefficients a and b, their variances and covariance:
   
   D = a + bm

Where D is the doubles rate corrected for multiplication and m is the effective <sup>240</sup> Pu mass.

The alpha value is the ratio of neutrons from (alpha, n) reactions to neutrons from spontaneous fissions. For pure plutonium metal, alpha is zero because there are no (alpha, n) reactions. For pure plutonium oxide, alpha can be calculated from the plutonium isotopic composition because the (alpha, n) yield for oxygen is known for each of the plutonium isotopes. This calculation is performed by the software. The alpha value used for the multiplication-correction calculation is the alpha value for pure plutonium oxide multiplied by a weighting factor called the alpha weight. For pure plutonium metal the alpha weight is zero, For pure plutonium oxide, the alpha weight is one. If items have uniform impurities that change the alpha value for pure oxide by a known amount, the alpha value for these items can be calculated by using the appropriate alpha weight.

Rho-zero is the ratio of the doubles to singles rates times (1 + α) for a non multiplying item of <sup>240</sup>Pu. Rho-zero is used as a reference value for the multiplication correction calculation. It depends on the detector parameters. Get the recommended value for rho-zero from the user's manual for the detector.

You can enter the calibration coefficients a and b and their variances and covariance from the keyboard or use the Deming code to enter the values automatically. The alpha weight, rho-zero, and the extra error term (sigma x) must be entered from the keyboard. The extra error term (sigma x) is always zero unless you change it from the keyboard. This error is used to account for extra error sources, for example, error sources not accounted for by the curve fitting process. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.

The constant k is used in the equation that determines the neutron multiplication. It depends on the moments of the spontaneous fission neutron distributions of <sup>240</sup>Pu and on the induced fission neutron distributions of 239Pu. The default value is 2.166.

There are two heavy metal correction parameters for MOX "collar" measurements, and a radio button to enable these parameters which are usually not used. The correction factor is applied to the singles and doubles as follows:

     K4 = 1 + heavy metal weighting factor * (heavy metal reference – declared heavy metal content)
Where:

     Declared heavy metal content = (declared Pu + declared U) / declared length

Then:

    Singles = sqrt (K4) * singles

    Singles error = sqrt (K4) * singles error

    Doubles = K4 * doubles

    Doubles error = K4 * doubles error

There are two moisture correction algorithms implemented in the known-alpha analysis. One method applies a correction to the calculated “dry” alpha and the other method applies a correction to the multiplication corrected doubles rate (i.e., the mass).
Moisture Correction #1. There is a set of calibration coefficients for a moisture correction on alpha, and a radio button is available to enable these (infrequently used) parameters. The ring ratio (RR) is used to calculate a correction (CF) to the dry alpha calculated from isotopics:

    RR = inner ring / outer ring
where:

    inner ring = 1st scaler rate
    outer ring = singles rate

The curve types that can be used for calculating the correction factor are:

    1. RR = a + b * CF + c * CF^2 + d * CF^3
    2. RR = a * CF^b
    3. RR = a * CF / (1 + b * CF) 4. RR = a (1 - e^-b* CF)
    4. RR = a (1 - e^-b* CF)

    wet alpha = dry alpha * CF

The wet alpha is then used in the standard known alpha analysis.

Moisture Correction #2. Alternatively, the same set of calibration coefficients can be used for a moisture correction on the multiplication corrected doubles rate, and a radio button is available to enable these (infrequently used) parameters. The ring ratio (RR) is used to calculate a correction (CF) to the multiplication corrected doubles rate:

    RR = inner ring / outer ring

where:

    inner ring = 1st scaler rate
    outer ring = singles rate

The curve types that can be used for calculating the correction factor are:

    1. RR = a + b * CF + c * CF^2 + d * CF^3

    2. RR = a * CF^b

    3. RR = a * CF / (1 + b * CF)

    4. RR = a (1 - e^-b* CF)

    moisture corrected Dc = Dc * CF

The moisture corrected Dc is then used in the multiplication corrected calibration curve to determine the effective <sup>240</sup>Pu mass.

The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Known M