# Work in process; this is not actually true yet

***

# Key Backups

Private key backup needs to be done separately from the txbits system, but here are some tips for how to do it with tarsnap.

## Setting up Tarsnap

1. Register on the tarsnap website

1. Generate master read/write keys for your backups

  You can use `--passphrased` if you want to secure the key better. Print this one out and put it in a safe or under your bed.

  ```
  tarsnap-keygen --keyfile ~/secret_place/tarsnap_master.key --user me@example.com --machine txbits
  ```

1. Generate write-only keys for your server

  The use of a passphrase is not supported [1]. Here's how to generate keys for your app. Run this from the root of the txbits play application as the same user that the app will run under.

  ```
  tarsnap-keymgmt --outkeyfile ./misc/tarsnap.key -w ~/secret_place/tarsnap_master.key
  ```

  [1]  This doesn't reduce security significantly because the key should be protected by file system permissions. If someone has the ability to read your app's private files, they would have the ability to read the passphrase anyway.

1. Set up a cron job to send the keys to tarsnap's servers

  TODO