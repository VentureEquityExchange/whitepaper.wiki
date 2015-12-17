# To be Moved To DAV section

Uses and functions of the Initial DAV contact

**Funding Objectives**

```struct FundingObjective {```
 ```uint amount; - Amount that the DAV is planning to raise.```
```uint percentage; - Percentage of stock portion that will be offered.```
 ```bytes32 purpose; - How will the venture use the capital raised.```
```= }```

This function allows users to see the amount a DAV is planning to raise and the amount of stock that a DAV is offering. It also allows users to see why the specific company is seeking funds.order-matching mechanism inside the contract). Delegation would also exist Liquid Democracy-style, generalising the concept of a "board of directors".” -- https://github.com/ethereum/wiki/wiki/White-Paper#financial-derivatives-and-stable-value-currencies


**Debts of the company (DAV)**

 ``struct OutstandingDebts {``
        ``bool hasDebt; - Yes/No value to see if company has any debt value``
        ``uint shortTerm; - Debt value on a short term ratio.``
        ``uint longTerm;  - Debt value on a long term ratio.``
        ``uint interestRate; - Effective Interest rate on all debt (compound interest on this particular debt)``
        ``uint total; - Total amount of short and long term debt.``
    ``}``

This function of the DAV allows users to see if the specific company holds any debt on a relative time ratio and if so, what the interest rate is on a specific debt. Liabilities in data form help to understand how an organization is doing in relation to profit value.

**Domicile ( Location of the DAV)**

``struct Domicile {``
       ``bytes32 country; - Country that the DAV will be operating in.``
       ``bytes32 state; - State that the DAV will be operating in.`` 
       ``bytes32 city; - City that the DAV will be operating in.``
       ``uint latitude; - Geolocation coordinates of location. (Investor protection)``
       ``uint longitude; Geolocation coordinates of location. (Investor protection)``
    }

This function of the DAV allows investors to see what country the DAV will be operating in from state and city and even coordinates. This helps accurately assess legal implications and for users to selectively understand where and how a company is operating and if there is any risk involved.

**Is the company an Incorporated / Legal Entity?**

 ` struct LegalEntity { (`
        `bool isLegal; - Yes/No if it’s a registered legal entity.`
        `bytes32 entityType; - Type of legal entity (Limited Partnership, Limited Liability Company, etc.)`
    `}`

This function of the DAV contract allows investors to see if the company is incorporated or not. This helps in risk assessment. Both incorporated and unincorporated entities will be allowed, but it is up to the DAV to ensure they adhere to domiciled regulations.

**DAV Director Names and Profile.**

`struct Director {`
        `address director; - Ethereum address of the director of the venture`
        `bytes32 name; - Legal name of the director of the venture.`
        `bytes32 linkedin; - LinkedIn address of the director.`
    `}`

Director name is associated with the owner of the DAV, this method shows the investor the legal name of the DAV owner and some ulterior information such as information about the user that is issuing the DAV. The ethereum address of the Director will also be associated with the DAV since the director will be issuing the initial contract.

**DAV Revenue.**

`  struct Revenue {`
        `bytes32 period; - Period of time revenue has occurred.`
        `uint month; - Month of Revenue (Date and time).`
        `uint year; - Year of Revenue (Date and Time).`
        `uint revenue; - Amount of revenue (Number).`
        `bytes32 denomination; - Currency denomination.`
    `}`

This method of the DAV smart contract shows the revenue over a period of time that the DAV has accumulated this gives investors an idea of the revenues of the business over a period of time and in a relatable currency denomination. This can be a normal currency value or it can be valued in an ethereum or Bitcoin equivalent.


**Gross Profit of the DAV.**    

`struct GrossProfit {`
        `bytes32 period; - Period of time that gross profit has occurred.`
        `uint month; - Month of gross profit that has occurred.`
        `uint year; - Year of gross profit that has occurred.`
        `uint grossProfit; - Amount of gross profit that the organization shows (Number).`
        `bytes32 denomination; - Currency denomination of profit.`
    `}`

This method of the DAV contract shows gross profit so it allows investors so see specific reports of a company's gross profit along with the month and year published along with a denomination of value that can either be similar or comparable to other methods such as revenue.

**Intellectual Property. (Owned by the DAV/Company).**

struct IntellectualProperty {
   ed by the holder and any specific voting rights that go along side the user and the DAV.

**Bids by Users of the Venture Equity.**

`struct Bid {`
        `address bidder; - Ethereum address of the bidder on the venture.`
        `uint amount; - Amount of Ethereum on the specific bid.`
        `uint date; - Date of the specific bid in relation to blockchain and the network.`
    `}`

This method of the DAV shows the buy orders of particular investors. Users have to have an escrow amount held in ethereum to buy the stock at a particular price. The date and specific bid is also correlated to the blockchain and thus the network.


**Shareholder Value.**

`struct Shareholder {`
        `address shareholder; - Specific shareholder address linked to the DAV (Shareholders ethereum Address).`
        `uint shares; - Amount of shares owned by the shareholder`
        `uint votes; - voting weight ratios can be 1:1 or 1:x number of shares held.`
    `}`

`mapping(address => Shareholder) public shareholders;`

Shareholders that own specific DAV’s will be linked and interact with the DAV contract, this value holds the Ethereum address of the shareholder linked to the DAV contract along with the amount of shares owned.
