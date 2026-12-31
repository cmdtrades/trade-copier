# Trade Copier

A Windows app that copies your futures trades from one account to your other accounts, through NinjaTrader 8.

**[Download Trade Copier](https://github.com/cmdtrades/trade-copier/releases/latest/download/TradeCopierSetup.exe)**

![The Trade page, with made-up prices and accounts](chart.png)

## What it does

- Copies every trade, stop and take profit from a leader account to the accounts you pick, 1x to 10x.
- Has its own trading page: live chart, drawing tools, indicators, price alerts, replay, and orders by right-click.
- Closes an account at the daily loss limit you set for it.
- Runs on your own PC. You log in to your firms in NinjaTrader. The app never asks for those passwords.

## Install

1. Install [NinjaTrader 8](https://ninjatrader.com), open it once and sign in.
2. Run `TradeCopierSetup.exe`. Windows may say "Windows protected your PC", because the app has no paid certificate. Click **More info**, then **Run anyway**.
3. In the app, click **Setup**, then **Install into NinjaTrader**.
4. In NinjaTrader, click **New > NinjaScript Editor** and press **F5**.
5. Pick **Sim101** on the Trade page and try one trade with fake prices.

The app updates itself from this page. You can turn that off in Settings.

## Before you use real money

This is an early version. It can place real orders, and you can lose money with it.

- Try everything with practice accounts first. Always trade with a stop.
- Copying has been tested with NinjaTrader's practice accounts, not with real funded accounts.
- Check your firm's rules. Some firms do not allow trade copiers on some accounts.
- Nothing on your PC can close a trade while your PC or internet is down. Only a stop at the broker can.

No warranty. Use it at your own risk. This is not financial advice.

Not connected to or approved by NinjaTrader, Lucid Trading, Apex Trader Funding, Vest Markets or TradingView.
