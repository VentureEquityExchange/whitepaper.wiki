### Decentralized Autonomous Exchanges (DAEs) | Order Execution Process

**Overview of Exchange Algorithm**

Our current model of the DAE is based on the market auction algorithm used by the Honk Kong Exchange (HKEX). The details of the algorithm can be found [here](http://www.hkex.com.hk/eng/newsconsul/mktconsul/documents/iep.pdf).

**Order Execution**

Once submitted, the order is processed by a validator function that checks if it contains a seller or buyer Ethereum address, that the share amount and price is greater than zero, and that the seller holds the proper number of shares or the buyer has the Ether balance to cover the order.

Open orders than become invalid based on the above criteria are removed from the listings. All valid orders are publicly listed in the exchange.

Once validated, the bid/ask order is compared against the pool of outstanding orders. For example, if the the bid order is greater than or equal to the minimum ask order, the bid order is considered "in the market". Likewise, if the ask order is less than or equal to the maximum bid order, the ask order is considered "in the market". 

Otherwise, if these conditions are untrue, the orders are considered "out of the market" and the orders are placed as open orders.

Orders are matched and executed according to the open bid/ask that maximizes the quantity of shares exchanged. In the future, the matching algorithm used will be based a best spread recursive function.


_Example:_

_Alice first submits an ask order of 100 shares at 5 per share. There are no open bids to compare the ask to, so it is not in the market, and therefore is placed into the open ask pool._

_Bob submits a bid order of 50 shares at 6 per share. Bob's order is compared to Alice's open ask order, and it is determined that 5 <= 6, therefore the Bob's order is "in the market"._

_Bob's order is cleared at the available ask price of 5 and his entire order of 50 shares is cleared. Alice's ask order is left outstanding with a reduced amount of shares available equal to 50 shares at 5 per share._

The execution includes the transaction hashes of the transaction that sent the shares and the transaction that sent the Ether. These transactions may be inspected on the Ethereum Blockchain. Shareholders may lookup their shares to ensure the appropriate changes are reflected in his/her account.

**Impact of the Transaction on the Venture's Market Valuation**

The market valuation of the venture is determined based on a weighted average share price. When an order clears the market, the shareholders' account reflects the price in which they purchased the shares.

_Example:_

_Alice holds 90 shares at 5 per share and Bob holds 10 shares at 8 per share. The total shares issued is equal to 100. The weighted average market valuation of the venture is equal to ((.9)(5)+(.1)(8))*100 = 530; and the weighted-average share price is equal to 5.3._

