# Calibration Procedure
1. Select Maintain | Calibration | Deming Curve Fitting.
2. Select the material type for which you want to generate a calibration curve.
3. Select the analysis method you want to use. If you want to use more than one analysis method, you must repeat this procedure for each analysis method.
4. Select the "OK" button.
5. For all analysis methods except known alpha, select the curve type you want to use. The choices are:
D = a + bm + cm^2 + dm^3
D = am^b
D = am/(1 + bm)
D = a(1-e^-bm)
Where D is the doubles rate, m is the mass, and a, b, c, and d are calibration coefficients.
The known alpha method always uses the curve type: D = a + bm
6. Select the "OK" button. You will get a list of all calibration measurements made with the material type and analysis method you selected.
7. Click on each measurement that you want to include in the curve fit. Select the "OK" button and you will get the Deming curve fitting program with the calibration data sets already loaded.
8. Do the least squares fit to your data. If needed, see the Deming user's manual or Deming online help for instructions.
9. Select the "OK" button and the calibration parameters will be transferred to the INCC program.
10. Check that the transfer of the calibration parameters was successful: select the appropriate analysis method under Maintain | Calibration and observe the calibration parameters.