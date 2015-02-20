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

## Groups

Groups contain batchs of transactions.

While there are several groups on the file, there can be only one for each type of transaction, and they indicate
which type of transaction they are storing.

They are numbered consecutively, starting on 1. No two Groups may have the same number, and there can't be any gaps between their numbers.

# Validation

## File level validation

|ID|Constraint|Failure level|
|---|---|---|---|
|1|File should be readable|ER|
|2|First record should be [HDR](Transmission Header)|ER|
|3|Second record should be [GRH](Group Header)|ER|
|4|Groups open with GRH and close with [GRT](Group Trailer)|ER|
|5|Last record is [TRL](Transmission Trailer)|ER|
|6|GRH should be followed by a Transaction header|ER|
|7|GRT should be followed by a GRH or TRL|ER|
|7|Only a single HDR and a single TRL exist|ER|