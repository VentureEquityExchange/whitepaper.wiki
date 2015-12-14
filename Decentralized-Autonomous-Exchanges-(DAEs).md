### VΞNTURΞ ΞQUITY ΞXCHANGΞ | Decentralized Autonomous Exchanges (DAEs)

_'Decentralized Autonomous Exchanges' (DAEs) are Turing-complete contractual settlement entities in which financial transactions, such as the buying and selling of equity ownership in DAVs, are executed and cleared on the decentralized Ethereum consensus computing network._


***

**Motivation for Decentralization**

Increasingly, the need for decentralized financial services has become vital to the growth and stability of financial markets globally. As witnessed in the 21st century, cyber attacks on centralized financial services can cause disastrous effects for market participants; in such cases, temporarily blocking services for market participants leading to increased market volatility. Or worse, out-right disabling access to the financial service and its associated benefits completely.

By decentralizing financial services through Turing-complete contracts on the Ethereum network, the risks associated with centralized services can be mitigated, thus increasing the security and stability of the financial service to the market participant, and ensuring the autonomy of the service itself.

***
**Motivation for Autonomy**

The purpose of financial markets is to discover price equilibrium of an asset in alignment with its fair value. In other words, when the nominal value of an asset is in alignment with its real value. 

In order for any market to operate efficiently, all market participants must have the autonomy to participate equally in the market. In economics, game theory asserts that if a game is unfair, participants will not participate in the game, unless the game is in the participant's favor or the participant is unknowing of the fairness of the game.

By extension, if a market participant does not have the autonomy to equally participate in the market, that market cannot discover price equilibrium, and the nominal value of an asset will be distorted from its real value.

The social, political, and economic results of a long-running inefficient market can be catastrophic.

By creating financial services through Turing-complete contracts in which all market participants agree to and may participate in equally, with equally deterministic outcomes, the financial service can ensure autonomy to all market participants.

Moreover, writing the financial service as Turing-complete contract on the decentralized Ethereum network ensures the autonomy of the financial service itself, thus ensuring the autonomy of market participants to engage with that service equally.


***
**Turing-complete Example of a Decentralized Autonomous Exchange (DAE) Contract**

The `Shareholders` contract below is a simplified example of a contract that keeps record of the Ethereum accounts that hold shares in the venture. It is used by the `Exchange` contract to autonomously execute transactions and maintain record of current shareholders. It also provides public transparency of ventures' shareholders.

```
contract Shareholders {
    struct Shareholder {
        address account;
        uint sharesHeld;
    }
    
    mapping(address => Shareholder) public shareholders;
    
    function Shareholders(){}
}
```

The `Exchange` contract provides a service to the venture itself; allowing shareholders to submit Ask orders, and potential investors to submit Bid orders.

This contract provides public functions for checking whether a bid/ask is 'In the Market', the current min/max of the open bids/asks, and provides functions for ensuring a bid/ask is valid.

Bids/Asks are executed by best-spread first; Remainder Bids/Asks remain outstanding, unless cancelled by the transaction owner.

```
import "Shareholders.sol";

contract Exchange is Shareholders {
    struct Ask { 
        address seller; **Sellers Ethereum Address**
        uint shares; **Integer(Number of share value that is placed as the seller).**
        uint price; **Integer(Of relative ask value that the seller confirms for as price).**
        uint date; **Interger(Number (Date) on contract date of settlement).**
    }   
    
    struct Bid {
        address buyer; **Buyers Ethereum Address**
        uint shares; **Integer(Number of share value that is placed as the Buyer).**
        uint price; **Integer(Of relative ask value that the buyer confirms for as price).**
        uint date; **Interger(Number (Date) on contract date of settlement).**
    }
    
    mapping(address => Ask) public asks;
    mapping(address => Bid) public bids;
    Ask[] public Asks;
    Bid[] public Bids;
    
    function ValidBid(address _buyer, uint _shares, uint _price) returns (bool){
        if(_buyer == 0x0 || _shares == 0 || _price == 0 || _buyer.balance < _price*_shares)
            return false;
        return true;
    }
    
    function ValidAsk(address _seller, uint _shares, uint _price) returns (bool){
        if(_seller == 0x0 || _shares == 0 || _price == 0 || asks[_seller].shares < _shares)
            return false;
        return true;
    }
    
    function SubmitAsk(address _seller, uint _shares, uint _price) returns (bool){
        if(!ValidAsk(_seller, _shares, _price))
            return false;
        uint dated = now;
        Asks.push(Ask({seller : _seller, shares : _shares, price : _price, date: dated}));
        asks[_seller].seller = _seller;
        asks[_seller].shares = _shares;
        asks[_seller].price = _price;
        asks[_seller].date = dated;
        return true;
    }
    
    function SubmitBid(address _buyer, uint _shares, uint _price) returns (bool){
        if(!ValidBid(_buyer, _shares, _price))
            return false;
        if(BidInMarket(_shares, _price))
            // true => determine best spread => execute;
            return true;
        
        
        // Push to Bids if order cannot be executed;
        uint dated = now;
        Bids.push(Bid({buyer : _buyer, shares : _shares, price : _price, date: dated}));
        bids[_buyer].buyer = _buyer;
        bids[_buyer].shares = _shares;
        bids[_buyer].price = _price;
        bids[_buyer].date = dated;
        return true;
    }
    
    function BidInMarket(uint _shares, uint _price) returns (bool){
       uint min;
       uint max;
       (min, max) = MinMaxAsk();
       if(min < _price)
            return true;
        return false;
    }
    
    function AskInMarket(uint _shares, uint _price) returns (bool){
        uint min;
        uint max;
        (min, max) = MinMaxBid();
        if(max > _price)
            return true;
        return false;
    }
    
    function SortAsks() returns (uint[] _sorted){
        uint[] asks;
        asks.length = 0;
        for(uint i = 0; i < Asks.length; i++)
            asks.push(Asks[i].price);
        return sort(asks);
    }
    
    function SortBids() returns (uint[] _sorted){
        uint[] bids;
        bids.length = 0;
        for(uint i = 0; i < Bids.length; i++)
            bids.push(Bids[i].price);
        return sort(bids);
    }
    
    function AskMatches(uint _price) internal returns (address []){
        address[] matches;
        matches.length = 0;
        for(uint i = 0; i < Asks.length; i++)
            if(Asks[i].price <= _price)
                matches.push(Asks[i].seller);
        return matches;
    }
    
    function BidMatches(uint _price) internal returns (address []){
        address[] matches;
        matches.length = 0;
        for(uint i = 0; i < Bids.length; i++)
            if(Bids[i].price >= _price)
                matches.push(Bids[i].buyer);
        return matches;
    }
    
    function MinMaxAsk() returns (uint _min, uint _max){
        uint min = SortAsks()[0];
        uint max = SortAsks()[Asks.length - 1];
        return (min, max);
    }
    
    function MinMaxBid() returns (uint _min, uint _max){
        uint min = SortBids()[0];
        uint max = SortBids()[Bids.length - 1];
        return (min, max);
    }
    
    function sort(uint[] arr) internal returns (uint[]) {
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
        
    function ExecuteOrder(address _buyer, address _seller, uint _shares, uint _price) internal returns (bool){
        if(!ValidBid(_buyer, _shares, _price) || !ValidAsk(_seller, _shares, _price))
            return false;
        // _price == msg.value in production;
        _seller.send(_price); // Buyer sends msg.value ({value : x}) with contract transaction to pay seller;
        shareholders[_seller].sharesHeld -= _shares;
        
        if(shareholders[_buyer].account == 0x0)
            shareholders[_buyer].account = _buyer;
        
        shareholders[_buyer].sharesHeld += _shares;
        return true;
    }
}
```

The 'Venture' contract inherits 'Exchange' and its methods. As a result, the exchange becomes a service of the Venture itself; accessible directly by shareholders and potential investors by making the appropriate call to the Venture contract address over the Ethereum network.

```
import "Exchange.sol";

contract Venture is Exchange {
    function Venture(){}
}

```