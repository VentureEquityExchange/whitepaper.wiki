### VΞNTURΞ ΞQUITY ΞXCHANGΞ | Decentralized Autonomous Exchanges (DAEs)

_'Decentralized Autonomous Exchanges' (DAEs) are Turing-complete contractual settlement entities in which financial transactions, such as the buying and selling of equity ownership in DAVs, are executed and cleared on the decentralized Ethereum consensus computing network._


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



**Buying and Selling Options**

Users can buy and sell Venture equity through a decentralized autonomous exchange. This allows users to purchase equity from other users and sell equity to other users on the ethereum network acting like a typical stock exchange. Fees from the issuance of equity are collected by ventureequity.exchange via smart contract, ensuring a portion of the funds raised are sent to ventureequity.exchange.

**Selling Shares by Submitting an Ask Order**

Shareholders of a company may sell their shares by submitting an Ask Order on a company’s publicly listed page under the ‘Exchange’ tab.

Only shareholders who own the asset in their account wallet may submit an Ask Order.
An Ask Order consists of the number of shares the shareholder would like to sell and the price per share the shareholder is requesting.
Venture Equity Exchange verifies if the shareholder holds the correct quantity of the shares before any Ask Order is accepted.

The Ask Order is valid as long as the shareholder maintains the quantity of the shares is his/her account. If the shareholder’s does not hold the correct quantity of shares provided in the Ask Order, then the order is cancelled and removed from listing.
All Ask Orders are outstanding until a matching Bid Order completes the transaction, or the shareholder removes the Ask Order from his/her dashboard.

All open Ask Orders are publicly listed.

**Buying Shares by Submitting a Bid Order**

Only investors who have sufficient Ether amounts in their account wallet may submit a Bid Order. If the amount of Bitcoins in their wallet falls below the amount of the Bid Order, then the order is cancelled and removed from listing.

All Bid Orders are outstanding until a matching Ask Order completes the transaction, or the investor removes the Bid Order.

**Determining the Bid-Ask Spread**

Venture Equity Exchange modifies the traditional Bid-Ask Spread by determining the share-weighted average bid price and the share-weighted average ask price. Using those averages, the bid-ask spread is the difference between the average ask and the average bid.
The Bid-Ask Spread helps identify the range at which buyers and sellers value the company.

**Successful Transactions**

A successful exchange between buyer and seller occurs when the buyer’s bid order is equal to or greater than the seller’s ask order.

If the quantity of the ask order is greater than the quantity of the bid order, the ask order remains outstanding and the remaining share quantity of the ask order is listed.

The exchange includes the transaction hashes of the transaction that sent the shares and the transaction that sent the Ether. These transactions may be inspected on the Ethereum Blockchain.

**Impact of the Transaction on the Company’s Market Valuation**

The Market Valuation of the company fluctuates when a transaction occurs. The ask price per share and the number of shares transacted are used to calculate a new weighted average price per share for the company.

The new weighted average price per share is applied to all outstanding shares. The number of total outstanding shares multiplied by the weighted average price per share is the market valuation for the company.
