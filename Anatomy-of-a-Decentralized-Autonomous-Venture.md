### Decentralized Autonomous Ventures (DAVs) | Anatomy

**Anatomy of a Decentralized Autonomous Venture**

Decentralized Autonomous Ventures are comprised of a set of Turing-complete contracts, with each contract providing a functionality specific to a task. Contracts of a DAV can inherit properties and methods from other contracts, referred to as derived contracts.

The most derived contract in a DAV is the 'Bylaws' contract. The Bylaws contract sets default variables that the DAV uses for internal operations. For Example:

```
contract Bylaws {
   struct ByLawsConfig {
        uint ORT;
        uint EORT;
        uint ORL;
        bool equalWeighted;
    }
    
    ByLawsConfig public bylaws;
    
    function Bylaws(){
        bylaws.ORT = 67/100; // ORT == Ordinary Resolution Threshold; default is >67% vote
        bylaws.EORT = 90/100; // EORT == Extra-Ordinary Resolution Threshold; default is >90% vote
        bylaws.ORL = 5; // ORL == Open Resolution Limit; Sets the limit of open resolutions possible.
        bylaws.equalWeighted = true; // false == shareWeighted; defaults to equalWeighted amongst directors
    }
}
```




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

contract Venture {
    function Venture(){...}
    
    function calc() public returns (uint){
        return FinancialRatios.GrossProfit(revenue, cos);
    }
}
```
