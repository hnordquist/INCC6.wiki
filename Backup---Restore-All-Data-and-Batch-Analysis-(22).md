# Backup All Data

File | Backup All Data provides a way of saving the entire database to a disk file in zip (compressed) format. The user will be presented with the standard Windows Save As dialog box to select the disk drive and path where the database is to be saved. As soon as you select “OK” the database will be written file by file using the pkzip utility. You will be notified when the backup has completed.

# Restore All Data


File | Restore All Data provides a way of restoring the entire database from a zipped (compressed) disk file created using File | Backup All Data. The user will be presented with the standard Windows File Open dialog box to select the disk drive and path from where the database is to be restored. As soon as you select “OK” the existing database will be overwritten file by file using the pkunzip utility. You will be notified when the restore has completed.

# Batch Analysis

The new analyses created by executing the batch script do not modify or change any previous analyses present in the INCC database. Invoking the File | Batch Analysis command opens a file dialog. Use the file dialog to locate a batch script file. When the batch script file is located, select “Open” on the file dialog. The selected batch script file is then opened by INCC, and parsed for measurement commands. No errors or warnings are generated when the script is parsed for batch processing. Malformed script entries are unceremoniously skipped.

For each valid measurement entry discovered in the batch script file, the existing measurement data is retrieved and then analyzed using the new values provided in the script entry. You should see the successive analysis results pop up as each valid batch script line is processed. Each newly analyzed measurement produces a standard results window. A log window recording the progress of the processing results is also created.

File | Batch Analysis offers a partially automated approach to analyzing multiple sets of existing measurements with new declaration values. This operation expects a batch script prepared earlier as input. See Batch Script Generation and Input files - Batch Script File Format for details on batch script preparation and content. The operation locates a batch script file on the file system using a file dialog, parses the script for analysis entries, runs the analysis entries found in the script, producing analysis results for each script entry.