

# Derivative Fundamentals

## Derivative Contracts

Markets are used to transfer goods, services, funds, risks.

Derivative market is a market developed over time to transfer tisk from one party to another. 

Company A -> Risk -> Derivative Market -> Risk -> Company B
where company A wants to transfer currency risk by doing trade in other country.

Transfer of risk via derivative contract.

Derivative contract: ~Bet on how number (price, ...) evolves in future.
A derivative contract derives its value fom an underlying asset such as a stock, currency, or commodity, hence the name derivative.

In a derivative contract 2 parties take stance on the value of the derivative.
- side A: right to receive payment
- side B: obligation to make those payment

Payment size defined by price of underlying asset.

## Components of derivative contract

Derivative contract will generally include:
- Underlying asset: A derivative contract will derive its value based on the dynamic value of an underlying asset (stocks, bonds, currencies, commodities, market indices, interest rates)
- Long./ short position: 
One party long, other short. If derivative contract ~ bet on number: simplest bet: number will rise or fall.
A bet that the number will raise = long position
A bet that numnber will fall = short position

Example: Hedge fund manager might bet that the price of gold or level of stock market index will rise == Manager is long on gold or the stock market index.

- Expiration date: 
Date when the contract agreement ends, and where differences are settles.
THis also includes delivery types, where applicable.
Physical delivery: At expiration date, the quantity of the udnerlying asset specifief int he contract will be delivered to buyer. (Commodity delivery)
Cash settlment: Difference sin the counterparties positions will be settled in cash rather than delivering the underlying asset.

## Trading strategied and types of derivatives

Derivative contracts can be traded
- Over the counter (OTC)
Customized contracts made through a broker-dealer or directly betwen the two counterparrties.

- Exchange-traded
Standardized contracts freely traded on a formal organized exchange (CME - Chicago Mercantile Exchange, ICE - Intercontinental Exchange)

## Purposes

- Hedging:
Protecting a current financial position (underlying long/short) from potential loss.

Ex: Long position on US stocks, worried about falling US market, hedging by shorting S&P 500 offsetting underlying movement.

- Speculating:
Trying to make guesses about the direction of the underlying asset's value to make a profit.
More cost effectiv than using underlying directly.

## COmmon types

Forward commitment, bc both parties of contract are obligated to deliver
- Forwards
- Futures
- Swaps

Contigent claims -> contract payout depends on future event: One party has right to exercise option or walk away
- Options

# Forward Contract

A forward contract is an agreement between two aprties to exchange an asset for a pre-specified price on a specific date in the future.

Example 1: In one years time party A will purchase 8000 barrels of oil from Party B at $50 per barrel.

Example 2: IN one month's time Part A will purchase $500k USD from Party B for $675k CAD (locking FX rate now).

Example 3: In 5y's time Party A will purchase 600 tryo ounces of gold from Party B for $900k USD.

## Purpose:

OTC contract. Customizability of forward contracts very useful for hedging.

Example: industries that heavily rely on a commodity such as an airline on jet fuel, can hedge the price of fuel using forwards to reduce volatile prices.

## Components of a forward contract

- Underlying Asset (Commodity, stock, interest rate, currency)
- Delivery date (expiration date)
- Specified price agreed upfront
- Quantity: OTC forward contract size tailored between 2 parties (unlike futures)
- Type of Delivery: Physical vs cash

## Profit-Loss Pay-off Diagrams

TODO: Generate a 
left pane: forward contract long position vs underlying asset price
right pane: forward contract short position vs underlying asset price

Example: 
Buying oil, locking $50 USD barrel price delivery 1y: 
In one year: now spot price $55 -> profit of $5/barrel

Example 2:
- A party needs 10k barrels of oil in 3 months
- Worry about rising oil price, so enter into forward contract to purchase 10k barrels at $50/barrel in 3 months
- At expiration: spot price $55/barrel -> $5/barrel profit -> 10000 * 5 = $50k profit

- At expiraton spot price $40/barrel -> $10/barrel overpaid -> $100k overpaid

# Futures contract

A futures contarct is similar to a forward contract. It is an agreement to exchange an underlying asset for a pre-specified price at a specified date in the future. 

Major differences:
- Futures contracts have standardized contract terms.
- Futures contracts are traded on exchange srather than over the counter.
- Future contracts involve depositing initial margins. 
- Futures contracts are mark-to-market daily, subject to margin calls.

Futures contracts are often used for heding, howeverfutures contracts are often more attractive for speculating than forwards.

Two reasons:
- Futures contracts offer liquidity because they're traded on exchanges. 
- Futures contracts offer leverage through margins

## Components

Key components:
- Underlying asset (stock, a stock index, a commodity, a currency, ...) 
- Expiration date, often quoted in months. 
- Price agreement upfront. 
- The contract size standardized (contracts for oil: 1,000 barrels/contract). 
- Type of delivery: physical delivery or cash settled. 
- Tick size: minimum increments that the price will move by. 
- Margin: initial margin and a maintenance margin.

## Profit-Loss Pay-off Diagrams

Similar to a forward contract, a long position beenfits the higher the price of ther uncerlying asset.
A short position benefits the lower the price of the underlying asset.

TODO: Generate a 
left pane: forward contract long position vs underlying asset price
right pane: forward contract short position vs underlying asset price
 
(very similar to forward contract)

## Margin Requirements

A major difference between forwards and futures is that futures contracts are settled daily. A counterparty's margin account is credited or debited as the spot price of the underlying asset changes.

| Speculator | Hedger
Initial Margins | 4950 | 4500
Secondary | 4500 | 4500

Initial margin: The amounmt of money that needs to be deposited with the exchange to open buy or sell position
Secondary margin: 

If the margin account of the buyer or seller falls below the minimum required margin or secondary margin, a margin call will happen. The counterparty is required to depositt more moneyt ino the margin account to retain their position.

Example: Oil futures contract

Delivery date: 3 DTE
Futures Prices: $50 USD/barrel
Contract size: 1000 barrels
Tick: $0.01
Tick value: $10 (1000 * 0.01)
Number of contracts: 10
Total # barrels: 10,000
Initial margin: $5,000
Maintenance Margin: $3,000


Initial Margin = Deposit required per contract (!) to open new contract with exchange. 
Maintenance Margin = Minimum balance required per contract (!) to keep in account with exchange.

If balance in margin account dips below $30k, the counterparty will be asked for a margin call.

Exposure for both counterparties: $50/barrel * 1000 * 10 = $500,000 USD
Increments: tick * contract size * # contracts  = $0.01 * 1000 * 10 = $100

Initial margin: Each counterparty need to deposity $50,000 with the exchange.
Maintenance Margin: $30,000

Day 0: $50/barrel
Day 1: $51.1/barrel

XXXX Example in Excel to calculate wether there would be a margin call
https://www.linkedin.com/learning/derivatives-fundamentals/futures-contract-pricing-excel-demonstration?autoSkip=true&resume=false&u=81316978

## Futures price calculation

Example: 
Buying 1000 barrels oil in 1 year.

Two strategies:
- Buy oil now and hold for 1 year (borrow money, interest, and storage)
  Cost = Spot price + Carry Cost (Interest + Storage) - Carry Return (bond coupon payment, not here)
  Cost = $50/barrel * 1000 + ($50 * 1000) * 5% loan + $2000 storage = $54,500

- Buy a futures contract: Buy the futures contract for 1000 barrels of oil with an expiration in 1y.
  Cost = Futures contract cost
  Cost = $55,000 ($55/barrel)

How to profit:
If spot price and futures price are not in equilibrium: Arbitrage opportunity
- Strategy 1: Buy and hold physical, costs $54.5k 
- Strategy 2: Sell a futures contract, giving $55k cash
=> Profit $500

# Options

An option gives one party the right, but not the obligation, to buy or sell an underlying asset at a specific price by or at a specific date.

If the party that has the right to buy or sell chooses to exercise their option, the counterparty to the contract must deliver. The two basic options include:

- Call option: to buy an underlying asset at a specified price in the future.
- put option: to sell an underlying asset at a specfied pice in the future.

## Purpose

- Hedging
- Speculating
- Combining to strategies

## Example

Call option: right to buy 1000 barrels of oil at $50 in one year's time. 

In one year: 55$/barrel -> would exercise

Put option: right to sell 600 troy ounces of gold for $1500/trpy ounce in 6 momths.

In 6 months: spot price $1600 -> not exercise option, since can get more money in spot amrket.

## Components

- Underlying asset: equity, share, commodity
- Expiration date
- Strike price
- Contract size: stock options: 100 shares/contract
- Type of delivery: cash settled vs physical
- Premium: Cost of option
- Type of option: American (exercised anytime) vs European option (exercised at expiry)

## Real exmaple

IBM June 18 2021 U (american option)

Greeks:
- Delta: Relationship between an auctions price and underlying asset price

Ex.: Delta 0.5630 : If the stock price increases by $1, the option price rises by $0.563

Put option: 

Ex.: Delta -0.4345 : If the stock price increases by $1, the option price falls by $0.4345


xxxx Long call / short call
XXXX Long put / short put

## Moneyness

Moneyness refers to whether an option has intrinsic value by comparing the strike and spot prices.

Example: 

Call option: 
- Spot price > strike price : option is in the money (ITM)
- Spot price = strike price : option is at the money (ATM)
- Spot price < strike price : option is out of the money (OTM)

Put option: 
- Spot price > strike price : option is out of the money (OTM)
- Spot price = strike price : option is at the money (ATM)
- Spot price < strike price : option is in the money (ITM)
