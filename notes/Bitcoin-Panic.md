Bicoin Panic!
===

###### 2026-12-03

A quantum computer or a classical ECDLP breakthrough would let an attacker derive a private key from a public key.
It can’t get the key from an address, because the address is a hash of the key.

Exposure:

* Early P2PK coins (Satoshi-era mining): the public key is on-chain.
* Taproot (bc1p) outputs: the tweaked public key is on-chain.
* Reused addresses, plus wallets whose xpub has leaked to a vendor backend.

Coins in P2PKH (1...) or P2WPKH (bc1q...) addresses that have never been spent from, with no reuse, xpub kept private, no signed messages, and no multisig or Lightning
do have their public key on-chain and so are safe from attackers looking for exposed public keys.


Going forward, the proposals to move Bitcoin to a post quantum standard are:

* P2MR (BIP-360): a Taproot-like output with no public key on-chain. Merged as a draft in Feb 2026, not activated.
* A post-quantum signature opcode (hash-based, or NIST ML-DSA/SLH-DSA): a separate soft fork, still needed.

Should a post quantum scheme be adopted, to migrate coins held in a P2PKH or P2WPKH wallet steps are:

* Commit–delay–reveal: publish a hash commitment to the move, wait the required number of blocks, then reveal the spend.
* Seed proof: submit a quantum-safe proof that you know the HD seed behind the key, if legacy spends have been frozen.

---


