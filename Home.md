> It's a game to get money.

An AI Agent-powered autonomous cryptocurrency trading system made in Python. https://smtm.msalt.net

[![icon_wide_gold](https://user-images.githubusercontent.com/9311990/161744914-05e3d116-0e9b-447f-a015-136e0b9ec22b.png)](https://smtm.msalt.net/)

A chat-driven **AI Agent** orchestrates the system — registering accounts, managing profiles, and starting/stopping one or more trading sessions in parallel — while each session runs its own fixed-interval loop that executes the actual trades.

1. **SystemOperator** (the chat agent) creates / starts / stops / compares sessions via tools
2. Each session's **TradingOperator** runs a fixed-interval loop: `DataProvider → Strategy → SafetyGuard → Trader → Analyzer`
3. **Strategy** is pluggable — Buy & Hold, RSI, SMA, or a single LLM judgment per tick (`LLM`)
4. **SafetyGuard** enforces trading limits before every order; **SystemMonitor** logs all activity, tagged by session

❗ It is not suitable for high-performance machines that must process many trades within seconds.

![smtm-procedure](https://github.com/msaltnet/smtm/assets/9311990/1455246e-90c2-4093-8345-33276ebae50b)

## Features
- Chat-based orchestration agent: register accounts, manage profiles, run parallel trading sessions
- Pluggable strategies on a fixed interval: Buy & Hold, RSI, SMA, or a single LLM judgment per tick (`LLM`)
- **Multi-exchange trading: Upbit (KRW), Bithumb (KRW), Binance (USDT)**
- Safety guardrails (max trade amount, daily trade limit, loss ratio ceiling)
- Telegram chatbot control — **paper trading by default**
- Pluggable LLM client — Claude implemented; OpenAI / Ollama planned

Controlling the automated trading program via the Telegram messenger:

![smtm_bot](https://user-images.githubusercontent.com/9311990/150667094-95139bfb-03e0-41d5-bad9-6be05ec6c9df.png)

![smtm-telegram-mode](https://github.com/msaltnet/smtm/assets/9311990/22ba2ebd-13e6-4eee-a829-94209c5618a9)

## Where to next
- [0. How to setup and run](https://github.com/msaltnet/smtm/wiki/0.-How-to-setup-and-run)
- [2. Architecture](https://github.com/msaltnet/smtm/wiki/2.-Architecture)
- [6. Exchanges and trading](https://github.com/msaltnet/smtm/wiki/6.-Exchanges-and-trading)

## Related Book

[![smtm-book](https://user-images.githubusercontent.com/9311990/157685437-dcedd2c0-9f0c-400c-a3d4-017354279b60.png)](http://www.kyobobook.co.kr/product/detailViewKor.laf?mallGb=KOR&ejkGb=KOR&barcode=9788997924967)
