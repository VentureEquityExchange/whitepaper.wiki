### Decentralized Autonomous Exchanges (DAEs) | Order Execution Process

**Submitting an Order**

Once submitted, the order is processed by a validator function that checks if it contains a seller or buyer Ethereum address, that the share amount and price is greater than zero, and that the seller holds the proper number of shares or the buyer has the Ether balance to cover the order.

Once validated, the bid/ask order is compared against the pool of outstanding orders. For example, if the the bid order is greater than or equal to the minimum ask order, the bid order is considered "in the market". Likewise, if the ask order is less than or equal to the maximum bid order, the ask order is considered "in the market". 

Otherwise, if these conditions are untrue, the orders are considered "out of the market" and the orders are placed as open orders.

Orders are matched and executed according to the open bid/ask that maximizes the quantity of shares exchanged. In the future, the matching algorithm used will be based a best spread recursive function.


_Example:_

_Alice first submits an ask order of 100 shares at 5 per share. There are no open bids to compare the ask to, so it is not in the market, and therefore is placed into the open ask pool._

_Bob submits a bid order of 50 shares at 6 per share. Bob's order is compared to Alice's open ask order, and it is determined that 5 <= 6, therefore the Bob's order is "in the market"._

_Bob's order is cleared at the available ask price of 5 and his entire order of 50 shares is cleared. Alice's ask order is left outstanding with a reduced amount of shares available equal to 50 shares at 5 per share._



***
### Old info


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
