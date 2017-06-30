# Holdup Measurements Procedure
1. With INCC in maintenance mode select Maintain | Glovebox Add/Edit/Delete and enter the number of measurement positions for the glovebox to be assayed.
2. Set the passive background rates to zero. Background corrections are usually not made with holdup measurements.
3. Select Acquire | Holdup.
4. Select a glovebox id, an MBA, a stratum id, and the item material type.
5. Select an item id from the drop down list or type in a new item id. If the item id is new, the isotopics dialog box will appear. Enter the isotopics for the item being assayed at this time.
6. If you want to do a verification measurement, that is, if you want to compare the assay mass with a declared mass, enter the declared mass. Otherwise, enter zero for the declared mass.
7. Type in any comment you want to make.
8. Enter the count time per cycle in seconds and the number of cycles.
9. Select “Shift register” as the data source.
10. Select quality control (QC) tests on, that is, check the box.
11. Check the print box if you want printed results at the end of the measurement. You can always print results later under Report | Holdup if you do not want to print now.
12. Check the ending comment box if you want to be able to add a description of the measurement when it has completed.
13. Select the “Isotopics” button and enter the isotopic composition for your item if it has not already been entered.
14. Select the “OK” button, and the holdup measurement position screen will be displayed.
15. Click on the box that corresponds to the location of the detector relative to the glovebox. The selected box will change color and display the message “Measure Next”. Select the “Measure selected glovebox position” button and the measurement will begin. When the measurement for the position starts, a single results window is displayed showing the cycle data at this position. You can end the measurement early, if desired, by selecting “Quit measurement with results” or “Abort measurement” button. If you choose the quit option, the measurement will stop with the data from the cycles completed so far. If you choose the abort option the data from the current measurement position will be destroyed.
16. Once the measurement finishes, move the detector to the next location and select the next position to be measured in the software. Repeat this process until all the positions are measured. A cycle results window is generated for every position measured or remeasured.
17. A previously measured position can be remeasured by clicking on the box that corresponds to the location to be remeasured and selecting the “Measure selected glovebox position” button. The new data will replace the old data in the analysis.
18. Once all the positions have been measured, select the “Quit measurements with results” button on the measurement position screen. A final results window is opened showing all the count rate results from the individual measurement positions, the calculated average count rates for the whole glovebox, and assay mass and standard deviation for each analysis method that you selected. In addition, if you entered a declared mass, you will get a comparison between the assay and declared mass for each analysis method that you selected. If the “Abort measurement” button is selected, all the data for the entire glovebox will be destroyed.