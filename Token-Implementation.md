## Business Requirements: 

### The following are the business requirements for Two-Token Model implementation: 

1. Leverage control and transparency of blockchain to encourage DS to compete and collaborate 
2. Create a token (`KAI`) that maintains asset registration and authority, control access, and is the internal credit and instrument of accounting
3. Create a token (`GRIDai`) that maintains value of AOs to support investment and purchase of license
4. All Solution Contracts are registered on chain. Information registered on chain includes all Notebooks contained in the solution, each Notebook's `contribution` to the canonical solution, each Notebooks `contribution` to the canonical solution + client loaded data, the corresponding `blockchain_address` of each contributing DS, and client contract terms, including client `blockchain_address`, and payment details. 
5. Be able to show the `contribution` of every Notebook included in a `SolutionContract` at any given time, but only register `contribution` on blockchain when client executes notebook. 
6. All transactions involving use of Notebooks, whose state is set to “Publish” and are included in `SolutionContracts` shall be registered on chain 


### Prerequisites: 

1. **`GRIDai` Tokens**: `GRIDai` will be the unit of account for all economic transactions within the Shortest Track Ecosystem. `GRIDai` will be implemented as an ERC20 token and will serve as the basis of interoperability with other digital services. Supply is fixed. And the total supply of the token will be minted one time. `GRIDai` is expected to trade on cryptocurrency exchanges

2. **`KAI` Tokens**: `KAI` is a non-ERC20, non fungible token and will only be used on ST Platform. Its function is as a proof of stake and proof of work on ST platform. Supply is potentially unlimited, and is minted by `SolutionContract` whenever a client pays/executes a Solution. `KAI` acts as an internal credit and is an instrument of accounting that registers on chain the distribution of client royalty payments. DS earn `KAI` according to their contribution and investors earn `KAI` according to investment. `KAI` entitles the holder to a portion of `GRIDai`in the SolutionPOOL at specified exchange periods, where the rate of `KAI` to `GRIDai` is determined by the supply of `GRIDai`. During the exchange period where `KAI` is swapped for `GRIDai`, `KAI` is burned. Since `KAI` is a non-fungible token, no tokens need to be issued. Instead `KAI` is implemented as a smart contract of its own that persists only between `SolutionContract`s, `DSContract`s, and `iContract`s. 

3. **`NotebookContract`**: This is the smart contract for Notebooks. `NotebookContract` registers the Notebook's contained AOs, `DIN`, `performance_metric`, author's `blockchain_address`, and collaborator's `blockchain_address`. Every Notebook has their own instance of `NotebookContract`.

4. **`SolutionContract`**: The `SolutionContract` is a collection of Notebooks tied to a business problem. The `SolutionContract` registers all relevant client contract terms, and all containing Notebooks. Each `SolutionContract` is the mediator contract that distributes value from the `SolutionPOOL` to users. The `SolutionContract` does this by creating `KAI` tokens according to the amount of ‘work’ involved in contained Notebooks and distributes them to the appropriate users. Every Solution has its own instance of `SolutionContract`.

5. **`SolutionPOOL`**: `SolutionPOOL`S register/hold value associated with a `SolutionContract`, which is exchanged for `KAI` tokens. Buying, renting, investing, and submitting work to solutions all increases the size of the POOL. Every `SolutionContract` has its own instance of `SolutionPOOL`.
6. **`DSContract`**: This is the Data Scientist Smart Contract. `DataScientistContract` holds tokens (`KAI` and `GRIai`) and interacts with `SolutionContract` to record DS contribution and royalty for all `SolutionContract`s. Every DS has their own instance of `DSContract`. 
7. **`iContract`**: This is the investor’s smart contract. `iContract` holds tokens (`KAI` and `GRIDai`) and interacts with `SolutionContract` to record investor stake in solutions and royalty for `SolutionContract`. Every investor has their own instance of `iContract`. 

> **NOTE:**
* `KAI` is not a fungible token, and therefore it is simply a smart contract that persists between the `SolutionContract`, `DataScientistContract` and `iContract`.
* in #4, ‘work’ refers to the collective contributions of each participant in the `SolutionContract`, so the more ‘work’ done the more `KAI`. 
* Each issue of `KAI` and subsequent burn is implemented by a change in the state of the appropriate smart contracts
* Since each `KAI` issue corresponds with a payment, the users receiving `KAI` should pay for the cost of changing the state of their smart contracts, instead of getting the marketplace to pay for it. 

### Shared Properties

Each User (DS, Customer, Investor) has: 

* Unique `blockchain_address` and D-API keeps it in PostgreSQL
* Unique `hash_key`, which is required by a user every time access is requested for encrypted elements (Notebooks, Solutions, etc). Every `hash_key` is shared with user once upon sign up and not stored in PostgreSQL

Every DS and Investor has:

* Smart contracts that registers user details (`blockchain_address`), `contribution`, and amount earned on chain (later will act as a wallet). 

Every Notebook has:

* An author
* A collaborator (not strict requirement) 
* Algorithm coding
* Links to Solution
* Encrypted access which can be unlocked by the `hash_key` of the `blockchain_address`es granted access to that notebook
* `performance_metric` and `contribution`: `performance_metric` is calculated when admin evaluates contained algorithms on chain using canonical dataset, and `contribution`is calculated when notebook is included in an ensemble. 
* `NotebookContract` which registers all above fields on chain when notebook is executed by cleint

Each Solution has a:
*  Notebooks and/or Notebook ensemble
* `SolutionConract`
* `SolutionPOOL`

### KAI Token Lifecycle Use Case:

1a. Client pays to access Solution and payment added to `SolutionPOOL`

1b. Solution is executed/downloaded by client

2. `SolutionContract` registers `contribution` of every `NotebookContract`in ensemble

3. `SolutionContract` issues `KAI` proportional to total `contribution`and `performance_metric` in `SolutionContract`

4. `SolutionContract` distributes `KAI` to `DataScientistContract`s proportional to each of DS Notebook's `contribution` and `performance_metric` contained in `SolutionContract`

5. `DataScientistContract` registers `KAI` balance and $ payable (essentially a blockchain registered invoice) 

6. All `KAI` is burned. 

--with payment channels---

7. DS exchanges `KAI` for `GRIDai` in `SolutionPOOL` (proportional to rate set by `SolutionContract`)

8. `DSContract` receives `GRIDai` and all `KAI` is burned

*Process Repeats*
