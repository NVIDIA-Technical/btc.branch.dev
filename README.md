Bitcoin 0.3.19 BETA
 
Copyright (c) 2009-2010 Satoshi Nakamoto
Distributed under the MIT/X11 software license, see the accompanying
file license.txt or http://www.opensource.org/licenses/mit-license.php.
This product includes software developed by the OpenSSL Project for use in
the OpenSSL Toolkit (http://www.openssl.org/).  This product includes
cryptographic software written by Eric Young (eay@cryptsoft.com).
 
 
Overview
--------
Peer-to-peer electronic cash.  No central server.  Double-spending is
prevented by a proof-of-work chain of blocks that every node verifies.
 
  Proof of work       double SHA-256 over 80-byte block header
  Block interval      10 minutes (target)
  Difficulty retarget every 2016 blocks
  Block reward        50 BTC, halves every 210,000 blocks
  Total supply        21,000,000 BTC
  Coinbase maturity   100 blocks (GUI shows 120)
  Max block size      1,000,000 bytes
  Keys                ECDSA, secp256k1
  Address             Base58Check( 0x00 | RIPEMD-160(SHA-256(pubkey)) )
  P2P port            8333   (testnet 18333)
  RPC port            8332   (testnet 18332)
 
 
Block header (80 bytes, little-endian)
--------------------------------------
  int32    nVersion
  uint256  hashPrevBlock
  uint256  hashMerkleRoot
  uint32   nTime
  uint32   nBits          compact target
  uint32   nNonce
 
hashMerkleRoot is the root of a binary tree of double-SHA-256 transaction
hashes.  The first transaction in a block is the coinbase (generation)
transaction.
 
 
Transactions
------------
Inputs reference previous outputs by (hash, index) and carry a scriptSig.
Outputs carry a value (int64, 1 BTC = 100,000,000 units) and a
scriptPubKey.  Script is a stack language, no loops.  Standard forms:
 
  pay-to-pubkey-hash  OP_DUP OP_HASH160 <hash160> OP_EQUALVERIFY OP_CHECKSIG
  pay-to-pubkey       <pubkey> OP_CHECKSIG          (generation outputs)
 
 
Network
-------
Messages: version, verack, addr, getaddr, inv, getdata, getblocks,
tx, block, ping.  Peers are found via addr messages, the IRC channel
on irc.lfnet.org and a built-in list of seed nodes.  Up to 8 outbound
connections.
 
 
Data directory
--------------
  Windows   %APPDATA%\Bitcoin
  Linux     ~/.bitcoin
  Mac       ~/Library/Application Support/Bitcoin
 
  wallet.dat       keys and wallet transactions   BACK THIS UP
  blk0001.dat      raw block chain
  blkindex.dat     block and transaction index (Berkeley DB)
  addr.dat         known peer addresses
  database/        Berkeley DB log files
  debug.log        log output
  bitcoin.conf     options (optional)
 
 
Running
-------
  bitcoin                 GUI
  bitcoind                headless daemon, JSON-RPC server
  bitcoind <command>      send an RPC command to a running bitcoind
 
Options (command line, or name=value in bitcoin.conf):
  -conf=<file>        config file
  -datadir=<dir>      data directory
  -testnet            use the test network
  -gen / -gen=0       generate coins on / off
  -genproclimit=<n>   max processors used for generation
  -proxy=<ip:port>    connect through SOCKS4 proxy
  -addnode=<ip>       add a node to connect to
  -connect=<ip>       connect only to this node
  -nolisten           don't accept incoming connections
  -paytxfee=<amt>     fee to add to transactions you send
  -server             accept JSON-RPC commands (GUI)
  -daemon             run in the background
  -rpcuser=<user>     RPC username
  -rpcpassword=<pw>   RPC password (required)
  -rpcport=<port>     RPC port
  -rpcallowip=<ip>    allow RPC from this IP (default 127.0.0.1 only)
 
Minimal bitcoin.conf for bitcoind:
  rpcuser=bitcoinrpc
  rpcpassword=<long random password>
 
 
JSON-RPC
--------
HTTP POST, basic auth, JSON-RPC 1.0.
 
  curl --user user:pass --data-binary \
    '{"id":"1","method":"getinfo","params":[]}' http://127.0.0.1:8332/
 
Commands:
  getinfo  getblockcount  getconnectioncount  getdifficulty
  getgenerate  setgenerate <gen> [proclimit]  gethashespersec
  getnewaddress [account]  getaccountaddress <account>
  setaccount <address> <account>  getaccount <address>
  getaddressesbyaccount <account>  validateaddress <address>
  getbalance [account] [minconf]  listaccounts [minconf]
  getreceivedbyaddress <address> [minconf]
  getreceivedbyaccount <account> [minconf]
  listreceivedbyaddress [minconf] [includeempty]
  listreceivedbyaccount [minconf] [includeempty]
  listtransactions [account] [count]  gettransaction <txid>
  sendtoaddress <address> <amount> [comment] [comment-to]
  sendfrom <fromaccount> <address> <amount> [minconf]
  move <fromaccount> <toaccount> <amount>
  backupwallet <destination>  getwork [data]  help  stop
 
Amounts are in BTC, rounded to 0.01.
 
 
Building
--------
Dependencies:
  OpenSSL        0.9.8k
  Berkeley DB    4.7.25.NC
  Boost          1.37 or later
  wxWidgets      2.9.0      (GUI only)
  miniupnpc      1.5        (optional, USE_UPNP)
 
Linux:
  cd src
  make -f makefile.unix              # bitcoin (GUI)
  make -f makefile.unix bitcoind     # headless
 
Windows (MinGW):   make -f makefile.mingw
Windows (MSVC):    nmake -f makefile.vc
Mac OS X:          make -f makefile.osx


$anon
--------
when everyone sleeps, $anon wakes up
