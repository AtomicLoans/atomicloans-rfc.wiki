Atomic Loans Bitcoin Non-Custodial Oracle provides a mechanism for enabling smart contract like capabilities on Bitcoin using the native functionality of the chain. 

There are three parties involved in the process. Alice, Bob and Olivia. 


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









Inspired by: 

https://adiabat.github.io/dlc.pdf