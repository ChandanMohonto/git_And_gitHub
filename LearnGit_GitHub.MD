# Lear Git and GitHub with CK!
### user name : ChandanMohonto
1. git config --global user.name "Your Name"
2. git config --global user.email "Your mail"

**added new commands**

**1.How to add keygen**

-> ssh-keygen -t rsa -b 4096 -C "email"
here:

🔑 ssh-keygen -t rsa -b 4096 -C "your@email.com"

**-t rsa**

-t means type of key.

rsa = RSA algorithm, one of the oldest and widely supported public-key encryption algorithms.

Alternatives: ed25519 (newer, faster, more secure with smaller keys) or ecdsa.

**-b 4096**

-b means number of bits (key length).

4096 = a 4096-bit RSA key, which is much stronger than the old default of 1024 or 2048.

Larger bit size = stronger security, but takes slightly more CPU to generate and use.

For RSA, 4096 is the modern recommended size.

**-C "your@email.com"**

Just a comment attached to the key (usually your email) so you can identify it later.

Doesn’t affect the key itself.
