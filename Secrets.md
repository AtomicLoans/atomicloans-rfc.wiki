The secrets used in the lending/borrowing portion of the protocol are as follows:

* Secret A
    * Used to prove that Alice withdrawn the loan. Revealed on `Loans.withdraw`
* Secret B
    * Revealed by Bob when they wish to allow Alice to retrieve her Collateral after repaying the loan by calling `Loans.accept`. 
* Secret C
    * Revealed by Carol when they wish to allow Alice to retrieve her Collateral after repaying the loan by calling `Loans.accept`. 

The secrets used for liquidations are as follows:

* Secret A
* Secret B
* Secret C

Note: When requesting a loan, each party provides 4 secret hashes. 1 for the lending/borrowing portion of the debt agreement, and 3 to allow for up to 3 liquidations to occur, in case the first 2 fail. 