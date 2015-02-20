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

The Transaction Header should conform to the following constraints.

|Field|Constraint|
|---|---|
|Record Type|Should be HDR|
|Sender Type|One of PB (publisher), SO (society), WR (writer), or AA (administrative agency).|
|EDI Standard Version Number|Equal to "01.10"|
|Character Set|One of Traditional [Big5] or Simplified [GB] or a value from the Unicode table, UTF-8|

## Sender Type constraints

Some additional constraints depend on the sender type.

### Administrative Agency (AA)

|Field|Constraint|
|---|---|
|Sender ID|Must match one in the CWR Sender ID and Codes Table, and must contain the IPI# of the Publisher that the Administrative Agency is acting on behalf of.|
|Sender Name|Must match one in the Publisher Code Table|

> Agencies names should be on the Publisher's table, but Publisher names should be on the Sender's table? Doesn't seem to be a typo.

### Publisher (PB)

|Field|Constraint|
|---|---|
|Sender ID|Must match one in the CWR Sender ID and Codes Table, and it must be for an approved CWR participant.|
|Sender Name|Must match one in the CWR Sender ID and Codes Table|

> If the Sender ID is in the table, doesn't that mean it is an approved participant? Or does it mean approved by the recipient?

### Society (SO)

|Field|Constraint|
|---|---|
|Sender ID|Must match one in the CWR Society Code Table|
|Sender Name|Must match one in the CWR Society Code Table|

### Writer (WR)

|Field|Constraint|
|---|---|
|Sender ID|Must match one in the CWR Sender ID and Codes Table and must be a valid IPI # for a writer.|

> Again, if it is in the table, doesn't this mean his IPI is valid?

## Transactional constraints

* Only a single Transaction Header may exist.
* It must be the first record on the file
* It must be followed by a Group Header