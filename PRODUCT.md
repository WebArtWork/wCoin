# wCoin (coin.webart.work): requirements for the chain

Source: the product site https://coin.webart.work (read in full on 2026-11-28).
The site calls itself a proposed product direction; items it marks "planned" are
marked here too. This file maps the product to the chain and its services, and
lists what the owner still has to decide. It moves into the chain repository
once that exists.

## The product in one paragraph

wCoin is one currency for the WAW ecosystem: games first, then apps, software,
subscriptions, templates, AI and API credits. A user has one WAW account with one
wallet and one balance across every participating product. They earn wCoin by
playing and through campaigns, get bonus wCoin back on eligible purchases
(planned), top up with real money, spend it in any participating product, and
buy and sell eligible game items with other players on a marketplace. It is
designed for use, not speculation: external exchange listing, cash-out and
external pricing are explicitly undecided.

## Requirements and how the chain meets them

| # | Requirement (from the site) | On chain | Off chain / service |
|---|---|---|---|
| R1 | One balance per WAW account, across all participating products | Native coin balance in the bank module (Sovereign chain constructor) | WAW account to address mapping, custodial or user wallet (decision D7) |
| R2 | Earn through gameplay, achievements, missions, loyalty, campaigns | blockchain-rewards programs funded per game or campaign; or direct sends from a game's treasury | Games report activity as weights or call a rewards service |
| R3 | Only approved games and products issue rewards and items | blockchain-identity roles (for example `game`, `issuer`), granted by governance or a WAW council group | WAW decides who joins |
| R4 | Every issuance has a business reason (acquisition, retention, loyalty, discovery) | Rewards programs are named, budgeted and visible on chain; events per payout | Reporting dashboard |
| R5 | Top up: buy wCoin with real money (500, 1,200 + bonus, 2,500 + bonus) | A treasury account sends wCoin | Payment service (card, other methods), KYC rules per jurisdiction |
| R6 | Bonus wCoin tracked apart from purchased wCoin, shown as one balance, bonus spent first, bonus can expire (planned) | Option A: a separate token `bonus` (blockchain-token) with the WAW treasury as admin; Option B: tracked only in the wallet service | Wallet shows one total; spending order and expiry in the wallet/payment service |
| R7 | Cashback: part of a purchase returns as bonus wCoin (planned) | Sends or rewards from a cashback program | Purchase events from WAW products |
| R8 | Spend across games and products, full or partial payment, special wCoin prices, wCoin-only content | Bank sends to the product's account | Product checkout integrates the wallet |
| R9 | Refunds follow the original payment composition; related bonuses can be reversed | Treasury sends back; bonus reversal needs admin control of the bonus token (Option A) or service records (Option B) | Payment service |
| R10 | Player-to-player marketplace for eligible items, with fees; items stay connected to their games | **Not in the framework yet.** Needs items on chain (one token per item type with blockchain-token, or unique items with an NFT module) and an escrow marketplace module with fees | Marketplace web app; games decide which items are eligible |
| R11 | Wallet answers: how many, where from, where to spend, what can I unlock | Queries and events (bank, rewards, token) and the chain website explorer | Wallet UI with blockchain-client |
| R12 | External exchanges, cash-out, external price: undecided | Nothing until decided; IBC stays off | Legal review before any of these |

## What the framework already covers

Sovereign chain constructor (chain, website, validator kit, releases), blockchain-token
(bonus token, item tokens), blockchain-identity (approved issuers), blockchain-rewards
(earn and campaigns), blockchain-client (wallet and products in TypeScript).

## What is missing

- **Marketplace module (R10)**: list an item with a price in wCoin, buy with escrow,
  cancel, a fee to a fee account, events. Decide fungible item tokens versus unique
  items first (D9). This is new module work, a candidate for `blockchain-market`.
- **Services**: wallet and account mapping, payment top-up, cashback, refunds. These
  are WAW products outside the chain.

## Decided (2026-11-28)

- D1 Repository: `WebArtWork/wCoin`.
- D2 Module path `github.com/WebArtWork/wcoin`, binary `wcoind`.
- D3 Address prefix `wcoin` (addresses `wcoin1...`).
- D4 Native coin wCoin, symbol `WCOIN`, display `wcoin`, base `uwcoin`, 6 decimals.
- D8 Bonus wCoin: tracked in the wallet service only (Option B); one coin on chain.

## Decisions the owner must still make

- D1 Repository of the chain: `WebArtWork/wCoin` (exists, empty) or `IT-Kamianets/wcoin-chain` (the name on chain.itkamianets.com).
- D2 Go module path and binary (for example `github.com/WebArtWork/wcoin`, binary `wcoind`).
- D3 Address prefix (for example `wcoin`): permanent after launch.
- D4 Native coin: name (`wCoin`?), symbol (`WCOIN`?), base unit and decimals (6 or 18).
- D5 Initial supply and its accounts (treasury, rewards budgets, team), and inflation (mint parameters; zero inflation suits a utility coin).
- D6 Validators of the testnet and mainnet, staking parameters.
- D7 Custody: users hold their own keys, WAW holds keys for accounts (custodial), or both.
- D8 Bonus wCoin: on chain as a separate token (Option A) or only in the wallet service (Option B).
- D9 Items: which games put items on chain, fungible or unique, who may create them.
- D10 Token creation policy: everyone, allowed creators, or the `issuer` role; creation fee.
- D11 Fees: gas price, marketplace fee, who receives fees.
- D12 Legal: top-up with real money, refunds, and the undecided exchange and cash-out questions.
