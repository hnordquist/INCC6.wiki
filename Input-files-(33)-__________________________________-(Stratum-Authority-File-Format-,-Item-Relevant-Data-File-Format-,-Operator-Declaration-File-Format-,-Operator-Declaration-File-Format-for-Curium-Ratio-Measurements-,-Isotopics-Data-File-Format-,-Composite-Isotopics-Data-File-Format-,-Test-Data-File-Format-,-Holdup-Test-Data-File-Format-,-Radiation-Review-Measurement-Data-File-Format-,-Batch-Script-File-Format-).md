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

Historical systematic uncertainty                                    floating point number