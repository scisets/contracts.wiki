The marketplace contract take care of the transaction.

`MintToGroup.sol` defines a mint function `mintGroup` for fractional NFT. In particular, apart from the token id to be minted, it inputs an *array* of wallet addresses [wallet_1,...,wallet_n] and an *array* of amounts [amount_1, ... ,amount_n], such that amount_i-many tokens are minted to walleti, for i = 1, ..., N.

`MarketPlace.sol` is a marketplace contract that creates NFT for uploaded paper, and put it on market. In particular, there are two ways that transaction happen in our marketplace. First, the standard transfer of ownership of (ERC1155) NFT. Second, the access of data. In particular, in the latter, when a buyer tries to get access to the data affiliated with some NFT in our marketplace, he does not pay to own the NFT. 

`createMarketItem` mint ERC1155 tokens, and create it as an item on market to be tradable. 

`dataPurchase` pay to get access to the data

`dataAccess` provide the data to the buyer

`dataSale` send Scisets token to seller of the data from data access purchase

