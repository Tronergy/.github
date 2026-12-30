## Tronergy

We rent out TRON energy, so that a USDT (TRC-20) transfer burns less TRX. Our API also relays USDT transfers that you sign in a wallet without TRX.

**What does a USDT transfer burn without energy?** 6.4285 TRX if the recipient holds USDT, because it needs 64,285 energy. 13.0285 TRX if the recipient holds none, because it needs 130,285. Bandwidth adds up to 0.345 TRX. We read these numbers from TRON blocks on 26 December 2026. Energy is sold in rounded sizes, 65,000 and 131,000. To check your own transfer on a public node, run `npx tron-usdt-fee RECIPIENT`.

**[tronergy.io](https://tronergy.io)** · [Buy energy without an account](https://dash.tronergy.io/buy) · [Documentation](https://docs.tronergy.io) · [Live price](https://tronergy.io/price)

### Order TRON energy without an account, also in an AI chat

You pay with one TRX transfer from your own wallet. There are three ways to start:

- **Link:** `https://dash.tronergy.io/buy#from=SENDER&to=RECEIVER`, with the wallet that sends the USDT and the address that receives it. The shop chooses the size and shows the price.
- **Any AI assistant that opens web pages:** say "Open https://docs.tronergy.io/docs/api/pricing , follow its link to docs.tronergy.io/order and help me order energy", and add your two addresses.
- **ChatGPT, Claude and other apps, if your plan lets you add an MCP server:** add `https://docs.tronergy.io/mcp`. Its tool `create_energy_order` creates an unpaid order in the chat, with the exact amount and a payment page. [How to connect](https://docs.tronergy.io/docs/guides/order-in-chat)

Pay the exact amount, only once, and not from an exchange. Wait until the energy is there, then send the USDT. We never ask for a private key or a seed phrase.

Read more: [how to order with an AI assistant](https://tronergy.io/order-energy-with-ai), [what a USDT transfer costs](https://tronergy.io/usdt-trc20-fee), [is Tronergy safe?](https://tronergy.io/is-tronergy-safe)

### Free tools for TRON developers

| Tool | What it does |
| --- | --- |
| [tronergy-packages](https://github.com/Tronergy/tronergy-packages) | SDKs for JavaScript, Python and PHP, an n8n node, LangChain tools, examples for AI agents |
| [tron-usdt-fee](https://github.com/Tronergy/tron-usdt-fee) | The network fee of one USDT transfer, before you send it |
| [tron-error-explainer](https://github.com/Tronergy/tron-error-explainer) | Cause and fix for each TRON error |
| [tron-mock-node](https://github.com/Tronergy/tron-mock-node) | A local TRON node for tests, without a testnet |
| [tron-permissions](https://github.com/Tronergy/tron-permissions) | Encode, compare and check account permissions before you sign |
| [tron-tx-verdict](https://github.com/Tronergy/tron-tx-verdict) | Did a payment really arrive, and is it safe to send it again? |
| [tron-energy-price-history](https://github.com/Tronergy/tron-energy-price-history) | Our hourly energy prices as CSV, open data |
| [usdt-trc20-payout-bot](https://github.com/Tronergy/usdt-trc20-payout-bot) | Telegram bot for USDT payouts: you approve, it rents the energy and sends once |
| [dify-tron-usdt](https://github.com/Tronergy/dify-tron-usdt) | Two Dify workflows: why a transfer burned TRX, and what a USDT transfer costs. 中文说明 |
| [shkeeper-tron-energy](https://github.com/Tronergy/shkeeper-tron-energy) | SHKeeper module: rent energy before each USDT sweep and payout. На русском: [README](https://github.com/Tronergy/shkeeper-tron-energy/blob/main/README.ru.md) |
| [tron-energy-mcp](https://github.com/Tronergy/tron-energy-mcp) | Read the price and order energy in an AI chat |

The free tools need no account, except that `shkeeper-tron-energy` and `usdt-trc20-payout-bot` need an API key. `tron-usdt-fee`, the SDKs, the price history, the SHKeeper module, the payout bot, the Dify workflows and the MCP server use our servers; the other four never call them. These are not official TRON or Tether projects.
