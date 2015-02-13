CWR records contain data in fields. While in the file it may not be clear for a human where each field starts and ends, they follow a defined pattern to be readable by machines.

This pattern is made of the following properties:
* Field name
* Start index
* Size
* Format

The first three are clear. They indicate the field's name (not included in the file), the position of the record's line where it starts, and how many characters it uses.

But the last one is less obvious, and much more important in the model.

The CWR format defines a series of format indicating both the pattern a field must follow and how it should be parsed.

These are:

|Format|Code|Notes|
|---|---|---|
|Alphanumeric|A|ASCII characters in upper case.|
|Boolean|B|A single character. Can be 'Y', for yes, or 'N', for no. Meaning the Boolean values True and False.|
|Flag|F|The same as Boolean, but adding a third option: 'U' for unknown. This can't be parsed into a Boolean value.|
|Date|D|Eight numeric characters, following the pattern YYYYMMDD.|
|Numeric|N|Usually an integer, sometimes a float value. In that case the field documentation indicates how many characters are for the decimal value.|
|Time|T|Six numeric characters, following the pattern HHMMSS. It is on military format (24 hours, and not two groups of 12).|
|List/Table Lookup|L|Only accepts values coming from a specific list or table. The table is indicated in the field description.|