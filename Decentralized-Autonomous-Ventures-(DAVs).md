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

***
```
/*
Establish control of the Venture via a derived 'DirectedBy' contract;
The constructor function provides the ability for a director to be set 
at time of deployment; However, none may need to be set.

The DirectedBy contract is included in the Venture bytecode, address(this) is inherited
by Venture;

address(this) == Decentralized Autonomous Venture's address;
the Venture has the self-autonomy to engage with `isDirector` modified functions;


*/
contract DirectedBy {
    struct Director {
        string name;
        address account;
        bytes32 role;
        uint ownership;
    }
    
    mapping(address => Director) public directors;
    address public DAV;
    address public Founder;
    
    event directorsAmended(string _n, address _a, bytes32 _r);
    
    function DirectedBy() {
        
        /* Founder is partner in DAV */
        Founder = msg.sender;
        directors[Founder].name = "Founder";
        directors[Founder].account = Founder;
        directors[Founder].role = "founder";
        
        
        /* DAV is initial owner */
        DAV = address(this);
        directors[DAV].name = "DAV";
        directors[DAV].account = DAV;
        directors[DAV].role = "DAV";
        directors[DAV].ownership = 100;
    }
    
    function amendDirector(string _name, address _account, bytes32 _role) isDirector returns (bool){
        if(_account == 0x0)
            return false;
        directors[_account].name = _name;
        directors[_account].account = _account;
        directors[_account].role = _role;
        directorsAmended(_name, _account, _role);
        return true;
    }
    
    function transferOwnership(uint amount, address from, address to) isDAV returns (bool){
        if(directors[from].ownership < amount)
            throw;
        directors[from].ownership -= amount;
        directors[to].ownership += amount;
        return true;
    }
    
    function getOwnership(address director) returns (uint){
        return directors[director].ownership;
    }
    
    
    modifier isDirector { if (directors[msg.sender].account != 0x0) _ }
    modifier isComptroller { if (directors[msg.sender].role == "comptroller") _ }
    modifier isFounder { if (directors[msg.sender].account == Founder) _ }
    modifier isDAV { if (directors[msg.sender].account == DAV) _ }
}

//

contract Venture is DirectedBy {
    address public founder = msg.sender;
    function Venture(){}
    
    function addDirector(string _n, address _a, bytes32 _r) returns (bool){
        return amendDirector(_n, _a, _r);
    }
    
    function vestingSchedule() returns (bool){
        uint ownership = getOwnership(address(this));
        this.transferOwnership(ownership*25/100, address(this), msg.sender);
        return true;
    }
    
}
```