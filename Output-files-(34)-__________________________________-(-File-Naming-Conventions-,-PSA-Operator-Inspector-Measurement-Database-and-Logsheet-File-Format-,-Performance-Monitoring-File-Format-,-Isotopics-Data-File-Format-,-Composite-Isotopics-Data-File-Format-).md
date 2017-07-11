# File Naming Conventions


The text (ASCII) data file naming convention for measurement results is based on the date
and time of day of the measurement as follows:
YMDHMMSS

    Y = last digit of the year M = month (0-9, A-C)

    D = day (0-9, A-V)

    H = hour (A-X)

    MM = minutes (00-59) 

    SS = seconds (00-59)

Rates only files have a suffix of .RTS

Background files have a suffix of .BKG 

Initial source files have a suffix of .INS 

Normalization files have a suffix of . NOR 

Precision files have a suffix of .PRE
 
Verification files have a suffix of .VER 

Calibration files have a suffix of .CAL

Holdup files have a suffix of .HUP
# PSA Operator-Inspector Measurement Database and Logsheet File Format

All values will be separated by commas. If a text string contains a space or other white space
character, it will be enclosed in double quotes. All fields will always be present. NULL strings (“”) or zeros will be used when a field is not applicable. All floating point values will have six digits to the right of the decimal point.

The default file name is NCC_PSA.dat

Facility code                                             12 characters

MBA code                                                4 characters

Stratum id                                                 12 characters

Item id                                                      12 characters

Material type                                            5 characters

Inspection year                                         YYYY

Inspection number                                    12 characters

Measurement date                                    YYYYMMDD

Measurement time                                    HHMMSS

Detector type                                            11 characters

Detector id                                                8 characters

Configuration id                                       2 characters

Pu total, multiplicity (g) floating point

Pu total, known M (g) floating point
Pu total, add-a-source (g) floating point
Pu total, primary analysis method (g) floating point
Primary analysis method 1 character

Electronics id     -                                      8 characters

Measurement number     -                         integer

Inventory change code     -                        2 characters

I/O code                -                                    1 character
Operator’s declarations:
Isotopics id      -                                         12 characters

Pu total (g)       -                                         floating point

U total (g)      -                                           floating point

U235 total (g)     -                                      floating point

U235 %       -                                             floating point

Pu 238 %      -                                            floating point

Pu 239 %       -                                           floating point

Pu 240 %       -                                           floating point

Pu 241 %      -                                            floating point

Pu 242 %     -                                             floating point

Pu isotopics measurement date  -              YYYYMMDD 
Am 241 %                      -                          floating point
Am isotopics measurement date    -          YYYYMMDD Inspector’s measurements:

Isotopics id           -                                    12 characters

Isotopics source code       -                        2 characters

Pu total, uncorrected (g)  -                         floating point

Pu total, known alpha (g)  -                       floating point

Pu total, multiplicity (g)- floating point

Pu total, known M (g)- floating point

Pu total, add-a-source (g)- floating point

Pu total, primary analysis method (g)- floating point

Primary analysis method- 1 character

# Performance Monitoring File Format

All values will be separated by commas. If a text string contains a space or other white space
character, it will be enclosed in double quotes. All fields will always be present. NULL strings 
(“”) or zeros will be used when a field is not applicable. All floating point values will have six 
digits to the right of the decimal point.

This file contains only initial source and normalization measurements. The default file name is 
NCC_perf.dat

    Facility code                                          12 characters

    MBA code                                               4 characters

    Inspection year                                        YYYY

    Inspection number                                      12 characters

    Measurement date                                       YYYYMMDD

    Measurement time                                       HHMMSS

    Measurement type                                       1 character

    (S = initial source, N = normalization)

    Detector type                                          11 characters

    Detector id                                             8 characters

    Configuration id                                        2 characters

    Electronics id                                          8 characters

    Normalization source id                                 12 characters

    Measurement, total good count time                      integer

    Singles sum                                             integer

    R + A sum                                               integer

    Reals sum                                               integer

    Normalization constant                                  floating point Ratio 

    expected/measured singles or doubles rate               floating point Ratio expected/measured singles or 

    doubles rate error floating point Normalization test pass (Y/N)     1 character

# Isotopics Data File Format
All values within a record must be separated by commas and there will not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it will be enclosed in double quotes. All fields will always be present. Each record will be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which will not have either a comma or CRLF terminator.

Isotopics data files are entirely in text (ASCII).

Record format:

Isotopics id, Isotopics source code, <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Only the first 12 characters of the isotopics id will be used. If the isotopics id contains a space or other white space character, it must be enclosed in double quotes.

The possible two character isotopics source codes are: OD, IA, IM, OA, OC, OE, OS, CO.

All isotopic values are in weight % total Pu.

All error values are in weight % total Pu.

The date format is: YYYYMMDD

# Composite Isotopics Data File Format

All values within a record will be separated by commas and there will not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it will be enclosed in double quotes. All fields must always be present. Each record will be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which will not have either a comma or CRLF terminator.

Composite isotopics data files are entirely in text (ASCII).

First record format

Isotopics id, Isotopics source code, Pu mass <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Format of all records except the first:

Isotopics id, Isotopics source code, Pu mass <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

If the isotopics id contains a space or other white space character, it will be enclosed in double quotes.

The possible two character isotopics source codes are: OD, IA, IM, OA, OC, OE, OS, CO.

Mass is in grams Pu. Composite isotopics are weighted by mass.

All isotopic values are in weight % total Pu.