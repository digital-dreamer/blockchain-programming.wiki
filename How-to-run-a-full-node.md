How to run a full node
======================

* [Basic instructions](#basic-instructions)
* [Currencies](#currencies)
  * [Bitcoin](#bitcoin)
  * [Dash](#dash)
  * [Decred](#decred)
  * [Dogecoin](#dogecoin)
  * [Ethereum](#ethereum)
  * [Litecoin](#litecoin)
  * [Monero](#monero)
  * [Siacoin](#siacoin)
  * [Zcash](#zcash)
* [Create a service](#create-a-service)
* [Automatic updates on Ubuntu](#automatic-updates-on-ubuntu)

Basic instructions
------------------

What are full nodes good for? A cryptocurrency like Bitcoin is a network of peer-to-peer (P2P) nodes. A full node is one that has the whole blockchain. Not only does it store a copy, but it can help other nodes to sync with it, relay transactions and blocks, and help connect other nodes to the network. A full node doesn't have to mine (create new blocks).

Apart from supporting your favorite currency, a node can be used like a server for your applications. This has several advantages over using a public block explorer API. You are not dependent on an external service that can go down, or strictly limit the number of requests, like some APIs do. It gives you access to wallet-style functions, like sending money, which a public API cannot provide. In case of currencies like Monero, where everything is encrypted, running a node is the only option to read balance, even when you have a view key to the wallet.

Also, if you want to use a new currency that doesn't have any public block explorer API yet, you can simply run a node and create your own API by using JSON RPC commands on the node.

Stable nodes are more helpful to the network. An ideal node is one that stays on line permanetly, with a good Internet connection. But you don't need access to a server in a data center. P2P networks can easily handle nodes disconnecting and coming back on line.

If you want to use the node with real money, keep safety in mind. Protect the private keys. If you use JSON RPC, don't expose its port to the Internet. Verify the client's checksum to make sure it wasn't altered, and don't trust any links you see on this page. It is a wiki, anyone could put a fake client here.

The initial download of the blockchain, when your node is catching up with the history so far, can take a lot of time (days, even weeks on a slow computer). The blockchain also takes up disk space. For each currency below, there is an estimate for how much disc space you should have (based on data folder sizes of those nodes), but it is always better to have more free space, because the blockchain keeps growing.

Each node needs a port to connect to the P2P network. I listed the port number for each currency. If your server has a public IP address, simply allow this port or inbound connections. If the server is behind NAT (doesn't have a public IP), you should set port forwarding for that port. In case of a computer behind a router, the port forwarding settings can be found on the router's administration interface. A node will still be able to connect to the network if the port cannot be accessed from the outside, but connections work better if the port is open, because others will be able to connect to your node as well.

There is also a recommended client (the official, most stable one that can run in daemon mode), plus some other options. You should keep your client up to date. New versions may be released because of bugs, attack on the system or consensus rule changes.

To put a binary within PATH means to copy it to some folder that is searched for executable files when you type its name in the console, such as `/usr/bin`. To see which folders are in your PATH, use `echo $PATH`.

Currencies
----------

### Bitcoin ###

*Recommended client:* Bitcoin Core  
*Port to open:* 8333  
*Disk space requirements:* 200 GB  
*Other client options:* This is a complex topic, there are disputes and even hard forks concerning scaling solutions. Bitcoin Core is the conservative choice, the original and most popular client. If you decide you want to support one of the opposing sides, you can download a modified client from them. But you should do some research before you decide, because this can put you on a separate blockchain outside Bitcoin, without a chance to send or see Bitcoin transactions. Example: Bitcoin Cash now has its own chain that diverged in the summer of 2017.  

Installation:

If you are using Ubuntu, you can install Bitcoin from a the official PPA. This will keep it up to date as new versions of the client are released. For details, see [Automatic updates on Ubuntu](#automatic-updates-on-ubuntu).

Installing from PPA:
```
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install bitcoind
```

If your linux distro doesn't support PPA, you can still download and install the binaries manually from [https://bitcoin.org/en/download](https://bitcoin.org/en/download)  

Extract the files from the archive, put them in their appropriate folders, and run bitcoind with the daemon parameter: `bitcoind -daemon`. It will create a background process and start downloading the blockchain.

### Dash ###
*Recommended client:* Dash Core  
*Port to open:* 9999  
*Disk space requirements:* 8 GB  
*Other client options:* There are desktop wallets like Jaxx and Exodus, but no other daemon that I know of.  

Installation:

[https://github.com/dashpay/dash/releases](https://github.com/dashpay/dash/releases)  

Extract dashd, put it within PATH, and run it with the daemon parameter: `dashd -daemon`. It will create a background process and start downloading the blockchain.

### Decred ###
*Recommended client:* Decred  
*Port to open:* 9108  
*Disk space requirements:* 5 GB  
*Other client options:* -none-  

Installation:

[https://github.com/decred/decred-release/releases](https://github.com/decred/decred-release/releases)  

Download and run the installer, then start dcrd - it doesn't have a daemon mode, but you can run it in the background using `screen dcrd` or `dcrd &`. It will create a background process and start downloading the blockchain.

### Dogecoin ###
*Recommended client:* Dogecoin  
*Port to open:* 22556  
*Disk space requirements:* 30 GB  
*Other client options:* -none-  

Installation:

[https://github.com/dogecoin/dogecoin/releases](https://github.com/dogecoin/dogecoin/releases)  

Extract the files from the archive, put them in their appropriate folders, then run `doged -daemon`. It will create a background process and start downloading the blockchain.

### Ethereum ###
*Recommended client:* geth  
*Port to open:* 30303  
*Disk space requirements:* 150 GB  
*Other client options:* parity, cpp-ethereum  

This guide is for Geth, because I'm more familiar with it, but from what I have heard, Parity is also a solid client.

Installation:

If you are using Ubuntu, you can install Ethereum from a the official PPA. This will keep it up to date as new versions of the client are released. For details, see [Automatic updates on Ubuntu](#automatic-updates-on-ubuntu).

Installing from PPA:
```
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

If your linux distro doesn't support PPA, you can still download and install the binaries manually from 
[https://geth.ethereum.org/downloads/](https://geth.ethereum.org/downloads/)  

Extract geth, put it within PATH, and run it. Geth doesn't have a daemon mode, but you can run it in the background within screen like this `screen geth`, or using `geth &`, but a process started with `&` will end once you exit the terminal. The proper way is to register it as a service.

### Litecoin ###
*Recommended client:* litecoin core  
*Port to open:* 9333  
*Disk space requirements:* 15 GB  
*Other client options:*  

Installation:

[https://litecoin.org/#download](https://litecoin.org/#download)  

Extract the files from the archive, put them in their appropriate folders, and run litecoind with the daemon parameter: `litecoind -daemon`. It will create a background process and start downloading the blockchain.

### Monero ###
*Recommended client:* monero  
*Port to open:* 18080  
*Disk space requirements:* 40 GB  
*Other client options:*  

Installation:

[https://getmonero.org/downloads/](https://getmonero.org/downloads/) - choose "command-line tools only".  

Extract monerod, put it within PATH, and run it with the daemon parameter: `monerod --detach`. It will create a background process and start downloading the blockchain.

Note if you want to use the RPC functions: Monero's RPC works differently from other cryptocurrencies mentioned here. The monerod daemon only has a few basic RPC calls, and all the wallet functions (watching incoming transactions, sending money, etc) are in a separate client named monero-wallet-rpc, which is also a part of the command line tools archive linked above. Monero-wallet-rpc connects to a locally running instance of monerod and offers another JSON RPC with all the wallet functions. See the difference between RPC calls of [monerod](https://getmonero.org/resources/developer-guides/daemon-rpc.html) and [monero-wallet-rpc](https://getmonero.org/resources/developer-guides/wallet-rpc.html).

Also, when you enable RPC in monerod, it won't run as a normal sytemd service (as described below in [Create a service](#create-a-service)). It will end as soon as it is started, even when you run it without --detach, the JSON RPC activation somehow breaks it. To solve this, set `Type=forking` in the service, [details here](https://unix.stackexchange.com/questions/125714/forking-in-a-systemd-script), and give the monerod command the `--detach` flag. Systemd won't discard it as a failed launch even when the daemon forks off and the main process ends.

### Siacoin ###
*Recommended client:* Sia Daemon  
*Ports to open:* 9981, 9982  
*Disk space requirements:* 10 GB  
*Other client options:* none  

Installation:

[http://sia.tech/apps/](http://sia.tech/apps/) - choose "Sia Daemon"  

Extract siad, put it within PATH. You can run it in the background within screen like this `screen siad`, or using `siad &`, but a process started with `&` will end once you exit the terminal. The proper way is to register it as a service.

One unusual thing about siad is that it is dependent on the working directory. Folders for the downloaded blockchain and other data or relative to the location from which you start siad. When you run it from console, you should first use `cd` to change directory to the location where you want it to store its data. When running as a systemd service, you should set the WorkingDirectory property in its service file, like this: `WorkingDirectory=/home/user/siacoin/` (or any other absolute path).

### Zcash ###
*Recommended client:* zcash  
*Port to open:* 8233  
*Disk space requirements:* 10 GB  
*Other client options:*  

Installation:

[https://z.cash/download.html](https://z.cash/download.html)  

Follow the instructions on the download page. It is important to run the `zcash-fetch-params` binary before you start zcashd. It will download some parameters needed to verify shielded (anonymous) transactions. Running this binary is an extra installation step. The parameters it downloads will be stored permanently, so there is no need to run it again.

Once you have zcashd installed and parameters configured, you can run it with the daemon parameter: `zcashd -daemon`. It will create a background process and start downloading the blockchain.

Create a service
----------------

The daemon you are running should be registered as a service. Not only will it be automatically started after a reboot, but the service will also make sure that if it ever crashes, it will be automatically restarted. This will make the node much more stable, while giving you the option to stop to restart it manually.

With systemd, you can create a service by writing a service file and running `systemctl enable [filename]`.

Some other useful commands:

Let's say your service is `bitcoind.service`  
`systemctl stop bitcoind` - stops the service now, but it will still run after the next reboot  
`systemctl start bitcoind` - start a stopped service  
`systemctl restart bitcoind` - restart a service  
`systemctl disable bitcoind` - the service will not run after the next reboot  
`systemctl reenable bitcoind` - reloads the service settings after you edit its file in /etc/systemd  

Here is an example of what a service file for a bitcoin node may look like:

```
[Unit]
Description=Bitcoin

[Service]
User=user
Group=user
ExecStart=/usr/bin/bitcoind
ExecStop=/usr/bin/pkill bitcoind
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**IMPORTANT:** Never use the -daemon or --detach flag when running the node from systemd, otherwise the service will fail to start. Systemd needs to see the process running. Daemon mode will end it immediately and try to launch a background process, and the service start will always fail because of it.

Also, all paths need to be absolute. Even when the bitcoind binary is within your path and you can launch it just by typing `bitcoind` in the terminal, the service file still needs the full path of /usr/bin/bitcoind.

The user and group in the service file should match a user on your server. This is where the blockchain data will be stored. If your user name is john, the blockchain for Bitcoin will be stored in /home/john/.bitcoin by default.

Automatic updates on Ubuntu
---------------------------

Keeping the daemon up to date is important. If you don't update after a security issue is patched, your node will still be vulnerable. If you don't update after a hard fork, your node will stop following the blockchain. Updating the daemon can be automated. Ubuntu (and Debian) implements this via Personal Package Archives, abbreviated PPA.

The authors of the cryptocurrency sometimes host an external repository that you can add to your OS. When your installed packages are upgraded, this repository is also checked for the latest version of the cryptocurrency daemon, which is then automatically installed.

For Bitcoin the PPA command for adding the official repository is `sudo add-apt-repository ppa:bitcoin/bitcoin`. Others are mentioned on this page in installation instructions for the individual coins.

You should also install the `unatended-upgrades` package on your Ubuntu server. It will periodically check the repositories, including the PPA, for new versions ot he packages. Which makes the process truly automated. See the [guide to automatic updates on Ubuntu](https://help.ubuntu.com/lts/serverguide/automatic-updates.html).