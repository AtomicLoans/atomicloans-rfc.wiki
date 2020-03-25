## Intro

Calculating **Total Value Locked (TVL)** is not as straightforward as some other protocols completely built on Ethereum. 

In Atomic Loans, there is **two bitcoin collateral addresses** for every loan (**refundable** and **seizable** collateral).

## Contract addresses

**DAI**
* Funds: `0x7791cF9a85072698e9B805eb8156EC1e9c3fc724`
* Loans: `0xa25Ad02862756680Ee8aE7aa9ccC37D3d3F75A4C`
* Sales: `0x3171781bcfCd9E111225CDB42f33E856BA9F7A5a`
* Collateral: `8be077228f4e8977a2366653a75c0eb3d68d86b3`
* P2WSH: `0x095925A67EDE4FE0D794f7797342528B98C7DA15`

**USDC**
* Funds: `0x3528C164e3fCA20E2333Cf58Ab4B1c99DeF83347`
* Loans: `0x20233a2095787DAC434F20f8954d3758986EF30E`
* Sales: `0xf30Cb0Ae1879b18dEb48932A8a6F362e5789EE01`
* Collateral: `0xacce090abee68402a2fb8e3acbc31b58a9341466`
* P2WSH: `0x1C6148Cb6EED725d8F2F01b4F24040a855B40191`

## Calculating total stablecoins locked in a market

To calculate the total amount of stablecoins locked in a market, simply call `Funds.tokenMarketLiquidity()`

## Calculating total Bitcoin locked in a market

