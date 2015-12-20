### Decentralized Autonomous Ventures (DAVs) | Anatomy

**Anatomy of a Decentralized Autonomous Venture**

Decentralized Autonomous Ventures are comprised of a set of Turing-complete contracts, with each contract providing specific functionalities, such as a contract for voting functions. Contracts of a DAV can inherit properties and methods from other contracts, referred to as derived contracts.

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

The Bylaws contract establishes variables that are used by subsequent contracts, such as the Directors and Voting contracts. The default bylaws of a DAV can be set through an extra-ordinary resolution vote by the directors of the DAV. 

For example, if the directors of the DAV wanted to decrease the default Extra-Ordinary Resolution Threshold (EORT) of 90% to 80%, the directors would need to pass an extra-ordinary resolution at >90% vote majority to do so.

By allowing the bylaws of a DAV to be set through voting, the DAV itself is a programmable entity. This allows the DAV to be a flexible entity, in which the directors can setup bylaws according to their preferences- much like how the bylaws of a legal entity like a Limited Partnership or Limited Liability Company can be established with defined rules.

****

The Decentralized Autonomous Venture itself has a 20 byte address, which looks something like: 

`0x52138b855008953f3e59f4dbffc12057a4cce0de`

Since the DAV has its own address, in which no director intrinsically controls, it can be setup as the 'arbiter' account. As such, we can create modifiers for functions that protect access to certain functions that only the DAV itself can execute. For example:

```
modifier isDAV { if (directors[msg.sender].account == DAV) _ }
```

This modifier can be applied to internal functions in which only through director voting and subsequent execution by the DAV (so that no director has access to the function) can the function be successfully called. For Example:

```
function issueShares() isDAV internal returns(bool){...}
```

In the above example, the DAV is the only account that is allowed to issue shares to the market (yes, there is a contract for that too). Through democratic vote, the directors of the DAV can decide whether to issue shares and the DAV will call the appropriate internal function. This protects against any one director having absolute power in the DAV by establishing permissible functions.
***

Through contract inheritance and derivation, the main 'hub' contract of the DAV is the Directorate contract.

The Directorate contracts provides public functions that build upon the individual derived contract methods. For example:

```
import "Bylaws.sol";
import "Shareholders.sol";
import "Exchange.sol";
import "Directors.sol";
import "Voting.sol";
import "Vesting.sol";

contract Directorate is Bylaws, Shareholders, Exchange, Directors, Voting, Vesting {
    function Directorate(){}
    ...
}
```

Directorate has access to the functions and data stored in Bylaws, Shareholders, Exchange, Directors, Voting, and Vesting. This allows Directorate's functions to be comprised of several derived contract methods, creating even more complex functions.


***

In addition to derived contract methods, DAVs can call outside solidity library functions. For example: 

```
library SortingAlgorithms {
    function selectionSort(uint[] arr) returns (uint[]) {
      uint minIdx; 
      uint temp;
      uint len = arr.length;
      for(var i = 0; i < len; i++){
        minIdx = i;
        for(var j = i+1; j<len; j++){
           if(arr[j]<arr[minIdx]){
              minIdx = j;
           }
        }
        temp = arr[i];
        arr[i] = arr[minIdx];
        arr[minIdx] = temp;
      }
      return arr;
    }
    
    ...
}

contract DAV {
    function DAV(){...}
    
    function sort(uint[] arr) internal returns (uint[]){
        return SortingAlgorithms.selectionSort(arr);
    }
}
```

The SortingAlgorithms library in this case provides access to sorting algorithms, such as selection sort, which might be helpful when ordering an unordered array of unsigned integers. While a function like this might be better provided internally as part of a derived contract's methods; here we could create a library of sorting algorithms that publicly provides the service.