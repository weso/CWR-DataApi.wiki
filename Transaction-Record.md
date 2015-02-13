A Transaction is a batch of records containing all the data for a single job.

For example, a Transaction may contain information for registering an Agreement, for indicating a registering conflict with a Work, or even for indicating an error on a Transaction.

A Transaction is always of a single type, which is specified by it's header record, and will be named after it. So if a Transaction starts with an Agreement record it is an Agreement Transaction.

The possible transactions in CWR v2.1 are:
* Acknowledgment of Transaction (ACK)
* Agreement supporting Work Registration (AGR)
* Existing Work which is in conflict with a Work registration (EXC)
* New Works Registration (NWR)
* Notification of ISWC assigned to a Work (ISW)
* Revised Registration (REV)

In practise, a Transaction is just a relationship of Records, and it indicates which records can or should follow the header.

Going back to the previous example, an Agreement Transaction would indicate an Agreement, the Territories it applies to and the Interested Parties for each Territory.