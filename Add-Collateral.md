After establishing a `refundable` and `seizable` collateral address for the loan, borrowers can add additional collateral by sending Bitcoin to either `refundable` and/or `seizable` collateral addresses to increase their collateralization ratio. 

### Collateral Tx Confirmations

Once additional collateral has been sent to either collateral addresses, the SPV Relay will provide two proofs. One after 1 confirmation, and another after 6 confirmations.

### Trust assumptions

This system assumes that the SPV Relay correctly verifies the PoW done on the Bitcoin chain, and allows any party to provide proofs in the case that the SPV Relay Manager goes offline.

