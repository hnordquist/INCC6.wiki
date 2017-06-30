# Normalization Measurements
1. Select Acquire | Normalization.
2. Enter any comment you want to make.
3. Enter the count time per cycle in seconds and the number of cycles, or using measurement precision, enter the percent precision and the lower and upper limits on the number of cycles. If you are using the sample standard deviation error calculation method, the number of cycles should be at least ten.
4. Select "Shift register" as the data source.
5. Select quality control (QC) tests on, that is, check the box.
6. Check the print box if you want printed results at the end of the measurement. You can always print results later under Report | Normalization if you do not want to print now. Check the ending comment box if you want to be able to add a description of the measurement when it has completed.
7. Select the "OK" button and the normalization measurement will start.
8. You can end the measurement early, if desired, by selecting "Quit measurement with results" or "Abort measurement" button. If you choose the quit option, the results will be calculated with the data from the cycles completed so far. If you choose the abort option all the data from the current measurement will be destroyed.
9. When the measurement is finished, you will get two results windows, one for the cycle data and one for the final results. The last twenty results windows will stay on the screen unless you close them manually. The results for the normalization measurement are the ratio of expected to measured doubles rates for the reference 252Cf source and the standard deviation of the ratio. If the ratio is more than three standard deviations from unity or more than 4% from unity, you will get a "Fail" message.