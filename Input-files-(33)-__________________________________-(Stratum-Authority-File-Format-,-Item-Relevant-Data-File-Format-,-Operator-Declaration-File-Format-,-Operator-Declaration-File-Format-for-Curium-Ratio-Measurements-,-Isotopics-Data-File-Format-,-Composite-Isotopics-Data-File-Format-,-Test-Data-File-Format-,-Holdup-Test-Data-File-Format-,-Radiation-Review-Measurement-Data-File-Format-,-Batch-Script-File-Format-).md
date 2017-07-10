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


