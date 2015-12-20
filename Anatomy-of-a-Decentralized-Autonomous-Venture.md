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
        ...
    }
    
    ByLawsConfig public bylaws;
    
    function Bylaws(){
        bylaws.ORT = 67/100; // ORT == Ordinary Resolution Threshold; default is >67% vote
        bylaws.EORT = 90/100; // EORT == Extra-Ordinary Resolution Threshold; default is >90% vote
        bylaws.ORL = 5; // ORL == Open Resolution Limit; Sets the limit of open resolutions possible.
        bylaws.equalWeighted = true; // false == shareWeighted; defaults to equalWeighted amongst directors
        ...
    }
}
```

The Bylaws contract establishes variables that are used by subsequent contracts, such as the Directors and Voting contracts. The default bylaws of a DAV can be set through a extra-ordinary resolution vote by the directors of the DAV. 

For example, if the directors of the DAV wanted to decrease the default Extra-Ordinary Resolution Threshold (EORT) of 90% to 80%, the directors would need to pass an extra-ordinary resolution at >90% vote majority to do so.

By allowing the bylaws of a DAV to be set through voting, the DAV itself is a programmable entity. This allows the DAV to be a flexible entity, in which the directors can setup bylaws according to their preferences- much like how the bylaws of a legal entity like a Limited Partnership or Limited Liability Company can be established with defined rules.

***

The Decentralized Autonomous Venture itself has a 20 byte address, which looks something like: 

`0x52138b855008953f3e59f4dbffc12057a4cce0de`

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
