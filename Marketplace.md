The marketplace contract take care of the transaction.

`MintToGroup.sol` defines a mint function `mintGroup` for fractional NFT. In particular, it mints in one step a given amount of NFTs to a list of addresses. 

`MarketPlace.sol` is a marketplace contract that creates NFT for uploaded paper, and put it on market. In particular, there are two ways that transaction happen in our marketplace. First, the standard transfer of ownership of (ERC1155) NFT. Second, the access of data. In particular, in the latter, when a buyer tries to get access to the data affiliated with some NFT in our marketplace, he does not pay to own the NFT. 

