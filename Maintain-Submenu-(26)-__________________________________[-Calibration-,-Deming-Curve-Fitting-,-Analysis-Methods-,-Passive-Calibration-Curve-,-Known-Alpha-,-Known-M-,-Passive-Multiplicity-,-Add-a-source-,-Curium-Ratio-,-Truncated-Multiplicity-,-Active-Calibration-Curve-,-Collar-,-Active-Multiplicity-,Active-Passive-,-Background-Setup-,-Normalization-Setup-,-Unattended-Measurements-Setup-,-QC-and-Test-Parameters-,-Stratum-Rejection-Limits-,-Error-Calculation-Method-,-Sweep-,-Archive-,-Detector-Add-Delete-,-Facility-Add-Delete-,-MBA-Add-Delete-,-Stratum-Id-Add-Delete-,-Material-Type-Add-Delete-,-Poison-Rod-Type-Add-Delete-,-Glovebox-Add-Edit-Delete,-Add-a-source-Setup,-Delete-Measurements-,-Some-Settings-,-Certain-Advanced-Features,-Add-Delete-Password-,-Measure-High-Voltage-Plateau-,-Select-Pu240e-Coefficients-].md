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
To use this analysis method select Maintain | Calibration | Known M. There is a calibration parameter set for each material type. A set consists of five nuclear data constants, calibration coefficients b and c, and the excess error, sigma(x). You will probably not need to change the nuclear constants from their default values:
   
Spontaneous fission rate of  <sup>240</sup>Pu (fissions/g/s): 473.5
1st factorial moment of  <sup>240</sup>Pu spontaneous fission neutron distribution: 2.154
2nd factorial moment of  <sup>240</sup>Pu spontaneous fission neutron distribution: 3.789
1st factorial moment of  <sup>239</sup>Pu 2-MeV induced fission neutron distribution: 3.163
2nd factorial moment of  <sup>239</sup>Pu 2-MeV induced fission neutron distribution:8.240

The calibration coefficients b and c relate the neutron multiplication (M) to the effective <sup>239</sup>Pu mass (m) through the calibration equation:
M = 1 + bm + cm^2
All parameters must be entered from the keyboard. The calibration of M versus m must be done outside this program. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.

The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Passive Multiplicity

### To use this analysis method select Maintain | Calibration | Passive Multiplicity.

There are five types of analysis: (1) conventional multiplicity, (2) weighted point model multiplicity, (3) solve for efficiency, (4) dual-energy model, and (5) known alpha. Only one type can be used at a time. Radio buttons are used to make the selection. Conventional multiplicity analysis solves for effective <sup>240</sup>Pu mass, neutron multiplication, and alpha from the singles, doubles, and triples rates using energy-independent, point model equations and using the detection efficiency and gate fractions entered as measurement parameters. The weighted point model multiplicity analysis allows the coefficients of the point model equations to be modified. If the detection efficiency is unknown, but the plutonium mass is very small (e.g., waste measurements in moderated drums), then the neutron multiplication can be neglected and the point-model equations can be solved for effective <sup>240</sup>Pu mass, alpha, and efficiency. The dual-energy model is an extension of the energy independent, point-model equations that uses two neutron energies: one to approximate the average energy of the (alpha,n) neutrons and one for the fission-spectrum neutrons. The known alpha option calculates alpha from isotopics and solves for multiplication, efficiency and <sup>240</sup>Pu effective mass. For this case, the error analysis is simplified by only using the triples error, and ignoring the singles and doubles error.
There is a calibration parameter set for each material type. A set consists of seven nuclear data constants, three calibration coefficients (a, b, c), and the excess error, sigma(x). In addition, for dual-energy analysis, the calibration parameters include a table of energy-dependent values for (1) the detection efficiency for (alpha,n) neutrons, (2) the ratio of the efficiency of the inner ring of 3He tubes to that of the outer ring for (alpha,n) neutrons, and (3) the ratio of the induced-fission probability for (alpha,n) neutrons to that for fission-spectrum neutrons.
You will probably not need to change the nuclear constants from their default values:
Spontaneous fission rate of <sup>240</sup>Pu (fissions/g/s):

1st factorial moment of <sup>240</sup>Pu spontaneous fission neutron distribution: 2.154

2nd factorial moment of <sup>240</sup>Pu spontaneous fission neutron distribution: 3.789

3rd factorial moment of <sup>240</sup>Pu spontaneous fission neutron distribution: 5.211

1st factorial moment of <sup>239</sup>Pu 2-MeV induced fission neutron distribution: 3.163

2nd factorial moment of <sup>239</sup>Pu 2-MeV induced fission neutron distribution: 8.240

3rd factorial moment of <sup>239</sup>Pu 2-MeV induced fission neutron distribution: 17.321

Coefficients a, b, and c determine a correction factor (CF1) for the effective <sup>240</sup>Pu assay mass that depends on the neutron multiplication (M) through the equation:

CF1 = a + b (M - 1) + c (M - 1)^2

For no correction, set a = 1 and b = c = 0.

The efficiency correction factor (ECF) is used to make small adjustments to the detection efficiency for different material types. The value used in the code in passive multiplicity analysis is the product of the detector efficiency (from the Measurement Parameters dialog) multiplied by the ECF. This allows samples with significantly different properties (size, shape, isotopic composition etc.) to be analyzed without changing the detector in INCC. The default value is 1.0.

The known alpha model uses the alpha weight value. The (alpha, n) yield is calculated assuming the plutonium is pure oxide. The alpha weight is a weighting factor that can be used to adjust the calculated yield as needed. For pure oxide alpha weight is 1; for pure metal alpha weight is 0. This parameter is only used for known alpha multiplicity analysis.

All parameters must be entered from the keyboard. The coefficients a, b and c must be determined outside this program. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.

The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Add-a-source
To use this analysis method select Maintain | Calibration | Add-a-source. There is a calibration parameter set for each material type. The parameters for the add-a-source technique consist of parameters for the calibration of the doubles rate versus effective <sup>240</sup>Pu mass and parameters for the add-a-source correction. The parameters for the calibration of doubles rate versus effective <sup>240</sup>Pu mass have the same meaning as those used for the passive calibration curve method. The parameters for the add-a-source correction consist of the number of add-a-source cycles, the add-a-source correction coefficients, the add-a-source reference date, and the add-a-source reference rates.

The add-a-source measurement consists of the measurement of an item followed by the measurement of the item plus the add-a-source located at one to five positions in the assay chamber. The number of positions is set in the dialog box for "CompuMotor Setup" or “PLC Setup” under Maintain | Add-a-source Setup. The add-a-source parameter "Number of cycles" is the number of cycles for the add-a-source at each of the add-a-source positions.

The add-a-source correction factor (cf) for the doubles rate is:

    cf = 1 + a + b*delta + c*delta^2 + d*delta^3

Where a, b, c, and d are calibration coefficients and:
    delta = r - 1

Where r is the ratio of the add-a-source reference doubles rate to the measured add-a-source doubles rate. The calibration coefficients a, b, c, and d must be determined outside this program.
The add-a-source reference doubles rate (D0 average) is the average of the reference doubles rates for up to five add-a-source positions. As you enter the reference doubles rates for the add-a-source positions, the average is displayed. You cannot enter the average directly. The add-a-source reference date (D0 reference date) is the date when the reference doubles rates were measured at the add-a-source positions.
The calibration coefficients for the passive calibration curve can be transferred automatically from the Deming program or can be entered from the keyboard. All add-a-source parameters must be entered from the keyboard. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.
The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Curium Ratio

To use this analysis method select Maintain | Calibration | Curium Ratio. There is a calibration parameter set for each material type. A calibration parameter set consists of the curve type, coefficients, variances, covariances, an extra error term (sigma x), and a button choice for using either single or doubles rates for the analysis.

The curve types are:

    1. D = a + bm + cm^2 + dm^3

    2. D = am^b
    
    3. D = am / (1 + bm)

    4. D = a (1 - e^-bm)

Where D is the count rate (doubles or singles, depending upon the selected button option), m is the mass of <sup>244</sup>curium, and a, b, c, and d are calibration coefficients.
The parameters are entered from the keyboard. The extra error term (sigma x) is always zero unless you change it. This error is used to account for extra error sources, for example, error sources not accounted for by the curve fitting process (errors in the facility supplied curium mass ratios are not entered here). The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the count rate standard deviation.
The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Truncated Multiplicity

The truncated multiplicity analysis method is used for the measurement of very small Pu items when the cosmic ray background interferes with the measurement. Truncated multiplicity analysis uses only the first three multiplicity values (the zeros, ones , and twos) in the multiplicity distributions and thus ignores the higher multiplicities that are produced primarily by cosmic rays; this improves the precision of the assay mass.
To use this analysis method, select Maintain | Calibration | Truncated Multiplicity. Each material type has its own set of parameters. The truncated multiplicity parameters are the two calibration coefficients (a and b) and the choice of analysis methods. The analysis can be done using the known efficiency method, the unknown efficiency method, or both. In the known efficiency method, the efficiency is taken from the measurement parameters for the detector (under Setup | Measurement Parameters). In the unknown efficiency method the efficiency is calculated from the measured twos/ones ratio. If you select both analysis methods, you will get two verification results; the software does not try to select the preferred result. However, if you select truncated multiplicity with other analysis methods, such as passive multiplicity or calibration curve, then only the known efficiency solution from truncated multiplicity analysis is used to determine the primary result.
The calibration coefficient 'a' is a correction factor for the measured ones rate in the known-efficiency solution. Select 'a' so that the assay mass is correct for a small Pu standard. The calibration coefficient 'b' is a correction factor for the measured ones rate in the unknown-efficiency solution. Select 'b' so that the assay mass is correct for a small Pu standard.

# Active Calibration Curve

To use this analysis method select Maintain | Calibration | Active Calibration Curve. There is a calibration parameter set for each material type. A set consists of the curve type, the coefficients, the variances, the covariances, and an extra error term (sigma x).

The curve types are:

    1. D = a + bm + cm^2 + dm^3

    2. D = am^b 

    3. D = am / (1 + bm)

    4. D = a (1 - e^-bm)

Where D is the doubles rate, m is the mass of <sup>235</sup>U, and a, b, c, and d are calibration coefficients.
You can enter the parameters from the keyboard or use the Deming code to enter the parameters automatically. The extra error term (sigma x) is always zero unless you change it from the keyboard. This error is used to account for extra error sources, for example, error sources not accounted for by the curve fitting process. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.
The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Collar

To use this analysis method select Maintain | Calibration | Collar. Select the material type (PWR, BWR, etc.) and the mode [Thermal (no Cd)] or [Fast (Cd)]. Then select the Next button to enter the calibration coefficients. You can set upper and lower mass limits, if desired; after a verification measurement is completed, a warning is given if the assay mass is outside of the mass limits.

A recent enhancement to the Collar Calibration parameters increases the specificity of the poison absorption factor (PAF) for a given poison rod type. Normally, a PAF value is globally associated with a single rod type, and specified in the global Poison Rod Type Add/Delete feature. Specific PAF values may now be assigned to each thermal mode, for a single material type. On the first dialog of the Collar Calibration parameters, a rod type selector is shown. The corresponding PAF for the selected rod type is also shown. To override the default PAF for the selected rod type, enter a new PAF value in the edit box. The new value will be associated with the currently selected detector, material type and thermal mode. On the third dialog, a table entry is provided for entering coefficients for each rod type. The active PAF value for each rod is shown. A new PAF value may be entered from this dialog. These new unique PAF values are used in analyses and retained in measurement results.

The only calibration curve type used for the collar so far is D = am/(1 + bm), where D is the doubles rate, m is the <sup>235</sup>U mass, and a and b are calibration coefficients. You can enter the calibration coefficients and errors from the keyboard or read them from a disk file under File | Get External Data | Initial Data. The extra error term (sigma x) is normally zero. This error is used to account for error sources not accounted for by the curve-fitting process and is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.
The number of calibration rods is the number of rods in the fuel assembly used to determine the calibration parameters.

The poison correction factor k3 has the form:

    k3 = 1 + n * N0 / N * a * [1 - exp(-lambda * poison)] * (b - c * E)

where:
    n = number of poison rods in the measured fuel assembly

    N0 = number of rods in reference fuel assembly

    N = total number of rods in the measured fuel assembly

    lambda = poison absorption factor

    poison = weight-percent poison in the poison rods

    E = <sup>235</sup>U enrichment in percent

    a, b, c = calibration constants

Lambda depends on the type of poison rod. You can enter new poison rod types under Maintain | Poison Rod Type Add/Delete.

    k4 = 1 + a * (b - U)

where:
    U = total uranium mass in grams

    a, b = calibration constants
The uranium mass correction factor k4 has the form:

The extra item correction factor k5 accounts for other sample effects such as protective bagging and cardboard around a fuel assembly. The k5 correction factor can be composed of up to 20 separate factors and their absolute errors which can be enabled on an individual measurement basis. The final k5 correction factor is the product of all the k5 components selected for a particular measurement.

You can find details about collar calibration in the Los Alamos report “Neutron Collar Calibration and Evaluation for Assay of LWR Fuel Assemblies Containing Burnable Neutron Absorbers”, LA-11965-MS (1990). This report gives calibration parameters for PWR and BWR fuel assemblies containing gadolinium poison rods.
You can print all of the collar calibration parameters by clicking on “Print calibration parameters” in either the “Collar Calibration” or “Correction Factors” dialog box.

# Active Multiplicity
### To use this analysis method select Maintain | Calibration | Active Multiplicity.
There is a set of calibration parameters for each material type. For active multiplicity verification the only quantity determined at present is the neutron multiplication; verification <sup>235</sup>U mass is not determined. The neutron multiplication can be determined from the measured triples and doubles rates and six nuclear data constants. You will probably not need to change these constants from their default values:

1st factorial moment of thermal neutron induced fission of <sup>235</sup>U: 2.414

2nd factorial moment of thermal neutron induced fission of <sup>235</sup>U: 4.638

3rd factorial moment of thermal neutron induced fission of <sup>235</sup>U: 6.818

1st factorial moment of fast neutron induced fission of <sup>235</sup>U: 2.637

2nd factorial moment of fast neutron induced fission of <sup>235</sup>U: 5.623

3rd factorial moment of fast neutron induced fission of <sup>235</sup>U: 9.476

The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Active/Passive
### To use this analysis method select Maintain | Calibration | Active/Passive.
The active/passive technique is used for the active verification of items which have a passive neutron yield. At present this technique simply subtracts the passive count rates from the active count rates and calculates the effective 235U mass from the calibration curve.
There is a calibration parameter set for each material type. A set consists of the curve type, the coefficients, the variances, the covariances, and an extra error term (sigma x).

The curve types are:

    1. D = a + bm + cm^2 + dm^3
    2. D = am^b
    3. D = am / (1 + bm)
    4. D = a (1 - e^-bm)

Where D is the doubles rate, m is the mass of effective 240Pu or 235U, and a, b, c, and d are calibration coefficients.
You can enter the parameters from the keyboard or use the Deming code to enter the parameters automatically. The extra error term (sigma x) is always zero unless you change it from the keyboard. This error is used to account for extra error sources, for example, error sources not accounted for by the curve fitting process. The extra error is expressed as percent relative standard deviation; the corresponding mass error is combined quadratically with the mass error calculated from the calibration curve variances and covariances and the doubles rate standard deviation.
The calibration parameters can be printed with the measurement (detector) parameters by selecting the "Print calibration parameters" button.

# Background Setup
You can inspect and change the background count rates under Maintain | Background Setup. The background rates are the passive singles, doubles, and triples rates with errors (room background), the active background singles rate and error (AmLi source background), and the passive and active background rates in scaler 1 and scaler 2 (the extra scalers on the PSR, MSR4, 2150 and AMSR shift-register units). Normally you do not need to use the Background Setup option. After a background measurement has completed, the background rates are automatically stored.
# Normalization Setup
### There are four options under Maintain | Normalization Setup:
    Use Cf252 source doubles rate for normalization test
    Use Cf252 source singles rate for normalization test
    Use AmLi source for normalization test
    Collar normalization test
Normally AmLi is used for normalization measurements with active systems such as the AWCC and Cf252 is used with passive systems such as the HLNC. Normalization measurements with the UNCL are always done with the fourth option. If you select “Use AmLi source for normalization test”, you will get a dialog box with the following items:
    
    AmLi source id
    Normalization constant
    Normalization constant error
    AmLi reference singles rate
    AmLi reference singles date
    Acceptance limit (%)

Enter the id of your AmLi source. The normalization constant and error are initially 1 and 0, respectively. When you make a normalization measurement, the new normalization constant and error are displayed here. You can enter the normalization constant and error from the keyboard here, if necessary for special situations. When you make an initial source measurement with an AmLi source, the singles rate and date are stored as the AmLi reference rate and date and are displayed here. You can enter the reference rate and date from the keyboard, if necessary. The acceptance limit in percent determines whether the result of a normalization measurement is accepted. If the measurement produces a normalization constant that differs from 1 by more than the acceptance limit, then the constant is saved as the new normalization constant; otherwise, the normalization constant is set to 1 and the error is set to 0.

If you select “Use Cf252 source doubles rate for normalization test”, you will get a dialog box with the following items:

    Cf252 source id
    Normalization constant
    Normalization constant error
    Cf252 reference doubles rate
    Cf252 reference doubles rate error
    Cf252 reference doubles date
    Precision limit (%)
    Acceptance limit (std dev)
    Acceptance limit (%)

This is similar to the dialog box for AmLi normalization. The Cf252 reference rate error is included here because the counting-statistics error of the doubles rate is not necessarily negligible. Likewise, a precision limit is included. If an initial source or normalization measurement produces a precision for the doubles rate that is greater (i.e., worse) than the precision limit, then the result is not accepted. There are two acceptance limits. If a normalization measurement produces a normalization constant that differs from 1 by more than the acceptance limit in percent and by more than the acceptance limit in standard deviations, then the constant is saved as the new normalization constant; otherwise, the normalization constant is set to 1 and the error is set to 0. If you are using an add-a-source system, you can use the add-a-source as the normalization source. If you want to do this, check the add-a-source box at the bottom of the window and enter the desired position for the add-a-source during initial-source and normalization measurements.

If you select “Use Cf252 source singles rate for normalization test”, you will get a dialog box with the following items:

    Cf252 source id
    Normalization constant
    Normalization constant error
    Cf252 reference singles rate
    Cf252 reference singles rate error
    Cf252 reference singles date
    Precision limit (%)
    Acceptance limit (std dev)
    Acceptance limit (%)

This is very similar to the dialog box for Cf252 source doubles rate. The only difference is that singles rates are used instead of doubles rates and there is no choice to use add-a-source. This option should only be used if the doubles rates are very low.

    AmLi source id
    Neutron yield relative to MRC-95
    Normalization constant
    Normalization constant error
    MRC-95 reference singles rate
    MRC-95 reference singles date
    Acceptance limit (%)

All the AmLi sources and collars have been cross-calibrated and are referenced to the AmLi source MRC-95. You can use any AmLi source for collar verification if you know its yield relative to MRC-95. Many AmLi relative source yields are listed in Table II of the Los Alamos report “Neutron Collar Calibration and Evaluation for Assay of LWR Fuel Assemblies Containing Burnable Neutron Absorbers”, LA-11965-MS (1990), p. 4. Many reference singles rates and dates for MRC-95 in UNCL detectors are listed in Tables XII-XV of this report [columns “T0 (empty)” and “T0 date”, respectively]. The acceptance limit is the same as described above.

# Unattended Measurements Setup
To use this feature, select Maintain | Unattended Measurements Setup. This will bring up the “Unattended Measurement Parameters” dialog box which is detector dependent. INCC can be used in conjunction with Radiation Review to analyze measurements acquired in unattended mode by either Shift Register Collect or Multi-Instrument Collect. In this case, Radiation Review can send a data matching message to INCC requesting the display of the previously imported verification measurement for the detector specified in the message that most closely matches the requested date and time. If the time difference between the requested date and time and the measurement date and time exceeds (plus or minus) the maximum time in seconds specified by a parameter entered from the “Unattended Measurement Parameters” dialog box, then a message will be displayed indicating no match was found for the requested verification measurement date and time.
When importing measurements from Radiation Review you have the option of being presented with an acquire dialog box for checking and possibly changing parameters as each measurement is imported or you can check the “Auto import” box here and have INCC use whatever parameters were previously entered for the item id of the current measurement. If no item id parameters were previously entered then you will be presented with an acquire dialog box regardless of whether or not the “Auto import” box was checked.
If you select “Collar normalization test”, you will get a dialog box with the following items:
# QC and Test Parameters
To use this feature, select Maintain | QC and Test Parameters. The program performs several quality control tests on the measurement data. One of these is a checksum test that is always applied to multiplicity data to check for internal consistency. There are no test parameters for this test, because exact agreement is required.
When you start a measurement of any type under Acquire, you can select whether or not to use the optional quality control tests. If you use the quality control (QC tests), the program will perform the accidentals/singles test and outlier test.
Measurements normally consist of repeat cycles, for example, 10 cycles of 100 seconds each. The accidentals/singles test compares the singles rate with the accidental coincidence rate at the end of each cycle. If the neutron source rate is constant during the cycle, then, within statistical errors, the accidentals rate should equal the square of the singles rate times the gate length. If the rates do not agree within statistical errors and the quality control tests are turned on, then the cycle is rejected and another is made automatically. The limit of acceptance is set by the parameter "Accidentals/singles test outlier limit (sigma)", which is the limit expressed in standard deviations. The usual limit is 4 standard deviations.
There are two additional limits used by the accidentals/singles test. The first of these is the "Accidentals/singles test rate limit (1/seconds)", which is usually set to 1000 1/second. The accidentals/singles test is not done if the singles rate is below this limit. The reason for this limit is that, at low count rates, room background variations can make the test fail, even though the system is working normally. For the same reason, the test is never done for passive background measurements.  The other additional limit is the "Accidentals/singles test precision limit (%)", which is usually set to 0.1%. If the accidentals and singles rates agree within this limit, the accidentals/singles statistical test is not done and the cycle is accepted. The reason for this limit is that the test can fail for cycles with excellent precision even though the accidentals/singles agreement is satisfactory.
The outlier test compares the results of individual cycles with the average of all the cycles and rejects cycles that fall outside the test limit. Additional cycles are then made automatically, if needed, to replace any rejected cycles. The parameter is "Outlier test limit (sigma)", which is the test limit expressed in standard deviations. The usual limit is 3 standard deviations. For verification measurements, the outlier test is done on the assay mass calculated for each of the cycles. For most other measurements, the outlier test is done on the doubles and triples rates. The outlier test is not done for precision measurements, because the purpose of the precision test is to compare the observed and theoretical standard deviations.
The measurement control chi-squared limit, expressed in percent, determines the upper and lower bounds for the chi-squared test; the limit is the probability that the measured chi-squared value will be between the upper and lower limits in the ideal case where the system is perfectly stable and the theoretical standard deviation is known exactly. The default value for the chi-squared limit is 99%.
To prevent a series of bad measurements from continuing indefinitely, there is a test parameter called "Max # of checksum or accidentals/singles failures", which is normally set to 10. If the number of cycles that fail these tests exceeds the limit, the measurement is stopped and the results are calculated, if possible, from any good cycles in the data set. To effectively disable this test, set this value to a large number, for example 1000.
If two or more passive analysis methods have been selected, then an automatic comparison of the verification results is made. The accepted verification result will be the “normal” analysis method unless it differs from the “backup” method by more than n standard deviations, where n is the “Normal/backup verification test limit (sigma)”.
A comparison of the requested and actual high voltage is made after each cycle to insure that the high voltage has not drifted. If the “High voltage test limit (%)” is exceeded, that cycle is marked as having failed the HV test. The default value is 1 percent. To disable the test, set this value to 1000. It may occasionally be of interest to know what the high voltage is for each cycle. This can be done by setting this parameter to zero which will cause the high voltage to be displayed for every cycle.
A checkbox is provided for disabling consistency tests between shift register and multiplicity data if a multiplicity shift register is being used. These tests should only be turned off (box not checked) for very high counting rates where the multiplicity counter will overflow. The singles rate at which overflow will occur is dependent on gate length, and is approximately 1.5 million singles per second for a gate length of 64 microseconds. A smaller gate length will allow counting at higher rates before overflow occurs. The checksum test is never performed, regardless of whether this box is checked, if an AMSR is being used because fast accidentals will cause the test to fail most of the time.

Two radio buttons are provided for choosing how to calculate the doubles rate. If you choose “Measure accidentals count rates” from the shift register then the following equation is used:
    Doubles rate = ((Reals + Accidentals) - Accidentals) / count time
If you choose “Calculate the accidentals count rates (T^2G)” then the following equation is used:

    Doubles rate = ((Reals + Accidentals) - (singles * singles * gate length)) / count time
If you choose to calculate the accidentals rates then the error analysis will automatically be set to the sample standard deviation method. The default is to use the measured accidentals rates. When the doubles rate is obtained from the calculated accidentals coincidence rate, the doubles rate for a complete measurement is calculated as the average of the doubles rates for the individual cycles and differs slightly from the doubles rate calculated from the summed raw data; this method was chosen because the calculation assumes that the singles rate is constant during the data collection, and this is more likely to be true for each cycle than for the entire measurement.
# Stratum Rejection Limits
To use this feature, select Maintain | Stratum Rejection Limits. For each stratum id you can enter a historical bias, historical random uncertainty and historical systematic uncertainty for the current detector. These values may also be obtained from Stratum Authority disk files by using File | Get External Data | Stratum Authority File. For verification measurements the mass acceptance test is as follows:

Total uncertainty (delta) = sqrt (random^2 + systematic^2)

Then the acceptance range is:

bias - 3 * delta <= ((declared mass - measured mass) / declared mass) <= bias + 3 * delta

If the measured mass is outside this acceptance range, then the measurement will be marked as having failed the quality test on all results displays and printouts and the discrepancy/anomaly flag will be set to “Y” and the delta value will be reported as the relative standard deviation in the PSA/Logsheet output file.
# Error Calculation Method
To use this feature, select Maintain | Error Calculation Method.

There are two choices for calculating the measurement errors that result from counting statistics fluctuations: theoretical standard deviation and sample standard deviation. The theoretical standard deviations are calculated from error models that approximate the true errors; these errors are accurate to within about ±15% and can be calculated from any number of cycles. The sample standard deviations are calculated from the observed scatter of repeated cycles; the accuracy of these errors is determined by the number of cycles. The relative error of the sample standard deviation is 1√(2/n), where n is the number of cycles.
The default selection is theoretical standard deviations. For highly multiplying items, the theoretical error models underestimate the true errors by 50% to 100%, so sample standard deviations are recommended for this kind of material.. If an AMSR is being used then the sample standard deviation is always used regardless of which error method is chosen because the theoretical models will overestimate the errors.

# Sweep
To configure and control the activation of this feature, select Maintain | Sweep. The Sweep Data Feature dialog is displayed. Configure the ‘Sweep’ features and select “OK”.
‘Sweep’ is an automatic backup feature for analysis results. An INCC analysis creates text report using a time and date naming scheme (see Output files - File Naming Conventions below). INCC can also export a complete binary copy of all analysis results for a specific detector. INCC creates a separate file for each analysis which include the original measurement data, the calibration parameters used for the analysis, and the complete analysis results (see Maintain | Transfer Save As/Export for transfer file details). ‘Sweep’, when activated, takes advantage of these two types of INCC output files by automatically copying a text result and a binary transfer file to a user determined location. When activated, ‘Sweep’ will create these copies for each measurement analysis performed.
To activate 'Sweep', select the “Use the Sweep Feature” check box on the Sweep Feature Data dialog. To choose a sweep location, select the “Select Location:” button, and use the presented file dialog to navigate to the desired location, the folder to place the ‘swept’ copies of measurement results. Select “OK” to save the settings and close the dialog. Subsequent measurement analyses will use these ‘Sweep’ settings.

Because both the transfer binary file and the text results files share the same measurement file name and type file suffix, the ‘Sweep’ feature adds the .TXT suffix to the test results file. For example, suppose the ‘Sweep’ location is set to d:\Sweep\helvetii\, and the ‘Sweep’ feature has been activated. A Verification measurement is performed, with results file name 576O5502.VER. The transfer file name will also be 576O5502.VER. The ‘Sweep’ feature simply appends a .txt to the test results file 576O5502.VER.txt. Two files are copied to the sweep location: 576O5502.VER.and 576O5502.VER.txt.

# Archive
To use this feature, select Maintain | Archive.
The Archive dialog box provides the user with the ability to control the number of days before an automatic file archive or automatic file deletion action is taken in each of three cases:

1. For each measurement, ASCII results files are created in the \DATA subdirectory, and then automatically moved to the \DATA\ARCHIVE subdirectory after a specified number of days. The default is 90 days.

2. After the specified number of days, ASCII measurement results files are automatically deleted from both the \DATA subdirectory and the \DATA\ARCHIVE subdirectory. The default is 1000 days.

3. After the specified number of days, measurement results are automatically deleted from the INCC database.. The default is 10000 days, effectively disabling this option.

To effectively disable some or all of these features, simply set the number of days to a very large number. However, automatic archive and deletion prevent the \DATA directory and the database from becoming very large and thus degrading performance.

Warning: INCC and all other applications will be unable to execute if the database becomes so large that it uses all the available hard disk space.

# Detector Add/Delete
To use this feature, select Maintain | Detector Add/Delete. A default detector id of XXXX/XXX/YY is provided with INCC when it is installed. The first four characters are the detector type, for example AWCC, the middle three characters identify the detector, and the last two characters are the configuration id.

To add a new detector, select “Add detector” from the dialog box, and then a dialog box will be displayed for you to type in the new detector (maximum of 11 characters in the form XXXX/XXX/YY) which will be placed in the detector id list. There is a maximum of 100 detectors. The detector type will automatically be converted to all uppercase letters.
To delete a detector, select “Delete detector” from the dialog box, and then a dialog box will be displayed for you to select the detector to be deleted from a drop down list.

# Facility Add/Delete
To use this feature, select Maintain | Facility Add/Delete. A default facility of XXXX is provided with INCC when it is installed.To add a new facility, select “Add facility” from the dialog box, and then a dialog box will be displayed for you to type in the new facility (maximum of 12 characters) and facility description (maximum of 20 characters) which will be placed in the facility list. There is a maximum of 50 facilities. The facility will automatically be converted to all uppercase letters.
To delete a facility, select “Delete facility” from the dialog box, and then a dialog box will be displayed for you to select the facility to be deleted from a drop down list.
#  MBA Add/Delete
To use this feature, select Maintain | MBA Add/Delete. A default Material Balance Area (MBA) of XXXX is provided with INCC when it is installed.
To add a new MBA, select “Add material balance area” from the dialog box, and then a dialog box will be displayed for you to type in the new MBA (maximum of 4 characters) and MBA description (maximum of 20 characters) which will be placed in the MBA list. There is a maximum of 50 material balance areas. The MBA will automatically be converted to all uppercase letters.
To delete an MBA, select “Delete material balance area” from the dialog box, and then a dialog box will be displayed for you to select the MBA to be deleted from a drop down list.
# Stratum Id Add/Delete
To use this feature, select Maintain | Stratum Id Add/Delete.
To add a new stratum id, select “Add stratum id” from the dialog box, and then a dialog box will be displayed for you to type in the new stratum id (maximum of 12 characters) and description (maximum of 20 characters) which will be placed in the stratum id list. There is a maximum of 100 stratum ids. The stratum id will automatically be converted to all uppercase letters. You must use Maintain | Stratum Rejection Limits to enter a historical bias, historical random uncertainty and historical systematic uncertainty for each detector.
To delete a stratum id, select “Delete stratum id” from the dialog box, and then a dialog box will be displayed for you to select the stratum id to be deleted from a drop down list.
# Material Type Add/Delete
To use this feature, select Maintain | Material Type Add/Delete. A default material type of Pu is provided with INCC when it is installed.To add a new material type, select “Add material type” from the dialog box, and then a dialog box will be displayed for you to type in the new material type (maximum of 5 characters) which will be placed in the material type list. There is a maximum of 100 material types.
To delete an material type, select “Delete material type” from the dialog box, and then a dialog box will be displayed for you to select the material type to be deleted from a drop down list.
# Poison Rod Type Add/Delete
To use this feature, select Maintain | Poison Rod Type Add/Delete. A default poison rod type of G for gadolinium is provided with INCC when it is installed.
To add a new poison type, select “Add poison rod type” from the dialog box, and then a dialog box will be displayed for you to type in the new poison rod type (maximum of one character) and its poison absorption factor (default is .647) which will be placed in the poison rod type list. There is a maximum of 10 poison types.
The default poison absorption factor for each rod type may be overridden for select Detector, Material Type and Thermal Code settings in Collar Calibration parameters. See the description in the Collar Calibration section.
To delete a poison rod type, select “Delete poison rod type” from the dialog box, and then a dialog box will be displayed for you to select the poison rod type to be deleted from a drop down list.
# Glovebox Add/Edit/Delete
To use this feature, select Maintain | Glovebox Add/Edit/Delete.
This feature is used only for holdup measurements performed using the Acquire | Holdup option. It allows glovebox measurement geometries to be defined, edited, or removed from the database. The existing glovebox configurations can also be printed from here. In order to perform a measurement with Acquire | Holdup, it is necessary to have at least one glovebox defined. Four pieces of information are required to define a glovebox: (1) a glovebox identification number, (2) the number of rows (i.e. the number of vertical measurement positions), (3) the number of columns (i.e. the number of horizontal measurement positions), and (4) the distance between the detector and the glovebox. Item 4 is only for information purposes and is not required. The maximum number of rows allowed is 2 (minimum is 1), and the maximum number of columns allowed is 6 (minimum is 1).
To add a new glovebox, select “Add glovebox” from the dialog box, and then a dialog box will be displayed for you to type in the new glovebox id (maximum of 20 characters) and its dimensions (1 or 2 rows and 1 to 6 columns) which will be placed in the glovebox id list. There is a maximum of 100 glovebox ids.To delete a glovebox, select “Delete glovebox” from the dialog box, and then a dialog box will be displayed for you to select the glovebox id to be deleted from a drop down list.
To change the dimensions of an existing glovebox, select “Edit an existing glovebox” from the dialog box.
To display and optionally print all the defined gloveboxes and their configuration, select “Display glovebox configuration” from the dialog box.
# Add-a-source Setup
To use this feature, select Maintain | Add-a-source Setup. Add-a-source Setup is only used for systems with either a manual or automated add-a-source. It provides the method for setting up the manual add-a-source placement or setting up a CompuMotor 4000, CompuMotor 3000, JCC21 series PLC, WM3100 series or Canberra counter PLC to be used to move the 252Cf source into position for verification measurements. First select which type of hardware is to be used to control movement of the 252Cf source by clicking on the appropriate radio button. Then select the “OK” button.
If CompuMotor 4000 or CompuMotor 3000 is selected, the CompuMotor setup screen will be displayed. You can select COM Port 1 through COM Port 10. The distance to the over travel switches, the CompuMotor steps per inch, the bit mask settings, the axis number and the bit state when the CompuMotor is in an over travel switch depend upon how the CompuMotor was installed, and should only have to be set once. The number of and distances to measurement positions depend upon the physical configuration of the detector and the type of material being measured. Select the CompuMotor serial port that matches the hardware setup.
If JCC21 Series PLC, WM3100 series PLC or Canberra counter PLC is selected, the PLC setup screen will be displayed. You can select COM Port 1 through COM Port 10. The number of and distance to measurement positions depend upon the physical configuration of the detector and the type of material being measured. The WM3100 series PLC will automatically control opening and closing the door and turning the drum rotator on and off.
If manual is selected, the Manual Add-a-source Setup screen will be displayed. Enter the number of 252Cf source positions to be measured. The first measurement will be without the 252Cf source, and the remaining measurements will be with the 252Cf source. A message will be displayed when the 252Cf source should be moved to a new position.
# Delete Measurements
To use this feature, select Maintain | Delete Measurements. This feature allows the user to delete measurements from the database that are no longer needed. An inverse chronological list (most recent first) of all measurements is displayed, one per line. Click on the line for each measurement to be deleted, and it will be highlighted in blue. When you have selected all the measurements you want to delete, select the “OK” button.
# Some Settings
To use this feature, select Maintain | Some Settings. This menu item provides access to some miscellaneous INCC settings.
Selecting “Clear ‘Ask Once’ Settings” resets the affirmation dialog prompt state to ‘Ask’ (the default for INCC). Some INCC affirmation dialogs can be hidden permanently after the user has responded to the dialog at least once. Clearing the ‘Ask Once’ settings causes dialog affirmations that have been presented to the user, and subsequently hidden, to be presented to the user again for affirmation.
The “Control DB Vista Popups” setting is used to suppress internal warning and error popup dialogs that may occur when an INCC database is disrupted. Caution: this feature should not be used under normal operating circumstances. Use this feature only for diagnostic and recovery procedures. An INCC database is also known as a “DB Vista” database. The internal DB Vista database management system will notify an INCC user with popup dialogs when low-level problems with an INCC database are encountered during processing. Database disruption can occur in unusual conditions, such as hard disk failure, surpassing hard disk space limits or power cycling the machine while an INCC database operation is in progress. When diagnosing or working to recover data from a disrupted INCC database, use the “Suppress DB Error Notifications” setting to suppress internal DB Vista database popups.
# Certain Advanced Features
Certain advanced features may appear after the Some Settings menu. Features found here depend upon the INCC variant (one of US, IAEA, or EURATOM), and include Add/Delete Password, Measure High Voltage Plateau and Select Pu240e Coefficients.
# Add/Delete Password
To use this feature, select Maintain | Add/Delete Password. Access to the Maintain menu and advanced features may be controlled using a password. Activate password use, and enter a password, using this feature. Similarly, an active password may be removed using this feature. The password feature provides a light barrier to unauthorized or inadvertent tampering of important calibration settings, and should be used together with complementary user training and administrative controls.

# Measure High Voltage Plateau
To use this feature, select Maintain | Measure High Voltage Plateau. This feature is a method for observing the behavior of a particular detector across several voltage levels.INCC performs a sequence of measurement runs with a detector. The number of runs is based on the entered parameters. At successively higher voltage levels, singles are measured and recorded. INCC presents a results report, updated after each successive run. The report is saved in a file, using a predefined name; the file name is shown on the face of the report.
The method comprises the steps of

Retrieving four parameters values from the plateau entry dialog:

<sup>min</sup>V minimum voltage limit

<sup>max</sup>V maximum voltage limit

<sup>step</sup>V voltage step size, range is 2 to 100 volts

t step count time

number of runs = (<sup>max</sup>V - <sup>min</sup>V) / <sup>step</sup>V + 1

voltage = <sup>min</sup>V

i = 0

Performing a sequence of measurements, where each measurement uses a higher voltage level, increased by stepV, the level not going over the maximum voltage level maxV and the run count not going over number of runs:

for i <= number of runs and voltage < <sup>max</sup>V

voltage = <sup>min</sup>V + i * <sup>step</sup>V;

set the detector’s voltage;

take one measurement for t seconds (a run);

i = i + 1;

# Select Pu240e Coefficients
To use this feature, select Maintain | Select Pu240e Coefficients. The standard coefficients for <sup>240</sup>Pu-effective, used in INCC plutonium mass calculations, are known from the PANDA book [20], (and see Effective <sup>240</sup>Pu Mass). These standard values for coefficients may be substituted for others in INCC mass calculations. This feature provides three additional choices for these coefficients, based on the accumulated work described in ESARDA 1999 [35].

