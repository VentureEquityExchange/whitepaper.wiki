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

As solidity code: 

```
contract Exchange is Venture {
	struct Bid {
		address venture;
		address buyer;
		uint shares;
		uint date;	
	}

	struct Ask {
		address venture;
		address seller;
		uint shares;
		uint date;
	}

	event NewBid(address v, address _buyer, uint _shares);
	event NewAsk(address v, address _seller, uint _shares);

	Bid [] public bids;
	Ask [] public asks;

	function bid(address _venture) returns (bool){
		Bid B;
		B = Bid({venture: _venture, buyer: msg.sender, shares: msg.value, date: block.timestamp});
		bids.push(B);

	}

	function ask(address _venture) returns (bool){
		Ask A;
		A = Ask({venture: _venture, seller: msg.sender, shares: msg.value, date: block.timestamp});
		asks.push(A);
	}

	function settlement() returns (bool){
		// Handle the settlement of asks/bids;
	}
}

```
***

As byte code:

```

```
***

As EVM assembly code:
```

```
***
















