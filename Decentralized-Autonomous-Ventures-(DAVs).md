### VΞNTURΞ ΞQUITY ΞXCHANGΞ | Decentralized Autonomous Ventures (DAVs)


_‘Decentralized Autonomous Ventures’ (DAVs) are entities in which stakeholders participate in a Turing-complete contractual set of bylaws and shareholder rights deployed on the decentralized Ethereum consensus computing network_
***
**Context of Financial Markets**

What the Limited Partnership (LP) did for private equity today might be what the Decentralized Autonomous Venture (DAV) does for private equity tomorrow.

In the context of historical perspectives on private capital flows, it is quite imaginable to foresee another large increase in private capital flows in confluence with disrupting technology; especially decentralized autonomous services.

DAVs have the potential to be highly liquid, low cost and low barrier to entry, transparent, investment vehicles with built-in, automated checks and balances and shareholder protections. These features are rationally important to potential investors and market participants.


***
**Anatomy of a Decentralized Autonomous Venture**

Decentralized Autonomous Ventures are comprised of a set of Turing-complete contracts, with each contract providing a functionality specific to a task.

Example: Venture Solidity contract

```
contract Venture {...}
```

This example, although basic, provides the basis for thinking about what a Decentralized Autonomous Venture (DAV) consists of; simply, a DAV might be a single contract. Or it might consist of set of contracts, as in the next example.

Example: Venture inherits contract properties of Directed.

```
contract Directed {...}
contract Venture is Directed {...}
```

This set of contracts is also considered a DAV; although, a fully-featured DAV is likely to consist of several contracts and make use of library contracts to extend its functionality.

Example: Financial Ratios Library Contract
```
library FinancialRatios {
    function GrossProfit(uint Revenue, uint CostOfSales) returns (uint){
        return uint(Revenue - CostOfSales);
    }
}

contract FinancialStatements {
    // Pretend 'revenue' and 'cos' values are set from a getter function;
    uint public revenue = 100; 
    uint public cos = 50; 
}

contract Venture is FinancialStatements {
    function Venture(){...}
    
    function calc() public returns (uint){
        // FinancialRatios is a library with functions we can call from within the Venture contract. e.g. GrossProfit()
        return FinancialRatios.GrossProfit(revenue, cos);
    }
}
```

