##General Wallet Questions

What should I do as soon as I install my wallet and it syncs?

* Create a backup of your wallet.dat file and save it to a secure location.   In the wallet click on "File" and then "Backup Wallet".

Where can I see my sending and receiving addresses?

* Click on "File" and then "Sending Addresses" or "Receiving Addresses".  You can see all of your addresses, as well as a function to create and delete addresses.

What is obfuscation?

* It allows mixing of coins through the masternode network to make those amount of coins much harder to trace in the blockchain when you send it to someone. It's inherited from DASH. (Private Send) It is not really needed unless you really want to hide your transfers. It's not completely untraceable but makes it more difficult to track down the source and target.

How do I send COLX?

* Click on the send tab, enter a "Pay To" address, enter an amount, click "Send"

How do I receive COLX?

* Copy a receive address from your receiving addresses.  Click on "File", then "Receiving addresses".  Select an address and hit the "Copy" button.  Provide your payer with the receiving address.

What is the Receiver tab for?

* This can be used to make more detailed payment requests.  It can also generate a QR code for you to use.

Where can I find my transaction history?

* Under the "Transactions" tab in the wallet.

How can I send COLX without any fees?

* Under the "Send" tab click the "Choose Button" towards the bottom of the wallet.  Click the check box next to "Send as zero-fee".  The transaction is still very fast.


***


##COLX Application Questions

Where is the default path where the colossus blockchain, wallet.dat, and config file is stored on a machine?


Windows

* C:\Users\*USER*\AppData\Roaming\ColossusCoinXT
* [How to view the AppData folder](https://www.youtube.com/watch?v=6YWDygnARvA)

OSX

* ~/Library/Application Support/ColossusCoinXT
(/Users/“username”/Library/Application Support/ColossusCoinXT)
* [How to view library file](https://www.macworld.com/article/2057221/how-to-view-the-library-folder-in-mavericks.html)

Linux

* ~/.colx


How do I export my private key from the wallet?

1. Go to Tools > Debug Console > 
2. Type into the command line.... dumpprivkey (paste your wallet address here leaving a space between the command and the address)
3. Press "Enter" and then the wallet address and private key will appear in the console window


***

## Staking Specific Questions

How do I know if I am staking?

* As long as you followed the [Staking Guide](https://colossuscoinxt.org/2017/11/how-to-use-windows-wallet-for-staking-colx-1-0-long-guide/) your coins will automatically stake after 7 days.  The arrow in the bottom right of the wallet will turn green.

How many confirmations is a weeks worth of time?

* Roughly 10,000 confirmations.

What is PoS / Proof of Stake?

* [PoS Explanation](https://youtu.be/SiKnWBPkQ4I?t=248)


***

##MasterNodes

What are MasterNodes used for?

* Masternodes are what help secure the community and relay transactions across the network.

* Masternodes are nodes running the same wallet software on the same blockchain to provide extra services to the network. These services include coin mixing for increased privacy of transactions, instant transactions and a decentralized governance that provides a decentralized budgeting system with an immutable proposal and voting systems.

* For providing such services, you (the masternodes) are also paid a certain portion of reward for each block. This can serve as a passive income for you over the lifetime of the masternode.


***


## Staking vs MasterNode rewards

Nobody can give you the exact reward numbers because nature of the rewards system.  Some details;

* The logic is simple in its roots. The higher the masternode count, the smaller the reward portion of each PoS block that will be paid out to the masternodes and the larger the reward portion for staking nodes. Conversely, when the masternode count falls, the masternode reward portion is increased and the staking node reward portion decreased.

* To promote an even ratio between staking nodes and masternodes in the network, a variable Seesaw Reward Balance System that dynamically adjusts its block reward size between masternodes and staking nodes. Each COLX PoS block reward is split with 5% dedicated to the budgeting system and 95% dedicated to both the masternodes and stake mining reward. The reward portion is further split dynamically via the Seesaw Reward Balance System between masternodes and staking nodes. The logic is simple in its roots. The higher the masternode count, the smaller the reward portion of each PoS block that will be paid out to the masternodes and the larger the reward portion for staking nodes. Conversely, when the masternode count falls, the masternode reward portion is increased and the staking node reward portion decreased. The PoS block reward starts with a ratio of 9 to 1 towards masternodes when the amount of coins locked to masternodes is lower than 1% of the total coin supply. But as the number of coins locked to masternodes go above 41.5% of the total COLX coin supply, the block reward amount will shift with more than 50% of the block reward going to staking nodes.
