Liquidations




1. Dave kicks off liquidation, providing funds to the `Sales` contract and providing a hash of a secret D and his Bitcoin address.
2. Alice/Bob/Carol use a 2-of-3 multisig move funds to collateral swap script(s).
3. Dave reveals secret D once he’s satisfied with this.
4. Alice and Bob create “back” signatures. (Next few steps are “modulo Carol”... only 2 out of 3 of them have to do this stuff.)
5. Alice reveals A after being satisfied with Bob’s “back” signature.
6. Bob reveals B after being satisfied with Alice’s “back” signature.
7. Alice and Bob can now collect Dave’s payment because 2 of A,B,C plus D have all been revealed.
8. Dave can retrieve the collateral because 2 of A,B,C have been revealed.

**If Dave fails to reveal secret D in time:**
1. A and B never get revealed.
2. Next sale, 2-of-3 multisig from Alice, Bob, Carol can move the funds to a new swap script.

If Alice, Bob, and Carol fail to reveal secrets A, B, C in time:
1. Dave can’t collect the collateral.
2. If none of A,B,C were revealed, the collateral can stay where it is. (For the next sale attempt, Alice and Bob will move it with a multisig, after the first sale has expired.)
3. If one of those secrets was revealed, then the “back” signatures must be used to protect the non-revealing party.

**If somebody just drops off the face of the planet:**
1. After the liquidation has fully expired, Alice and Bob can get the collateral (refundable to Alice and seizable to Bob).

* “back” just has to mean moving collateral to somewhere Dave can’t get at it.