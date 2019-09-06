1. Bob starts lending by creating a Loan `Fund` and `deposit`ing stablecoins tokens
    * Bob also specifies whether this is a custom or non-custom loan fund
2. Alice requests a loan by providing proof of funds to the agent of Bob, as well as their secret hashes and Bitcoin public key
3. Bob's agent requests a loan on behalf of the borrower by calling `Funds.request`. This moves the stablecoin tokens to the `Loans` contract, and creates a new `Loan`. 
4. Alice locks her Bitcoin into the [Bitcoin Collateral script](https://github.com/AtomicLoans/atomicloans-rfc/wiki/Collateral)
5. Once the Bitcoin transaction has at least 1 confirmation, Bob calls `Loan.approve` to approve the locking of the collateral
6. Alice calls `Loans.withdraw` and reveals `Secret A1` to receive stablecoin tokens. 
7. 

**If Bob fails to approve locking of the collateral**

1. Bob or Carol can cancel the loan by calling `Loans.cancel` which will reveal `Secret B` or `Secret C` necessary for unlocking the collateral

