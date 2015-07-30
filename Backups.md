# Key Backups

Private key backup needs to be done outside the TxBits software, but here are some tips for how to do it with Tarsnap.

## Setting up Tarsnap

1. Register on the Tarsnap website

1. Generate master read/write keys for each of your currencies

  You can use `--passphrased` if you want to secure the key better. Print this one out and put it in a safe or under your bed.

  ```
  tarsnap-keygen --keyfile ~/secret_place/bitcoin_master.key --user me@example.com --machine txbits
  ```

1. Generate write-only keys for each of your wallets

  You need a key without a passphrase and with only write access. [1]. Here's how to generate such a key.

  ```
  tarsnap-keymgmt --outkeyfile /root/litecoin_writeonly.key -w ~/secret_place/litecoin_master.key
  ```

  [1]  Not having a passphrase doesn't reduce security significantly because the key should be protected by file system permissions.

1. (optional) Configure your wallets to automatically create backups when new private keys are generated

  Add these values in your Play config:

  ```
  wallet.bitcoin.node.0.backupPath="/abs/path/to/file"
  wallet.litecoin.node.0.backupPath="/abs/path/to/file"
  # etc...
  ```

1. Set up a cron job to send the backups to tarsnap's servers

  This is what our crontab entry looks like:

  ```
  * * * * * stat /opt/bitcoin/backup.dat && /usr/local/bin/tarsnap --keyfile /opt/bitcoin/tarsnap.key --cachedir /opt/bitcoin/tarsnapcache -c -f txbits-bitcoin-$(/bin/date +\%s) /opt/bitcoin/backup.dat; rm /opt/bitcoin/backup.dat
  ```