CWR files are meant to be used as an information transmission system and reflect this on their structure.

The information is divided in two parts: the file name contains data uniquely identifying the file, and the contents of the file contain the actual information being sent.

# The file name

The CWR standard gives a special importance to the file's name, certain metadata is stored on it to allow it being used as an unique identifier for the file.

The filename follows the pattern CWyynnnnsss_rrr.Vxx where each section means the following:
* CW: Header indicating it is a CWR file.
* yy: Year.
* nnnn: Sequence.
* sss: Sender. 2 or 3 digits.
* rrr: Receiver. 2 or 3 digits.
* xx: Version of the CWR standard (version x.x).

> On the original CWR v2.1 specification the sequence number consists of only two digits. Was changed to four on revision 5.

# File structure

The file is structured as a batch process, storing a consecutive series of transactions.

All these transactions are grouped into a single Transmission, which is then divided into several Groups, one for each type of transaction.

The start and ending of both the Transmission and the Groups are marked by a header and trailer record.

So the structure of file's interior can be defined as:
[HDR, [GRH, GRT]*, TRL]

Where the tags are the CWR record header tags, meaning:
* HDR: [Transmission header](Transmission Header)
* TRL: [Transmission trailer](Transmission Trailer)
* GRH: [Group header](Group Header)
* GRT: [Group trailer](Group Trailer)

These four types of record are the Control Records of the file, used not only to separate the sections, but also to verify the data contained in them is correct.

This is done comparing the information these records contain with the information read from the section they enclose.

## Transmission

There is only single Transmission in the file, and it contains all the records.

### Transmission Header (HDR)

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

### Transmission Trailer (TRL)

The Group Trailer closes a CWR file, and contains validation information.

This validation data is the number of groups, transactions and records which should have been processed.

|Field|Type|Required|Description|
|---|---|---|---|
|Record Type|Alphanumeric|Yes|It is always 'TRL'|
|Group Count|Numeric|Yes|Number of transactions in the Transmission|
|Transaction Count|Numeric|Yes|Number of transactions in the Transmission|
|Record Count|Numeric|Yes|Number of records in the Transmission|

## Groups

Groups contain batchs of transactions.

While there are several groups on the file, there can be only one for each type of transaction, and they indicate
which type of transaction they are storing.

They are numbered consecutively, starting on 1. No two Groups may have the same number, and there can't be any gaps between their numbers.

### Group header (GRH)

The Group header indicates the begginning of a batch CWR transactions on the file.

It contains the following fields:

|Field|Type|Required|Description|
|---|---|---|---|
|Record Type|Alphanumeric|Yes|It is always 'GRH'|
|Transaction Type|Table Lookup (Transaction Type table)|Yes|All the transactions in the group are of this type|
|Group ID|Numeric|Yes|Sequential ID starting on 1|
|Version Number |Alphanumeric|Yes|CWR version of the transaction. By default it is '02.10' for CWR 2.1|
|Batch request|Numeric|No|ID used by the submitter to internally identify this batch|

### Group Trailer (GRT)

The Group Trailer closes a batch of transactions, and contains validation information.

This validation data is the number of transactions and records which should have been processed.

It contains the following fields:

|Field|Type|Required|Description|
|---|---|---|---|
|Record Type|Alphanumeric|Yes|It is always 'GRT'|
|Group ID|Numeric|Yes|The same as the header|
|Transaction Count|Numeric|Yes|Number of transactions in the group|
|Record Count|Numeric|Yes|Number of records in the group|