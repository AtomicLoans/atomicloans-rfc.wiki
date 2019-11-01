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



Inspired by: 

https://adiabat.github.io/dlc.pdf