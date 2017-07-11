# Stratum Authority File Format

All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.
The default file name is NCCstrat.dat
Stratum Authority files are entirely in text (ASCII).
Record format:

    Facility code                                         12 characters

    Stratum id                                            12 characters

    Stratum description                                   20 characters

    Historical bias                                       floating point number

    Historical random uncertainty                         floating point number

    Historical systematic uncertainty                     floating point number

# Item Relevant Data File Format
All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.

The default file name is NCC_Item.dat 

Item Relevant Data files are entirely in text (ASCII).

Record format:

    Facility code           12 characters

    MBA code                 4 characters

    Item id                 12 characters

    Stratum id              12 characters

    Inventory change code    2 characters

    I/O code                 1 character

    Material type            5 characters

    Isotopics source code    2 characters

         possible values: OD, IA, IM, OA, OC, OE, OS, CO

    Item type                1 character

        blank         normal item

        P             component item

        C             composite item

        L             LWR fuel assembly

    Isotopics id                                    12 characters

    Declared fuel rod length (cm)                   floating point

    Declared fuel rod length error                  floating point

    Declared total Pu (g)                           floating point

    Declared total Pu error                         floating point

    Declared depleted U (g)                         floating point

    Declared depleted U error                       floating point

    Declared natural U (g)                          floating point

    Declared natural U error                        floating point

    Declared enriched U (g)                         floating point

    Declared enriched U error                       floating point

    Declared total U235 (g)                         floating point
 
    Declared total U235 error                       floating point

    Declared total U238 (g)                         floating point
  
    Declared total U238 error                       floating point

    Pu 238 %                                        floating point

    Pu 239 %                                        floating point

    
    
     Pu 240 %                                floating point

     Pu 241 %                                floating point

     Pu 242 %                                floating point

     Pu isotopics measurement date           YYYYMMDD 

     Am 241 %                                floating point

     Am isotopics measurement date           YYYYMMDD 

     Pu 238 error                            floating point

     Pu 239 error                            floating point

     Pu 240 error                            floating point

     Pu 241 error                            floating point

     Pu 242 error                            floating point

     Am 241 error                            floating point

    Isotopics type                           1 character

P = permanent, do not ever delete from database (not currently used) 

    Declared total rods                      integer

    Declared total poison rods               integer

    Declared poison %                        floating point

    Declared poison % error                  floating point

    Declared rod type                        1 character
# Operator Declaration File Format
All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.
Operator declaration files are entirely in text (ASCII).

Record format:

Normalization measurement flag “Cf” if a Normalization measurement, otherwise empty


    MBA code                               4 characters

    Item id                               12 characters

    Stratum id                            12 characters

    Inventory change code                  2 characters

    I/O code                               1 character

    Material type                          5 characters

    Declared mass (g)                      floating point

    Isotopics source code                  2 characters

possible values: OD, IA, IM, OA, OC, OE, OS, CO

    Isotopics id                                   12 characters

    Pu 238 %                                      floating point

    Pu 239 %                                      floating point

    Pu 240 %                                      floating point

    Pu 241 %                                      floating point

    Pu 242 %                                      floating point

    Pu isotopics measurement date                 YYYYMMDD 

    Am 241 %                                      floating point

    Am isotopics measurement date                 YYYYMMDD 

    Pu 238 error                                  floating point

    Pu 239 error                                  floating point

    Pu 240 error                                  floating point

    Pu 241 error                                  floating point

    Pu 242 error                                  floating point

    Am 241 error                                  floating point


   # Operator Declaration File Format for Curium Ratio Measurements
All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.
Operator declaration files are entirely in text (ASCII).

Record format:

    Item id                                    12 characters

    Label for id                               12 characters

    Id                                         12 characters

    Input batch id                             12 characters

    Declared Pu mass (g)                       floating point

    Declared U mass (g)                        floating point

    Declared 235U mass (g)                     floating point

    Cm/Pu ratio                                floating point

    Cm/Pu ratio error                          floating point

    Cm/Pu ratio date                           YYYYMMDD

    Cm/U ratio                                 floating point 

    Cm/U ratio error                           floating point

   Cm/U ratio date                             YYYYMMDD
 
# Isotopics Data File Format
All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator. There can be up to 1000 sets of isotopics in the INCC database.
Isotopics data files are entirely in text (ASCII).

record format:

Isotopics id, Isotopics source code, <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Only the first 12 characters of the isotopics id will be used. If the isotopics id contains a space or other white space character, it must be enclosed in double quotes.

The possible two character isotopics source codes are: OD, IA, IM, OA, OC, OE, OS, CO.

All isotopic values are in weight % Pu.

All error values are in weight % Pu.

The date format is: YYYYMMDD

C# omposite Isotopics Data File Format
All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.

Composite isotopics data files are entirely in text (ASCII).

First record format

Isotopics id, Isotopics source code,Pu mass, <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Format of all records except the first:

<sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Only the first 12 characters of the isotopics id will be used. If the isotopics id contains a space
or other white space character, it must be enclosed in double quotes.

The possible two character isotopics source codes are: OD, IA, IM, OA, OC, OE, OS, CO.

Mass is in grams Pu. Composite isotopics are weighted by mass.

All isotopic values are in weight % Pu. All error values are in weight % Pu.

The date format is: YYYYMMDD

Repeat the mass, isotopic values and error values for each set of isotopics up to a maximum
of six.

# Composite Isotopics Data File Format

All values within a record must be separated by commas and there must not be any carriage return and line feed (CRLF). If a text string contains a space, tab or comma , it must be enclosed in double quotes. All fields must always be present. Each record must be terminated by a carriage return and line feed (CRLF), but no comma. The exception is the last record which must not have either a comma or CRLF terminator.
Composite isotopics data files are entirely in text (ASCII).

First record format

Isotopics id, Isotopics source code, Pu mass <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error


Format of all records except the first:

Pu mass <sup>238</sup>Pu, <sup>239</sup>Pu. <sup>240</sup>Pu, <sup>241</sup>Pu, <sup>242</sup>Pu, Pu date, <sup>241</sup>Am, Am date, <sup>238</sup>Pu error, <sup>239</sup>Pu error, <sup>240</sup>Pu error, <sup>241</sup>Pu error, <sup>242</sup>Pu error, <sup>241</sup>Am error

Only the first 12 characters of the isotopics id will be used. If the isotopics id contains a space or other white space character, it must be enclosed in double quotes.

The possible two character isotopics source codes are: OD, IA, IM, OA, OC, OE, OS, CO.

Mass is in grams Pu. Composite isotopics are weighted by mass.

All isotopic values are in weight % Pu.

All error values are in weight % Pu.

The date format is: YYYYMMDD

Repeat the mass, isotopic values and error values for each set of isotopics up to a maximum of six.
# Test Data File Format
Test data files are entirely in text (ASCII), and all values must be separated by white space:
Number of cycles (n)

Count time per cycle in seconds

Repeat the following lines for each of n cycles:

Singles 1st Scaler 2nd Scaler Reals + Accidentals Accidentals
Number of multiplicity values (m)

1st multiplicity reals + accidentals 1st multiplicity accidentals

2nd multiplicity reals + accidentals 2nd multiplicity accidentals
.
.
.
mth multiplicity reals + accidentals mth multiplicity accidentals
If add-a-source data, append the following for each add-a-source position:

Number of cycles for add-a-source position i (n)

Count time for add-a-source position i

Repeat the following lines for each of n add-a-source position i cycles:

Singles 1st scaler 2nd scaler Reals + Accidentals Accidentals

Number of multiplicity values (m)

1st multiplicity reals + accidentals 1st multiplicity accidentals

2nd multiplicity reals + accidentals 2nd multiplicity accidentals
.
.
.
mth multiplicity reals + accidentals mth multiplicity accidentals
# Holdup Test Data File Format

Holdup test data files are entirely in text (ASCII), and all values must be separated by white
space. The number of rows must be 1 or 2, and the number of columns must be between 1 and 6, 

inclusive:

    Number of glovebox rows (i)
    Number of glovebox columns (j)

Repeat the following lines for each glovebox row and column (i,j):

    Number of cycles (n)
    Count time per cycle in seconds
Repeat the following lines for each of n cycles:

    Singles            Reals + Accidentals                Accidentals
# Radiation Review Measurement Data File Format

Radiation Review Measurement Data File format (binary), file extension is always .NCC:

Header

“IREV”     4 characters specifying the file type

1 character B = background, N = normalization, V = verification 

11 character detector id (XXXX/YYY/ZZ)

where:

     XXXX = detector type, e.g. PCAS
     YYY = detector identifier, e.g. 004
     ZZ = configuration id, usually 01

12 character item id (filled with trailing blanks if less than 12 characters)

yy.mm.dd, 8 characters, date of first cycle

hh:mm:ss, 8 characters, time of first cycle

unsigned short, number of cycles

Repeated for each cycle in the measurement

yy.mm.dd, 8 characters, date of cycle i

hh:mm:ss, 8 characters, time of cycle i

unsigned short, count time in seconds for cycle i

double, totals for cycle i

double, R+A for cycle i

double, accidentals for cycle i

double, scaler 1 for cycle i

double, scaler 2 for cycle i

unsigned short, number of multiplicity values for cycle i (n = 0 to 128)

n unsigned longs, non-zero R+A multiplicity distributions for cycle i

n unsigned longs, non-zero accidentals multiplicity distributions for cycle i

Note: All cycles in a verification or normalization measurement must have the same count time. Background measurements 

may have cycles with different count times because all the cycles will be summed into one cycle.

# Batch Script File Format

The analysis batch script file extension is .xls, normally assigned to Microsoft Excel spreadsheets. However, any other file suffix will suffice. An important detail of script file syntax is that each of the nine fields must be separated by tab characters. Excel is the best tool for editing tab-delimited file content.

A measurement for analysis is identified by a single row of tab-delimited fields. One measurement is assigned per line. There are currently nine tab-delimited fields in a script entry. Names in the batch script fields cannot contain tab characters, because tab characters are used for syntactic separation.

To keep a script line in the file, but prevent it from being batch processed, place a # character at the beginning of the line. Notice that the header line has a leading # character, making it a comment. The # character does not change Excel’s ability to parse the header into a convenient set of nine columns for editing.
Blanks line are acceptable, and are skipped during processing.

Details on the content of each field.
Names in the batch script cannot contain tabs.
Each field must have an entry, if it is left blank (space, tab or non-printable characters), the line will be parsed with errors and subsequently skipped during the batch processing.
The MType (Measurement Type) field is the measurement type, one of B, C, V, N, and R. Batch analysis is restricted to Background, Calibration, Verification, Normalization (Bias) and Rates Only measurements.
Users may modify the fields for ItemId, MType, DeclaredMass(g), EndComment, ISO (isotopics code), and code (source code) fields.

If a measurement does not have an item id, the placeholder text <no-id> is added. Similarly for the ending comment, using the text <end comment>. Change the item id and comment fields to contain useful identifiers and comments that can assist in tracking and identifying the analysis results. Note that the end comment can be up 50 characters long.
When an entry is prepared for analysis by the batch processing operation, the processing looks for the correct isotopics using the name in the ISO field. If the correct isotopics cannot be found in the database by that name, the analysis will use the default isotopics of INCC.

The Date, Time and OrigFileName fields should not be changed. These three fields identify the originating measurement, providing the original calibration parameters and measurement data values. Those values are used as the basis for the new analysis. The modified values of the script entry override the original values in the new analysis.
Each line may be commented by preceding it with the ‘#’ character. Commenting a line causes batch file script processing to skip processing of the line. To keep a script line in the file, but prevent it from being batch processed, place a # character at the beginning of the line.


Below is sample batch script file.

    •    The first line of the file is nine column headers, prefixed by #.
    •    Each successive line identifies an existing measurement.
    •    The accented field entries have been modified, or may be modified, for batch 
    processing to produce new analysis results.
    • The third measurement entry is commented out with a # character.


