# DAML Token Exchange System - User Flow Chart V2

## Overview

This is a flow to swap DAML tokens based on DAML token standard. Based on this flow, we can discuss and merge this flow into the main `USER_FLOW_CHART` doc later.

## DAML Token Standard

DAML token standard can be found here: https://docs.daml.com/daml-finance/instruments/token.html

## System Architecture Overview

```mermaid
sequenceDiagram
    participant CentralBank
    participant CommercialBank
    participant LiquidityProvider
    participant Trader

    rect white
        note over CommercialBank, Trader: Initialize Bank Accounts
        CommercialBank ->> CommercialBank: Create Token Pair account<br/>[Commercial Bank owns]
        Trader ->> CommercialBank: Request to create Trader account
        CommercialBank -->> Trader: Account created<br/>[Trader owns]
        LiquidityProvider ->> CommercialBank: Request to create LP account
        CommercialBank ->> LiquidityProvider: Account created<br/>[LP owns]
    end

    rect white
        note over CentralBank, Trader: Issue and Mint Token
        CentralBank ->> CentralBank: Issue new tokens X & Y
        CentralBank ->> CommercialBank: Mint X & Y to Token Pair Account
		CommercialBank ->> CommercialBank: Set up X-Y rate
        CentralBank ->> LiquidityProvider: Mint X & Y to Liquidity Provider account
        CentralBank ->> Trader: Mint X to Trader account
    end

    rect white
        note over CommercialBank, LiquidityProvider: Provide Liquidity
        LiquidityProvider ->> CommercialBank: Provide liquidity to Token Pair account
        CommercialBank -->> LiquidityProvider: Some LP tokens
    end

    rect white
        note over CommercialBank, Trader: Swap X to get Y
        Trader ->> CommercialBank: Request to swap from X to Y
		CommercialBank ->> CommercialBank: Calculate Y amount<br/>from X-Y rate and given X amount
        CommercialBank -->> Trader: Accept the swap, take X "holding" and return Y "holding"
    end
```

## To improve

- Implement the X-Y rate logic
- Implement the logic to calculate Y-swap-amount from X-Y rate and given X-swap-amount
- Implement the logic to split and merge "holdings"
- Implement the logic to set up everything for `daml start` in `Main.daml`
