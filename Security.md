# Overview

To a large extent, the security of the whole system will depend on how it's deployed, how it's integrated with other systems and how well it's monitored and maintained. That's why every deployment of txbits will have different levels of security. Later on we are going to publish some information that is designed to help set up the exchange securely.

## Assets

Before we talk about how we are securing our data, we need to mention what we are securing. There are a few major assets we need to protect:

1. Cryptocoins
2. User database including passwords
3. Transaction history

## Attack vectors

There are a few main categories of attack vectors:

1. Attack on the users (malware, etc.)
2. Attack through the web application (SQLi, RCE, XSS) 
3. Attack through the admin interface (openssh vulnerabilities, default passwords, etc.)
4. Attack through the hosting provider (if on a VPS)
5. Physical attack (if on a dedicated server in a colo)
6. Attack through an administrator's work machine (malware, etc.)

In this document we are concerned with number 1 and 2 only. The rest is up whoever is deploying the application and defenses will vary depending on specific circumstances.

# Defending the user (attack vector 1)

TODO: describe two factor auth, session expiry, password policy

# Defending the servers (attack vector 2)

The security of the exchange consists of several layers.

Let me draw you a picture of how the three main parts connect:

 ________      ________      ______
|frontend| -> |database| <- |wallet|

The arrows show the direction of network connections.

As you can see, the actual crypto coins are stored far away from the frontend so that an attacker would have to penetrate multiple levels of defense before they can reach the wallet.

We will look at how our defense works in terms of what it would take to get to our main assets. 

## Attacking the user database (assets 2 and 3)

## Attacking the private keys (asset 1)

## Online attacks from the frontend (assets 1, 2 and 3)