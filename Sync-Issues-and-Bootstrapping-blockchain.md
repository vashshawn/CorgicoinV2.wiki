# CorgicoinV2 data directory

Location of the data directory depends on your operating system:

```
# Windows XP
C:\Documents and Settings\<put-your-username-here>\Application Data\Corgicoin\

# Windows Vista, Windows 7, Windows 8/8.1 and Windows 10
C:\Users\<put-your-username-here>\AppData\Roaming\Corgicoin\

# Linux
/home/<put-your-username-here>/.Corgicoin/

# Max OS X
/Users/<put-your-username-here>/Library/Application Support/Corgicoin/
```

# Resolve sync issues by adding nodes to `Corgicoin.conf`

Create a text file called `corgicoin.conf` in your data directory and add following lines to speed up syncing:

```
addnode=122.57.94.235:29092
addnode=124.33.215.78:29092
addnode=151.55.132.18:29092
addnode=174.66.176.135:29092
addnode=178.128.172.72:29092
addnode=188.124.119.4:29092
addnode=188.218.136.106:29092
addnode=188.241.57.103:29092
addnode=210.107.192.109:29092
addnode=24.138.31.204:29092
addnode=59.102.12.195:29092
addnode=71.58.78.73:29092
addnode=76.169.51.184:29092
addnode=85.73.74.78:29092
addnode=87.98.182.171:29092
addnode=93.151.192.162:29092
addnode=94.240.198.109:29092
addnode=95.25.28.40:29092
addnode=98.180.124.103:29092
```

Now restart your wallet and leave it on!

# Bootstrapping the blockchain

If you are in hurry, you can fast forward syncing by downloading the Corgicoin blockchain and bootstrapping it. Download the `bootstrap.dat` file and unpack it replacing everything except `wallet.dat` and `corgicoin.conf` in your data directory, and restart the wallet. This time syncing should take only less time to complete syncing the blockchain.

# Blockchain Download:
Bootstrap file ( up to 2018-02-12 ): https://mega.nz/#!00thnKBA!aGrLPqsqfK8rWM_TtiHIh3upo1RKMJSLaUiOCSuu6lA

Indexed blockchain ( up to 2018-02-17 ): https://mega.nz/#!wlcVDZ4I!Np7Fjou7dy2QYIYWIgMms1yIBsDdWQ0uMojVN9NnRUA

Close Corgicoin wallet before bootstrapping!
