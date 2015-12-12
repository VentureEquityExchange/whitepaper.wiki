### VΞNTURΞ ΞQUITY ΞXCHANGΞ | Decentralized Autonomous Ventures (DAVs)


_‘Decentralized Autonomous Ventures’ (DAVs) are entities in which stakeholders participate in a Turing-complete contractual set of bylaws and shareholder rights deployed on the decentralized Ethereum consensus computing network_

***
**Anatomy of a Decentralized Autonomous Venture**

Decentralized Autonomous Ventures are comprised of a set of Turing-complete contracts, with each contract providing a functionality specific to a task.

Example: Venture Solidity contract

```
contract Venture {...}
```

This example, although basic, provides the basis for thinking about what a Decentralized Autonomous Venture (DAV) consists of; simply, a DAV might be a single contract. Or it might consist of set of contracts as in the next example.

Example: Venture inherits contract properties of Directed.

```
contract Directed {...}
contract Venture is Directed {...}
```

This set of contracts is also considered a DAV; although, a fully-featured DAV is likely to consist of several contracts and make use of library contracts to extend its functionality.

Example: Library Contract
```
library FinancialRatios {
    function GrossProfit(uint Revenue, uint CostOfSales) returns (uint){
        return uint(Revenue - CostOfSales);
    }
}

contract FinancialStatements {
    uint public revenue = 100; 
    uint public cos = 50; 
}

contract Venture is FinancialStatements {
    function Venture(){}
    
    function calc() returns (uint){
        return FinancialRatios.GrossProfit(revenue, cos);
        
    }
}
```

