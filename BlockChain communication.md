## Business Requirements
The following are the business requirements for BlockChain communication:
1.  All data, algorithms and ensembles (i.e, Analytic Objects) are registered on blockchain.  Algorithms can be notebooks, predictive matrices, etc.
2.  All transactions involving use of data, algorithms and ensembles whose state is set to "Publish" shall be registered on chain
3.  Permission to access an Analytic Object can be granted on a single transaction basis or be granted for a specific RFS
4. Algorithm use can occur through:
    * Access to algorithm via API in which the user cannot access the source code (i.e., GraphQL)
    * Access to execution of a notebook but with no download in encrypted format or using other functions in Kapil's api
    * Access to source code

5. Data use can occur through:
    * Access to specific fields in the data.  This requires the field to be linked to the dataset using the hashed version function of Kapil's api; and requires registration of the field on blockchain
    * Access to data via API in which the user cannot access the file (i.e., GraphQL)
    * Access to a sample of data via API in which the user cannot access the file (i.e., GraphQL)
    * Access to dataset

6.  Canonical datasets or notebook templates associated with a solution are registered on chain 

## Prerequisites:

Sides definition:
- Django-API (D-API)
- Contracts-API (C-API)
- ShortestTrack (ST)
- Google Cloud Storage (GCS)

Shared essences:
- Notebook, Trained Model and DataSet are AnalyticObject (AO)
- Request for Solution (RFS)

C-API objects:
- contract
- transaction

### Shared properties

Each User (DS or Customer i.e. everybody who wants buy or sell) has:
- unique `blockchain_address` and D-API keeps it in PostgreSQL.
- `password`, which is required to make payment. And the popup will be showed each time C-API requires a payment.

ST has:
- unique `blockchain_address` and C-API keeps it.
- `password`. D-API should be able to store it securely. 
    Or we need to find way to let Administrator of ST pass it on output payments

Each AO and RFS has:
- unique `DIN` and D-API keeps it in PostgreSQL:

Each AO and RFS has these fields (which are created in D-API and duplicated in C-API):
- `name` D-API sets into contract of AO
- `description` D-API sets into contract of AO

Each AO has these fields (which are created in D-API and duplicated in C-API):
- `price` (**need to confirm if we need fixed fee along with price**). Required for source code purchasing.
- `royalty` (**need to confirm when and how pay**). Required for usage in pipeline by other's DS. 

Each RFS has these fields (which are created in D-API and duplicated in C-API):
- `fixed_fee`. Payment upfront. 
- `royalty`. Payment periodically.

### Payment ways:

There is no direct payment between Users (Payer to Receiver). Possible chain:
1. ST receives payment from Payer
2. ST pays to Receiver

### C-API purchase endpoints

1. AO:
    1. Buy source code. DS 1 buys AO of DS 2.
        Receives:
        1. `DIN` of AO.
        2. `password` of ST.
        3. `blockchain_address` of DS 1.
        4. `password` of DS 1.
        5. `blockchain_address` of DS 2.
        
        Transactions:
        1. from DS 1 to ST.
        2. from ST to DS 2
    2. Payout royalty. DS 1 shares AO of DS 2, and Customer 1 executes his data via that. (**need to confirm**) 
        Receives:
        1. `DIN` of RFS.
        2. `DIN` of AO.
        3. `password` of ST.
        4. `blockchain_address` of DS 2.
        5. `amounth` of royalty part, which is earned by DS 2.
        
        Transaction from ST to DS 2
2. RFS:
    1. Pay fixed fee. Customer pays upfront to ST. 
        Receives:
        1. `DIN` of RFS.
        2. `blockchain_address` of Customer.
        3. `password` of Customer.
            
        Transaction from Customer to ST.
    2. Pay royalty. Customer pays royaly to ST. 
        Receives:
        1. `DIN` of RFS.
        2. `blockchain_address` of Customer.
        3. `password` of Customer.
        
        Transaction from Customer to ST.
    3. Payout fixed fee or royalty. DS was participated in RFS.
        Receives:
        1. `DIN` of RFS.
        2. `DIN` of AO.
        3. `password` of ST.
        4. `blockchain_address` of DS 2.
        5. `amounth` of fixed fee or royalty part, which is earned by DS 2.
        
        Transaction from ST to DS
        


## Blockchain Contracts

### Notebook/DataSet/TrainedModel (AO)

The contract is used each time someone buys the source code of object.

Creation AO:
1. DS-1 uploads AO.
2. D-API receives AO and saves it into the GCS.
3. D-API sends the request to C-API with all shared properties and creates the AO's contract there. C-API returns `DIN`
4. D-API saves `DIN` in PostgreSQL.

#### DS1 sells the source code to DS2.

Purchasing AO:
1. DS-2 clicks on "Buy" button of the AO and enters his `password` of blockchain.
2. UI sends the `blockchain_address`, `password` of DS-2 and `DIN` of AO.
3. D-API transfers received data along with blockchain `password` of ST into "Buy source code" endpoint.
3. C-API creates the transaction in blockchain.

Downloading AO:
1. DS-2 clicks on "Download" button of the AO.
2. UI sends the request to D-API for getting the AO source-code.
3. D-API gets `blockchain_address` of DS-2 and `DIN` of the requested AO. 
    So if user is not authenticated in D-API (i.e. UI) then here will be an error.
4. D-API sends a confirmation request into C-API.
5. C-API checks in blockchain if the transaction of `DIN` and `blockchain_address` exists.
6. C-API confirmed the existence of the transaction 
7. D-API requests the GCS and transfers the file of AO.

### Request for Solution (RFS)

RFS creation.
1. Admin creates RFS and defines value of `fixed_fee` and `royalty`.
2. UI sends data to D-API
3. D-API creates Contract "Solution" to ST via C-API. In the creation flow will be defined values for prices.
    As the result DIN will be saved into PSQL's RFS.
    
\[On fixed fee]
Customer pays for RFS:
1. Customer enters his blockchain `password`

#### Solution approach
    
First Data of RFS from Customer
1. Customer uploads his data to RFS. Customer presses 
2. UI sends Data and assigns to Solution or SubSolution and RFS.
3. UI sends a request to D-API to make payment of fixed fee (if defined) or royalty (if fixed fee is not defined).
4. D-API makes request to C-API, passes the DIN and blockchain password and defines that it is fixed fee or royalty (if fixed fee is not defined).

Uploading Notebook or Trained model by DS.

Admin designs pipeline of execution
1. Admin clarifies step-to-step what should be executed, ensembled and evaluated.
2. Admin starts an execution.
3. After the full process of execution the participation of notebooks/trained model is evaluated.
4. D-API requests the C-API and proceed payment from ST to DSs by evaluated amount.

## Customer uploads new data for an active RFS

RFS was created with fixed fee and royalty. 
Customer has uploaded his data to RFS as like I described [above](#solution-approach). 
DSs inserted Notebooks and admin created step-to-step pipeline and executed once the flow for a data which 
was initially uploaded by customer. 

In the next month or next custom period Customer uploads new batch of data:

1. Customer opens RFS, uploads Data.
2. D-API saves new files (matrices) 
3. Customer passes blockchain password.
4. UI requests D-API with blockchain password.
5. D-API requests C-API with: type=royalty, DIN="", blockchain_address of Customer.
6. D-API gets success response from C-API and marks in PostgreSQL that payment was successful for the new batch of data.

Admin initiates an execution of the pipeline with the new batch of data or by CRON.