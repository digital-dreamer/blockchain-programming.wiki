Glossary of terms
=================

### Blockchain
[Genesis block](https://www.binance.vision/glossary/genesis-block) - the first block in the blockchain  
[Coinbase transaction](https://en.bitcoin.it/wiki/Coinbase_transaction) - a transaction that creates new coins as a reward for a miner who found a block  
Block height - number of blocks in the currently longest chain  
Verification time - average time between blocks  
[Full node](https://www.binance.vision/glossary/full-node) - a node that has a complete copy of the blockchain  
[Orphan](https://en.bitcoin.it/wiki/Orphan_Block) - an abandoned block that is not part of the best / longest chain  
[Uncle](https://forum.ethereum.org/discussion/2262/eli5-whats-an-uncle-in-ethereum-mining) - a second, less rewarded parent of a block. Used to prevent orphan blocks in blockchains with fast verification times.  
[Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree) - a tree data structure where parent nodes contain hashes of child nodes  
[Checkpoint](https://en.bitcoin.it/wiki/Checkpoint_Lockin) - hash of a valid block hardcoded in client software  
[Hierarchical Deterministic (HD) Wallet](https://en.bitcoin.it/wiki/Deterministic_wallet) - generates lots of single-use addresses from one key to improve privacy  
[Sidechains](https://bitcoinmagazine.com/12349/side-chains-challenges-potential/) - a mechanism for transferring Bitcoins to a different blockchain (and back)  
[Bitcoin Improvement Proposals (BIPs)](https://github.com/bitcoin/bips) - proposed ideas for improving the Bitcoin protocol.  
Public blockchain - a blockchain where anyone can mine and send transactions  
[Transaction fee, or miner fee](https://en.bitcoin.it/wiki/Transaction_fee) - a fee paid to miners for including it in a block  
Altcoin - a cryptographic currency inspired by Bitcoin, usually with a much smaller market cap and user base, but trying to offer some extra features  
Appcoin - a cryptographic token used to pay for a specific service. Example: Namecoin (DNS / identity registration).  
Cross-chain - exchanging value between different blockchains  

### Mining / Consensus
[Proof of Work](https://www.binance.vision/blockchain/proof-of-work-explained) - next block is mined (created) by the node that can solve a cryptographic puzzle (based on computing power)  
[Proof of Stake](https://www.binance.vision/blockchain/proof-of-stake-explained) - next block is forged (created) by some of the users with high stake in the network (based of amount of coins owned)  
[Hashrate](https://en.bitcoin.it/wiki/Hashrate) - computing power, in number of hashes computed per second  
[Mining pool](https://en.bitcoin.it/wiki/Mining_Pool) - a group of miners who mine together and share the profits according to the hashrate each member provides  
[Merged mining](http://bitcoin.stackexchange.com/questions/273/how-does-merged-mining-work) - a technique used to secure a blockchain with the hashrate of another, stronger blockchain  
Shares - mined blocks that don't satisfy the full difficulty requirement, shown to the pool as a proof that you are mining  
[ASIC](https://www.binance.vision/glossary/application-specific-integrated-circuit) - application specific integrated circuit - a chip that does only one algorithm (such as Bitcoin hashing) very efficiently  
[ASIC resistant algorithm](https://www.binance.vision/glossary/asic-resistant) - a mining algorithms designed to be hard to implement on ASICs (usually by focusing on RAM instead of computation) to prevent centralization of mining  
[Softfork](https://en.bitcoin.it/wiki/Softfork) - a change in protocol that that is backward-compatible  
[Hardfork](https://en.bitcoin.it/wiki/Hardfork) - a change in protocol that makes previously invalid transactions valid, and therefore requires all users to upgrade  

### Scalability
[Segregated Witness (SegWit)](https://www.binance.vision/glossary/segregated-witness) - Bitcoin protocol improvement that stores signature data separately, supporting more transactions per block  
[Pruning](https://news.bitcoin.com/pros-and-cons-on-bitcoin-block-pruning/) - deleting older blocks from the local node to limit disc space required to store the blockchain  
[Payment channel](https://en.bitcoin.it/wiki/Payment_channels) / State channel - a contract between two parties, whose state can be rapidly updated outside the blockchain for quick and free transactions. The state can be settled on the blockchain at any time.  
[Lightning network](https://lightning.network/) - Bitcoin scaling proposal, a network of payment channels allowing multiple hops  
[Raiden](http://raiden.network/) - a lightning network on Ethereum that can transfer any ERC20 standard tokens  
[Sharding](https://github.com/ethereum/wiki/wiki/Sharding-FAQ) - scaling the blockchain horizontally by dividing it into many chains (shards) that can still communicate - planned by Ethereum developers  
[Tangle](https://iotatoken.com/IOTA_Whitepaper.pdf) / Braid - a blockchain alternative without blocks, where transactions link to previous transactions, forming a directed acyclic graph  
[Directed Acyclic Graph (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) - a data structure similar to a tree, but child nodes can point to multiple parent nodes  

### P2P network
Homogeneous - all nodes are equal, perform the same function  
Heterogeneous - fast and reliable nodes get more responsibility in the network  
[Distributed hash table (DHT)]() - a decentralized overlay network for key-value storage, resources are mapped to keys and assigned to their (logically) closest nodes  
[Web of trust](https://en.wikipedia.org/wiki/Web_of_trust) - checking trustworthiness of a user by the opinion of your friends, the friends of your friends, and so on  
[Magic bytes](https://en.wikipedia.org/wiki/Magic_number_%28programming%29) - an arbitrary set of numbers, sent in network packets to identify the protocol  
Friend to friend (F2F) - a network where you only connect to people you know (and trust)  
[Onion routing](https://en.wikipedia.org/wiki/Onion_routing) - creating layers of encrypted tunnels through multiple proxies to anonymize network traffic  
Churn - change in a network due to its nodes connecting and disconnecting  
[Mesh network](https://en.wikipedia.org/wiki/Mesh_networking) - physical decentralized network, usually made of wireless connections  
Ad-hoc mesh network - an automatically routed mesh network that can react to moving and disappearing nodes  
[Testnet](https://en.bitcoin.it/wiki/Testnet) - testing network - a second blockchain used by developers for testing new versions of client software without putting real value at risk  
[Fog computing](https://en.wikipedia.org/wiki/Fog_computing) - decentralized cloud computing. Services are not provided by a corporate data center, but distributed among nodes, usually incentivised.  

### Cryptography
[Lamport signature](https://en.wikipedia.org/wiki/Lamport_signature) - a hash-based digital signature scheme that cannot be broken by a quantum computer  
[Paper wallet](https://en.bitcoin.it/wiki/Paper_wallet) - printing a private key on a piece of paper as a QR code to store Bitcoins offline  
Hardware wallet - a hardware gadget that securely stores keys and signs transactions with them  
[Multisig](https://en.bitcoin.it/wiki/Multisignature) - requiring signature by more than one address. Example: 2-of-3 multisig must be signed by at least 2 out of three addresses specified.  
[Zero-knowledge proof](https://en.wikipedia.org/wiki/Zero-knowledge_proof) - a cryptographic proof that a statement is true that doesn't reveal any other information, e.g. proving only that a transaction is valid without revealing it's sender, receiver or amount  
[ZK-SNARK](https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/) - non-interactive zero-knowledge proof that allows Zcash to encrypt the blockchain and still verify the validity of encrypted transactions  
[Ring signature](https://en.wikipedia.org/wiki/Ring_signature) - a group signature scheme that provides proof that a message has been signed by one (or more) keys from the group, without revealing which ones  

### Smart contracts / Ethereum
[DApp](https://github.com/ethereum/wiki/wiki/Dapp-Developer-Resources) - decentralized application, composed of smart contracts and a web-based front end  
[DAO -  decentralized autonomous organization](https://en.wikipedia.org/wiki/Decentralized_Autonomous_Organization) - a blockchain based entity made of smart contracts, which doesn't require human input for its decision making  
[DAC - decentralized autonomous corporation](https://en.wikipedia.org/wiki/Decentralized_Autonomous_Organization#Decentralized_Autonomous_Corporations.2FCompanies_.28DACs.29) - a type of DAO designed to make money for its shareholders  
[Solidity](https://archive.org/download/DiabloIiDemo/DiabloIIDemo.exe) - a JavaScript-like language for writing smart contracts (currently the most popular)  
[Serpent](https://github.com/ethereum/wiki/wiki/Serpent) - a Python-like language for writing smart contracts  
LLL - a Lisp-like language for writing smart contracts  
[Mutan](https://github.com/obscuren/mutan) - a C-like language for writing smart contracts  
[Mix](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE) - and integrated development environment (IDE) for Ethereum (abandoned project)  
[Geth](https://github.com/ethereum/go-ethereum/wiki) - Command line Ethereum client written in Go  
[Devp2p](https://ethereum.gitbooks.io/frontier-guide/content/devp2p.html) - a protocol for direct communication between nodes, like WebRTC  
[Swarm (bzz)](https://github.com/ethersphere/go-ethereum/wiki/IPFS-&-SWARM) - a network for storing large amounts of static data, similar to IPFS but financially incentivised  
[Wisper (shh)](https://github.com/ethereum/wiki/wiki/Whisper-Overview) - a network for anonymous message passing, based on “topics”  
Ethereum virtual machine (EVM) - the engine that runs compiled smart contract code  
[Devcon](https://ethereumfoundation.org/devcon/) - a conference for ethereum developers  
[Casper](https://blog.ethereum.org/2015/08/01/introducing-casper-friendly-ghost/) - the new proof of stake consensus protocol for Ethereum, coming in 2018 or late 2017  

### Finance
[Crowdsale](https://www.ethereum.org/crowdsale) / [Initial Coin Offering (ICO)](https://tokenmarket.net/what-is/ico/) - pre-sale of tokens of a future platform to fund its development  
[Arbitration](https://en.wikipedia.org/wiki/Arbitration) - resolving disputes between two parties  
[Escrow](https://en.wikipedia.org/wiki/Escrow) - a third party temporarily holds currency/tokens. Can be a person, institution, or a smart contract.  
[Prediction markets](https://en.wikipedia.org/wiki/Prediction_market) - betting on outcome of future events by trading binary options. Prices of the options shows expected probability of each outcome.  
[Futarchy](https://blog.ethereum.org/2014/08/21/introduction-futarchy/) - a proposed government system where people vote on values, described by a metric (such as GDP growth or HDI) and policy is decided automatically by prediction markets, asked to predict which actions would maximize the selected metric.  

### Attacks / problems
[51% attack](https://en.bitcoin.it/wiki/51%25_attack) - one actor controls majority of hashpower, which allows him to manipulate the blockchain (see double spending)  
Blockchain bloat - a blockchain getting too big to store on an ordinary harddisk  
[Double spending](https://en.bitcoin.it/wiki/Double-spending) - spending the same coins more than once  
Dustspam - denial of service attack by sending lots of tiny transactions  
Merge bug - two incompatible DHT networks mistakenly merged into one  
[Sybil attack](https://en.wikipedia.org/wiki/Sybil_attack) - an attacker creates lots of nodes/users to get a majority in a network  
Eclipse attack - blocking content on a DHT by controlling all nodes it is assigned to  
[P + epsilon attack](https://blog.ethereum.org/2015/01/28/p-epsilon-attack/) - manipulation of a decentralized oracle by promising a reward for lying  
[Byzantine generals problem](https://en.wikipedia.org/wiki/Byzantine_fault_tolerance) - how to reliably coordinate a distributed system if some nodes can be malicious?  
[Zooko's triangle](https://en.wikipedia.org/wiki/Zooko%27s_triangle) - before the blockchain, it was impossible to have domain names that are simultaneously decentralized, globally unique and human readable  
Pump and dump scam - creating an altcoin, selling its tokens at best price, then abandoning the project  
Selfish mining - when a miner doesn't send blocks he finds to the pool he is mining for  
[Nothing at stake](https://en.wikipedia.org/wiki/Proof-of-stake#Criticism) - proof of stake mining doesn't solve blockchain forks, because miners can bet on both branches  
[Squatting](https://en.wikipedia.org/wiki/Cybersquatting) - registering lots of domain names/token names for oneself with intent of selling them to real users  

### Slang and memes
[To the moon](https://tothemoonguy.com/pages/story) - a phrase signifying that Bitcoin's value will increase massively in the future. The meme was created and repetedly posted on Reddit by "ToTheMoonGuy" with the ┗(°0°)┛ emoji, and later adopted by the [Dogecoin community](https://www.reddit.com/r/dogecoin/).  
[Hodl](https://www.reddit.com/r/Bitcoin/comments/2b8t78/whats_hodl/) - to hold BTC (or other cryptocurrency) without selling it, the oposite of speculation. The word originated from a [typo on BitcoinTalk.org](https://bitcointalk.org/index.php?topic=375643.0) in late 2013.  
[Goxing](https://en.wikipedia.org/wiki/Mt._Gox) - failure of a centralised exchange, stealing or losing their client's BTC (named after the infamous Mt. Gox)  
[Bitcoin maximalism](https://blog.ethereum.org/2014/11/20/bitcoin-maximalism-currency-platform-network-effects/) - the opinion that no cryptocurrencies other than BTC should exist, and all new functions (smart contracts, anonymity) should only be built on top of it to prevent dividing the network effect. This position is often criticised on Ethereum forums.  
Because of the media attention, cryptocurrencies made their way into the pop culture. Here is an example - a playlist of [Bitcoin and Blockchain related songs](https://www.youtube.com/watch?v=WdrSP0V-KLg&list=RDQMPVZ7Xrj375k) on YouTube.

### Other
[Block explorer](https://en.bitcoin.it/wiki/Block_chain_browser) - a web application that lets you browse the blockchain data  
[Faucet](https://en.bitcoin.it/wiki/Bitcoin_faucet) - a web service that distributes cryptocurrency for free for testing purposes  
[QR code](https://en.wikipedia.org/wiki/QR_code) - a 2D barcode image that can be scanned using a smartphone camera, used for easy payments  

### Links to other dictionaries
[Decryptionary](https://decryptionary.com/dictionary/) - definitions of words and phrases related to cryptocurrency  
[Bitcoin Wiki](https://en.bitcoin.it/wiki/Main_Page)  
[Ethereum Wiki](https://github.com/ethereum/wiki/wiki)  
[Binance Academy](https://www.binance.vision/glossary)