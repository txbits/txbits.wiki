#### Install Xcode

* Open the App Store and search for Xcode and install it
* Open Applications/Utilities/Terminal.app (I recommend pinning this to your Dock) and run the following command to install the command line tools
```
xcode-select --install
```


#### Install the JDK

Oracle now provides binaries for Java 7 and 8 but Apple provided a binary distribution of Java 6, which I find to be more stable so download and install it from http://support.apple.com/downloads/DL1572/en_US/JavaForOSX2014-001.dmg

#### PostgreSQL

The easiest way to install PostgreSQL is to download Postgres.app from http://postgresapp.com
* Copy the app to Applications and launch it
* Postgres.app must be running in order to use the database, an elephant will appear in the menu bar when running
* _Optional:_ Start Postgres.app automatically upon login by going to System Preferences > Users & Groups > Login Items and adding Postgres.app
* Create the database and admin account using the Terminal
```
cd /Applications/Postgres.app/Contents/Versions/9.3/bin/
./createdb txbits_testnet
./psql txbits_testnet
txbits_testnet=# CREATE USER "user" WITH SUPERUSER PASSWORD 'password';
txbits_testnet=# GRANT ALL PRIVILEGES ON DATABASE txbits_testnet TO "user";
txbits_testnet=# CREATE DATABASE txbits_test;
txbits_testnet=# GRANT ALL PRIVILEGES ON DATABASE txbits_test TO "user";
txbits_testnet=# \q
```

#### Get the source code

* Open Terminal and run
```
git clone https://github.com/txbits/txbits.git
cd txbits/
./txbits.sh compile
./txbits.sh gen-idea
```
* You can use `./txbits.sh run` to start the exchange and access it at `http://localhost:9000/`
* The first time you run, a webpage will ask you to apply a database evolution, click apply to initialize it

#### _Optional:_ Install Macvim

Mac OS X comes with Vim but if you want a GUI, you can download Macvim at https://code.google.com/p/macvim/downloads/list

#### Install IntelliJ IDEA

Download the free Community Edition at http://www.jetbrains.com/idea/download/
* Copy the app to Applications and launch it
* Click Configure > Plugins
* Click Browse repositories
* Find Scala and double click to install
* _Optional:_ Select IdeaVim and double click to install (adds Vim keys)
* Click through the rest of the screens, you can deselect some of the preconfigured plugins that are unnecessary or just leave them
* Open Project > ~/txbits/txbits
* Click File > Project Structure > SDKs > Right click and Add New SDK > JDK > /System/Library/Java/JavaVirtualMachines/1.6.0.jdk folder > Click OK
* Click File > Settings > Scala (in the lower half, under IDE Settings heading) > under JVM SDK drop down, select 1.6 (the one we just added) > Click OK
* Click File > Project Structure > Project > Select Project SDK 1.6 > Click OK

#### _Optional:_ Bitcoin

Download the Bitcoin for Mac OS X binary at https://litecoin.org
```
mkdir ~/Library/Application\ Support/Bitcoin
vim ~/Library/Application\ Support/Bitcoin/bitcoin.conf
```
* Configure your RPC credentials and enable testnet in bitcoin.conf
* Copy Bitcoin-Qt.app to your Applications folder and launch it
* Select from the menu bar, Help > Debug window > Console to run commands like bitcoind (the GUI interface is not built for use in a multi-user environment but it doesn't cause any problems if we just ignore it)
* Edit the txbits conf files to enable the wallet actor for Bitcoin

#### _Optional:_ Litecoin

Download the Litecoin for Mac OS X binary at https://litecoin.org
```
mkdir ~/Library/Application\ Support/Litecoin
vim ~/Library/Application\ Support/Litecoin/litecoin.conf
```
* Configure your RPC credentials and enable testnet in litecoin.conf
* Copy Litecoin-Qt.app to your Applications folder and launch it
* Select from the menu bar, Help > Debug window > Console to run commands like litecoind (the GUI interface is not built for use in a multi-user environment but it doesn't cause any problems if we just ignore it)
* Edit the txbits conf files to enable the wallet actor for Litecoin

#### Configure Git Hooks
```
rm -f .git/hooks/pre-commit
ln -s ~/txbits/dev/pre-commit .git/hooks/pre-commit
```