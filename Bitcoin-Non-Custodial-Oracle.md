Atomic Loans Bitcoin Non-Custodial Oracle provides a mechanism for enabling smart contract like capabilities on Bitcoin using the native functionality of the chain with the use of an Oracle without signing abilities. 

There are three parties involved in the process. Alice, Bob and Olivia. Alice the borrower, Bob the lender and Olivia the oracle. Olivia does not need to know of Alice or Bob and preferably does not have contact other than broadcasting information. 

Alice and Bob do not need to trust each other. They must have a channel for communicating, and must be able to receive a preimage from Olivia.

The script for setting up the collateral takes the following form (assume that the rest of the protocol works the same way, allowing for Alice to request a loan from Bob, Alice having two hours to lock collateral, and being able to get her collateral back in the case that Bob accepts the repayment: https://github.com/AtomicLoans/atomicloans-rfc/wiki/System-Overview)

```
OP_IF
  OP_3
  <borrowerPubKey>
  <lenderPubKey>
  <lenderPubKey2>
  OP_3
  OP_CHECKMULTISIG
OP_ELSE
  OP_3
  <borrowerPubKey>
  <lenderPubKey>
  <borrowerPubKey2>
  OP_3
  OP_CHECKMULTISIG
OP_END
```

When setting up the collateral to be locked, both Alice and Bob each use two keys.

They sign for all the possible collateral value to be sent to HTLC's that can be claimed by the respective parties, with the preimage revealed by Olivia. 

For example, say the current Bitcoin price is $10,000 and the over-collateralization ratio is 200% (collateral BTC amount being 2 BTC). Alice and Bob should sign for all possible output HTLC's representing the principal + interest and the over-collateralization, with `PrivA1` and `PrivB1`. 

```
Alice 1.01 BTC, Bob 0.99 BTC
Alice 1 BTC, Bob 1 BTC
Alice 0.99 BTC, Bob 1.01 BTC
```

Once the signatures are generated, Alice or Bob can move the collateral to an HTLC by signing using `PrivA2` or `PrivB2`. They should do this once Olivia reveals the preimage for the observed price, allowing them to move the collateral to an HTLC, with a claim digest that correlates to the preimage revealed by Olivia. However, they can move the collateral to this HTLC at any time. If they do this however, they will not have the preimage necessary to claim the collateral, and the other party will be able to wait for the timeout and take all the funds. 

## Vulnerabilities

Once concern is what happens if Alice locks her collateral, and signs the necessary outputs, but Bob does not do the same. In this case, the script should follow the following format to mitigate this griefing vector. 

```

OP_IF,
      bitcoin.script.number.encode(32),
      OPS.OP_EQUALVERIFY,
      OPS.OP_SHA256,
      Buffer.from(secretHash, 'hex'),
      OPS.OP_EQUALVERIFY,
      OPS.OP_DUP,
      OPS.OP_HASH160,
      recipientPubKeyHash,
      OPS.OP_EQUALVERIFY,
      OPS.OP_CHECKSIG
      OPS.OP_ELSE,
        OPS.OP_IF,
          OPS.OP_2,
          Buffer.from(borrowerPubKey, 'hex'),
          Buffer.from(lenderPubKey, 'hex'),
          Buffer.from(arbiterPubKey, 'hex'),
          OPS.OP_3,
          OPS.OP_CHECKMULTISIG,
        OPS.OP_ELSE,
          OPS.OP_IF,
            OPS.OP_SIZE,
            bitcoin.script.number.encode(32),
            OPS.OP_EQUALVERIFY,
            OPS.OP_SHA256,
            Buffer.from(secretHashA1, 'hex'),
            OPS.OP_EQUALVERIFY,
            bitcoin.script.number.encode(liquidationExpiration),
            OPS.OP_CHECKLOCKTIMEVERIFY,
            OPS.OP_DROP,
            OPS.OP_DUP,
            OPS.OP_HASH160,
            Buffer.from(seizablePubKeyHash, 'hex'),
            OPS.OP_EQUALVERIFY,
            OPS.OP_CHECKSIG,
          OPS.OP_ELSE,
            bitcoin.script.number.encode(seizureExpiration),
            OPS.OP_CHECKLOCKTIMEVERIFY,
            OPS.OP_DROP,
            OPS.OP_DUP,
            OPS.OP_HASH160,
            Buffer.from(borrowerPubKeyHash, 'hex'),
            OPS.OP_EQUALVERIFY,
            OPS.OP_CHECKSIG,
          OPS.OP_ENDIF,
        OPS.OP_ENDIF,
      OPS.OP_ENDIF
```

Inspired by: 
https://adiabat.github.io/dlc.pdf