# Meeting Notes - 2024-04-09

# Attendees

- warelock
- 0swald
- TrueChainz
- Forge

---

# Topics

## Pirate URI handling

Forge: Forge reported that he fixed the initial error in Treasure Chest. However, the expected payment request workflow in Treasure Chest is not set up. More work needs to be done on this to get it to fully work. Without it working, nothing that depends on Pirate URI handling will work.

## PiratePay Docker

warelock: PiratePay is a project created by the same guy who created cryptocurrencycheckout.com. The idea is that a merchant wishes to accept cryptocurrency, but doesn't want fees or to be forced into using something which requires permission to use, where for any reason that merchant's access to those payment processing services could get denied. To implement, said merchant rents a VPS and follows the PiratePay setup guide. They also install a headless Pirate Chain wallet instance. PiratePay software acts as a front-end API, eliminating the need to expose Treasure Chest's security-sensitive RPC port. 

The problem is that the setup instructions are long and complicated enough to scare away prospective merchants. I have discovered that Docker's image build process doesn't have to result in a persistent Docker image, but rather just spit out whatever service binary you asked it to build. The Docker image just deletes itself afterwards. I've done a proof of concept of this procedure to build Treasure Chest binaries. I've handed off a very short Bash script and Docker "Dockerfile" text file to Forge for testing and potential practical use. It is my hope that simplifying the ability of any merchant to build PiratePay from source would be a great boon to Pirate Chain adoption and PR, not to mention the obvious benefit to the merchant.

## Skull Island

TBD

## Pirate Wallet Light

TBD
