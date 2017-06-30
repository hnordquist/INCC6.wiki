# System Requirements
This software requires:

• Pentium II or better CPU

• 64 MB RAM minimum

• 500 MB available space on the fixed disk

• USB port, 1.44 MB floppy disk, or CD-ROM reader

• One serial port. When using add-a-source, two serial ports are required

• Mouse or other pointing device

• VGA color monitor or better with at least 1024x768 pixels

• Microsoft Windows Operating Systems: Windows 2000, Windows XP Home, or Professional are preferred and provide the 
best performance. The author believes INCC functions correctly (when properly configured) on all Windows 32 and 64-bit operating systems, including Windows Vista, Windows Server 200n, and the upcoming Windows 7, but no unassailable proof yet exists.

# Installation Procedure
This installation procedure may overwrite your existing version of INCC and its database. Be sure to make a backup of your current version and all the subdirectories before you proceed. A backup can be made using your current INCC installation. See the section titled “Backup All Data” on page 32. All data in your current database may be overwritten. When installing INCC 5.0.5.5 (or newer) over an existing INCC installation location, the installation procedure will attempt to make a copy of your existing INCC database.
One way to create a backup (in the new subdirectory INCC_bac) is to type xcopy c:\INCC\*.* c:\INCC_bac /s /e from a DOS prompt.
To perform the installation:
1. Click on Start. Then click on Accessories. Then click “Windows Explorer”.
2. Using the Windows Explorer, find the file named incc511DoE.exe (or incc511IAEA.exe, incc511Eur.exe, where 511 corresponds to the major release version 5.1.1, or the equivalent) on your delivery media. The software was provided to you on a CD, or on some other type of removal media.
3. Double-click on the named file to run the INCC installation,, and follow the instructions. The installation software will guide you through the required steps.
4. The default installation location is C:\incc. But you may choose a location other than the default to install the software.
5. When the installation has completed, click on Start, then click on Programs, then click on the INCC file folder and then click on the INCC 5 icon. The program should start up, and display the main menu in Inspection mode.

# Integrated Review Installation Configuration
INCC normally uses contextual locations for runtime assets. These asset locations and names may be modified using entries in the InccCfg.ini file. When installed as a supporting tool within a LANL Integrated Review Software installation, INCC may optionally use the asset location features of the Facility Manager application. The Facility Manager maintains locations of data and configuration paths for the use of tools such as INCC. To use the FacilityManager features, create or edit the file InccCfg.ini; said file must reside in the same folder as the INCC executable, incc.exe. Disable the existing configuration entries by prefixing the entries with using # characters, and add the two lines below. The next time INCC runs, INCC resource asset locations will be determined using the current facility defined for the Facility Manager.

[DEFAULT_FACILITY_INFO]
bUSEIRS=y