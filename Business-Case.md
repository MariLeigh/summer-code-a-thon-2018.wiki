**Section 1 - Problem Statement**

In 2015, 230 million people engaged in the remittances market, with a value of over 500 billion dollars. While there is currently a lot of attention on the space for reducing the cost of sending money to family/friends across borders, there are many people that do not engage in this market due to a lack of trust or validation that money will be used in the intended way. 

Imagine a marketplace where remittances for goods and services didn't require a trusted relationship between the individual sending the money and the person receiving the service. 

Normally remittances are sent between trusted family members - Family Member A in the United States sends Family Member B in Tanzania a previously agreed upon amount of Money and Family Member A trusts that Family Member B will use the funds for goods and services that will support the well-being of the family, such as paying rent or purchasing groceries.

**While many, many people in addition to the 230 million would likely be willing to engage in supporting others needs and well being across boarders, due to a lack of trust and ability to validate transactions of money for goods/services from afar, a large population is excluded from engaging.**

In this new market place, Family Member B would post needed groceries, and I as a complete stranger, could arrange to purchase these groceries from the grocery store (the Vendor), and get confirmation of when those groceries were received by Family Member B.

This concept can also be taken down to a domestic scale - How many times have you been asked for money on the street, but were unwilling to give it to the person because you weren't confident as to where they were going to spend it? Would they use it to buy food or would it go to drugs or other illicit activities? How could a sender, a vendor, and a receiver work together to ultimate fulfill a need of the receiver without there being doubt around how the money of the sender is being used? 

**Current Solution**

The classic solutions for remittance sending present several of the issues mentioned above:

* Bank transfers: This requires the sender to know the bank account of the receiver and trust that the money sent will be used for the intended purposes, like in the case of sending money to family and friends. Bank transfer can take several days to clear and carry substantial fees, in particular in the case of international transfers.

* Money transfer services: Companies like Western Union or Xoom offer to send money in person or online by working in conjunction with banks and other outlets that perform the role of intermediaries to deliver the money. As with bank transfers, the sender needs to know the identity and the account of the receiver and trust that the money will be well used. These services also charge fees but the transfers can be executed in a more expedited manner, in some cases even in the same day, but sometimes they require a physical presence in the location to deliver the money in person or a partnership with a local bank, which limits the locations that the service can reach.

* NGOs: Donating money to a non-profit organization that does work on the ground in a location that the sender wants to help does not require to know the identity of the specific people that will receive the goods, but there is also not a lot of clarity around how the money is spend. Non-profits have overhead and it is difficult to determine how much of the sender's money is actually spend on goods. This is also an inefficient process as it could potentially take months for the receivers to see the benefits.

BitPesa's [TransferZero](https://public.bitpesa.co/solutions/transferzero/) looks like it might provide the platform for launch a remittance application - but I don't see evidence of supporting the problem statement above.

WeCount: https://www.geekwire.com/2016/wecount-app-enables-direct-donations-essential-items-homeless-people/ looks at providing goods and services to the homeless population in Seattle
**Why Distributed Ledger Technology?**

DLT would help solve the issues presented in the previous scenarios because several of its features were designed with focus on those problems:

* It can allow transactions between parties that do not know/trust each other: Parties can be identified uniquely by their addresses/keys so it's not necessary for senders/receivers to know each other directly.

* With the use of keys, assets/goods/services can be transferred and documented in the immutable ledger: Every transaction is stored as part of the Blockchain along with the identifiers of the sender/recipient of the transactions, which allows for easy auditing if needed.

* Decentralization: There is no need for any party to have a physical presence in location, senders/vendors can be anywhere in the world and receivers can be part of the network as long as they have an access point to the internet, like a smartphone.

* Fraud prevention: With the use of smart contracts, senders and vendors can guarantee the integrity of the transactions. A vendor won't get paid until it sends the goods to the receiver, and a sender cannot back out of a transaction after the fact because the ether will be held in escrow and send to the vendor immediately as soon as the conditions of the contract are met.

**Opportunity/Justification - PENDING**

_Use this section to give details that support the value of pursuing these user stories using distributed ledger technology. Some examples of information that might be included here are applicable market segments, workloads, user bases, etc. and any associated data._

**Section 2 - User Stories and Requirements - SEE TRELLO FOR LATEST UPDATES**

**MVP: looking to do transaction for 1 item for 1 person**

Donor

* registers for an account (including their wallet information) - Added to Trello
* browses catalog of items - Added to Trello
* can select one item to pay for - Added to Trello
* can check out - Added to Trello
_*  during check out - call to smart contract is made, between donor and vendor and amount held in escrow
*conditions of smart contract - the vendor has shipped the product, requestor has received, expiration if not fulfilled, if vendor is out of stock or item is unavailable - Added to Trello

Vendor

* onboarding through an onboard page - (includes registration of wallet) - Added to Trello
* logs in and adds items to the catalog - Added to Trello
* Vendor can confirm that a product was shipped - Added to Trello
* vendor is notified when smart contract is met and funds have been deposited in the order history - Added to Trello

Example Unit: Groceries for 1 person for 1 week:
* This basket includes 1 pound of coffee, half pound of sugar, 4 cans of black beans, 2 cans of green beans, 2 pounds of quinoa, 2 pounds of pasta, 2 jars of pasta sauce, 4 cans of chicken, 1 bag of crackers, 2 cans of peaches, 2 cans of pears, 6 granola bars, and 1 package of chocolate chip cookies.

Receiver

* receivers can register (no wallet needed) but with some identifier for shipping, etc. - Added to Trello
* receiver can browse from available items and select what they need; prioritizing closer vendors (creating their wish list) - Added to Trello
* wish list has status (pending, on it's way etc.) - Added to Trello
* user can confirm that they got the item - Added to Trello

**Workflow session from 6/10**

Items to consider with each workflow:

* Calls
* Elements
* Page

RECEIVER
1. Receiver lands on catalog page
*pages: catalog page - includes items available to everyone; wish list - unique to the
2. Receiver can select the item that is placed on wish list
*in list: item, vendor, location of vendor, cost, rating, picture
Once item is selected - where does that data live - Perla to review
3. Modal pops up to be able to select item
*Press button to "Save to my wish list"
*Deletion of item will be possible from catalog page
QUESTIONS:
*Can we use just blockchain for the back end on this workflow or will we need another DB solution - Perla is looking into this

DONOR
1. Donor starts on catalog page that shows only items that are on someones wish list
2. 2-step confirmation of purchase with legal warning/awareness
*selects item
*clicks purchase
*Legal detail/confirmation screen pops up
*user clicks to confirm transaction
*confirmation screen - your transaction is complete with status pending

VENDOR - See Trello

Form
*shipment #
*date
*timestamp
*check box for pick up

DB solutions
* We figured out how to connect Ganache to Metamask in order to use the test keys that Ganache provides, this is done in the Settings of Ganache by changing the port number to 8545 and then changing the settings in Metamask to use port 8545, this is fine for private testing purposes but for general testing purposes we have decided to use Ropsten as our test network instead since Swarm cannot connect to Ganache. Rashin and Laura already have nodes in the Ropsten network and can connect to Swarm, Perla to set up a Ropsten node and deploy the smart contracts there.: https://swarm-guide.readthedocs.io/en/latest/introduction.html
* Using Swarm - everyone that writes files to Swarm as to have a node - likely solution will be for RemitMart to have nodes created an allocated to people

* Smartcontracts will store hashes and will hold data for specific vendor, donor and item
3 types of smart contract
When a donor wants to select an item
When a vendor has to be paid (after the donor selects it and receiver marks it as received)
When the the vendor adds items to the catalog

**Test network solution**

* We will be using Ganache:https://truffleframework.com/docs/ganache/using

In the final MVP - front end will call Swarm

_Please explain this use case using actors and interactions and assuming the ideal distributed ledger technology exists. You can tell one or more user stories if they are inter-related. Please list requirements per user story. It would be useful to explain where the use of the distributed ledger begins. For example, in a use case for prescription drugs, it would be valuable to ensure: * The manufacturer has sourced the correct ingredients * The manufacturer has combined the ingredients correctly * The manufacturer has tested the finished product and recorded the results for later audit * The finished goods are tracked to ensure the end user received exactly what the manufacturer shipped However, these could all be different use cases addressed with different solutions. So, it's important to explain where the problem starts and where distributed ledger technology would help._

**COPY**
RECEIVER
* Copy for Receiver on screen 2 - IN PROGRESS
Link to Mozilla
* Copy for Receiver on screen 6 - IN PROGRESS
check back in 2-3 to confirm shipping or that you need to order another item
* Steps for using metamask

DONOR
* Copy for Vendor on screen 2 - IN PROGRESS
* Copy for Donor on screen 4 - IN PROGRESS
non refundable, final price, purchase

VENDOR
* Copy for Donor on screen 2 - IN PROGRESS
You are about to change a lift in your community. Anyone around the world can purchase your goods for someone in need.  All you have to do is list your items, document the shipment, and get paid!

A couple of requirements to sell in RemitMart: An **Ethereum Account** and **Metamask downloaded** - once downloaded you'll come back here and get your RemitMart Account set up.

* Copy for Donor on screen 6 - IN PROGRESS
check back frequently

**Section 3 - Future Requirements For Consideration (not for MVP) - IN PROGRESS**

* vendor can update a unite description as needed
* vendor is able to change list of available items if time is out of stock or unavailable - check box for out of stock to temporarily remove it from the list
* vendor offers a pick up option in addition to shipping
* send notifications to donor and vendor to keep them updated on progress of the transaction
* create a rating system for receivers or vendors (to mitigate potential fraud, ie people receiving the product, but not logging it as received)
* for the receiver provide pick up points for when a physical address isn't available
* for the receiver when selecting items, be able to prioritize by urgency of need and time sensitivity
* for the receiver, have a default wallet created in case there is someone that wants to send them money, and not assets/items
*scoping down the catalog to specific items
* there will be 3 types of accounts: for donor, receiver, vendor
* For the receiver, as a fraud prevention mechanism, we could give receivers the ability to create a new order only once they have received the item
*what is the payment mechanism to sustain the network? Charging donors? Vendors? Both?
* trading between receivers
* How do we track inventory of items and how it impacts the smart contract for vendor adding items
* are there options to not use smart contracts for vendors adding items or for donor selection of items?
* Where will the  IPSF call live? - likely in the webpage content
*  In order to monetize the app and incentivize the vendors to pay fees we can provide them with data reports around their items like: which are the best selling items, what is the country/regions/cities that they ship the most to, what is the country/regions/cities of the donors that pay for the most orders, etc. To help them make their offerings more attractive to both donors and receivers. This is something that we should add to the business case document as a future feature, it would also require some data scraping from the transactions in the Blockchain
* Mobile app to facilitate access to people in developing countries and using Status as mobile entry point into the mobile application: https://status.im/
* Chatbot enabled functionality to allow folks to connect directly and connect a need to vendor/donor within a chat interface
* Onboarding video using Animaker
* an email notification to receiver that they need to log into the website to confirm the order
* Receiver will be automatically signed up for an Ethereum wallet as part of the onboarding - decided this is not part of MVP

**Questions**
-First of all I was not sure if the application is going to be fully decentralized or just the blockchain part? I mean are we going to serve the front end in a decentralized way too?
* A centralized front end is possible, but there are limitations: a special browser is needed AND we'd have to manage private keys
* Ethereum swarm is used for most applications at this time
* Metamask is used in a decentralized solution
* proposal is to stay with IPSF for now and then move to Ethereum swarm

-Are we going to use IPFS for storing any kind of data? (items, users and their properties , users history,  rating…) 
* yes, we are using IPFS to store all data front end pages and back end data
-If we’ll use IPFS for storing every types of data, are all their hashes going to be stored in the blockchain or somewhere else?
* Yes, the hashes for all data will be on blockchain along with the state of the smart contract

Receiver Node
* Ask for Anna: how can we use Infura or Metamask to leverage the ethereum nodes from a cell phone, and still be able to have an account for the receiver 1) they don't need to install their own node 2) they can still have an account

* Receiver page will be a wrapper on top of this functionality
* Anna to look into the whether the wallet is needed for a receiver

_It is useful to specify requirements that should be considered but may not be apparent through the user story and usage examples. This information will help the developers be aware of any additional known constraints that need to be met for adoption of the newly implemented features/functionality. Precise specifications of the requirements make a developer's job much easier, so when in doubt, consult a technical expert. Example of the requirements not obvious thru user stories: performance, hardware, connectivity, privacy etc._

**Section 4 - Assumptions**
* for mvp - vendor is shipping in country
* vendors in our marketplace can deal with things like taxes and import/export fees if they are trying to ship items to another country
* donor has a wallet and has ether in order to start
* vendor is trusted
* vendor can ship product to requester
* receiver is who they say they are (we are not validating identity), and that they have a physical location to ship to
* monetary value will remain consistent
*For a receiver have a webpage that displays their wish list
*For receiver and donor, have a rating system for vendor in item list so they can use that information in their decision making
* For receivers looking at the catalog, limit showing items to those that are in a certain geographical area
Donor
*mini donor dashboard at log in to see status of all transactions
*what data will be required for fulfilling the smart contract at each step of the process

**Section 5 - External References and Glossary**

References:

* https://www.economist.com/special-report/2018/05/03/the-battle-for-the-remittances-
* https://qz.com/775159/theres-a-500-billion-remittance-market-and-bitcoin-startups-want-in-on-it/
* https://en.wikipedia.org/wiki/Remittance
* https://www.invisionapp.com/blog/user-experience-blockchain/?utm_campaign=Weekly%20Digest&utm_source=hs_email&utm_medium=email&utm_content=58417390&_hsenc=p2ANqtz-8B3sdUR9deuDNL9QOY2nlxqlHAa4l0fCz58Zu2Jll2qNKtd9ZcfmzUF3XMljr4g2ZDAcNi3lhz5885xhIOpCgK7EXmhg&_hsmi=58417390
* http://bitcoinafrica.io/bitcoin-in-africa/

Alternative DB (for future consideration:
* Cloud solution is an alternative
* Big Chain DB
* Ties DB

_Please use this section to add references for standards or well-defined mechanisms. In particular, if any of your requirements specifically call for the implementation of a standard or protocol or other well-defined mechanism, use this section to list them. Additionally, if your use case needs non-standard consensus mechanisms or cryptographic tools, please include technical material here, or references to technical material (i.e. a link to an eprint paper with security proofs). Remember, the burden of proof for security or consensus of non-standard mechanisms will be placed upon the proposer rather than the evaluator of the proposal, so be verbose here if necessary. It is highly suggested that you define any terms, abbreviations that are not commonly used in order to ensure that your user story is understood properly._

_Provide a list of acronyms, their expansions, and what they actually mean in general language here. Define any terms that are specific to your problem domain. If there are devices, appliances, or software stacks that you expect to interact with Hyperledger, list them here._

**Section 6: Questions to Answer/future considerations**
* Does a wallet have API functionality for the website to connect with?
* What happens if the package doesn't arrive? - how do we mitigate risk to vendors
* A use case for variable cost services would be interesting to think about  - ie (wanting to pay to a series of medical treatments when the cost is unknown upfront or I have no running water and need to call a plumber, but I need to know that there is funding to pay them otherwise, I'll do a workaround of bringing water in from elsewhere, or in general with aid disbursement - wanting money to be spent wisely and that the work is validated). 
*what will our backend look like? - All blockchain based or a DB for items, etc? Like

A smart contract seem to lend itself to this type of set up where the money is put in escrow and then releases to the medical provider or plumber once the service/treatment in complete. We'd have to think through the incentive of the vendor to perform services in advance of getting paid.

The idea would be to have a receiver put out a request --> a donor/pool of donors would be able to put the money up front --> a vendor could either be asked to pick up the agreement, or in the case of a plumber, they could self select to engage on the work.

This escrow fund could be contributed to by a pool of donors

* How are the 3rd party supply chain service providers (delivery companies or mail services) monitored and controlled so that they aren't overcharging? I know that this can be an issue for a number of impoverished areas and controlling their margin via the blockchain may lead to limiting the number of providers willing to work with the vendors

Images: See Slack Channel for Images: https://shescoding.slack.com/messages/GC4RGNNC9/files/UBL4269TK/?