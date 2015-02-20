# Transmission Header (HDR)

The Transmission header indicates the begginning of the CWR data on the file, and contains information about it's creation and sender.

It contains the following fields:

|Field|Type|Required|Description|
|---|---|---|---|
|Record Type|Alphanumeric|Yes|It is always 'HDR'|
|Sender Type|Alphanumeric|Yes|Indicates the role of the sender. Only 'AA', 'PB', 'SO' or 'WR' are accepted.|
|Sender ID|Numeric|Yes|Code identifying the sender|
|Sender Name|Alphanumeric|Yes|Name of the sender|
|EDI Standard Version Number|Alphanumeric|Yes|Version of the header and trailer. '01.10' for CWR 2.1|
|Creation Date|Date|Yes|The date that this file was created|
|Creation Time|Time|Yes|The time of day that this file was created|
|Transmission Date|Time|Yes|The date that this file was transmitted to all receiving entities|
|Character Set|Time|No|To be used if this file contains data in a character set other than ASCII|

# Validation

## Field level validation

|ID|Field|Constraint|Failure level|
|---|---|---|---|
|1|Record Type|Should be HDR|ER|
|2|Sender Type|One of PB (publisher), SO (society), WR (writer), or AA (administrative agency)|ER|
|3, 4, 7, 12, 13|Sender ID|See below|ER|
|5, 6, 8|Sender Name|See below|ER|
|9|EDI Standard Version Number|Equal to "01.10"|ER|
|14|Character Set|One of Traditional [Big5] or Simplified [GB] or a value from the Unicode table, UTF-8|ER|

## Sender Type constraints

Some constraints depend on the sender type.

### Administrative Agency (AA)

|ID|Field|Constraint|Failure level|
|---|---|---|---|---|
|3|Sender ID|Must match one in the CWR Sender ID and Codes Table|ER|
|7|Sender ID|Must contain the IPI# of the Publisher that the Administrative Agency is acting on behalf of.|ER|
|8|Sender Name|Must match one in the Publisher Code Table|ER|

> Agencies names should be on the Publisher's table, but Publisher names should be on the Sender's table? Doesn't seem to be a typo.

### Publisher (PB)

|ID|Field|Constraint|Failure level|
|---|---|---|---|
|3|Sender ID|Must match one in the CWR Sender ID and Codes Table|ER|
|12|Sender ID|Must be for an approved CWR participant.|ER|
|5|Sender Name|Must match one in the CWR Sender ID and Codes Table|ER|

> If the Sender ID is in the table, doesn't that mean it is an approved participant? Or does it mean approved by the recipient?

### Society (SO)

|ID|Field|Constraint|Failure level|
|---|---|---|---|
|4|Sender ID|Must match one in the Society Code Table|ER|
|6|Sender Name|Must match one in the Society Code Table|ER|

### Writer (WR)

|ID|Field|Constraint|Failure level|
|---|---|---|---|
|3|Sender ID|Must match one in the CWR Sender ID and Codes Table|ER|
|13|Sender ID|Must be a valid IPI # for a writer.|ER|

> Again, if it is in the table, doesn't this mean his IPI is valid?