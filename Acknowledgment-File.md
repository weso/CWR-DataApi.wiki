After receiving and processing the CWR file, the recipient will create and return an acknowledgement file, containing most of the original file information, and adding Acknowledgement Transactions.

These transactions will include all additional information that may be needed, such as the reasons for rejecting a transaction, or the CAE/IPI numbers where they may be missing.

Information that is not relevant to the creator of the Acknowledgment file will not appear on it. For example, a society will generally not return SPU/SPT records for sub-publishers in territories it does not control.

Note that when validating the original CWR file the process won't stop at the first error encountered, but will continue to report all errors, unless a severe error makes further processing inadvisable.

# Acknowledgement report
According to the CWR standard, along the Acknowledgment file a form must be fulfilled and sent back to the submitter.

This contains the transmission participants:
* Society
* Sender (of the original CWR file)

And also a series of details:
* File name
* Location
* Description
* File size
* Date or time stamp (YYYYMMDD and HHMMSS format)
* Number of transactions and records

Along a series of boolean flags:
* The file has been received and is awaiting validation/processing
* The file has been received and has been successfully validated/processed
* The file is no longer required and can be deleted
* The file has been received and has failed validation/processing (It should be sent again and details of failure are to be indicated to the sender)

# Acknowledgement Transaction
Information on the Acknowledgement file is added with the use of Acknowledgement transactions.

These mark the Transactions on the original file, adding any needed information about them, such as if it has been rejected.

It follows the structure:
[ACK, MSG*, AGR|NWR|REV|EXC]

## Acknowledgement Record (ACK)
This record indicates the transaction status after its validation, along any information needed to link this transaction with the original one.

|Field|Type|Required|Description|
|---|---|---|---|
|Original Transaction Sequence #|Numeric|Yes|The sequence number of the original transaction|
|Original Transaction Type|Table Lookup (Transaction Type Table)|Yes|The type of the original transaction|
|Processing Date|Date|Yes|The date the file was received|
|Transaction Status|Table Lookup (Transaction Status Table)|Yes|Current status for the Transaction|
|Creation Title|Alphanumeric|No|If the original transaction reffers to a work, its title should be here|
|Submitter Creation #|Numeric|No|ID assigned by the submitter. Required if the original Transaction was accepted|
|Recipient Creation #|Numeric|No|ID assigned by the recipient. Required if the original Transaction was accepted|

## Message Record (MSG)
Indicates the results of validation and accompanies Acknowledgement records.

|Field|Type|Required|Description|
|---|---|---|---|
|Record Prefix|Alphanumeric|Yes|The type is always 'MSG'|
|Message Type|List Lookup|Yes|One of 'F'/'R'/'T'/'G'/'E'|
|Original Record Sequence #|Numeric|Yes|The Record Sequence Number which caused this message|
|Record Type|Alphanumeric|Yes|The Record Type which caused this message|
|Message Level|List Lookup|Yes|One of 'E'/'G'/'T'/'R'/'F'|
|Validation Number|Alphanumeric|Yes|Identifies the specific edit condition that generated this message|
|Message Text|Alphanumeric|Yes|The text associated with this message|