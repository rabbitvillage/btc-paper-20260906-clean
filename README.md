# btc-paper (2026-09-06)

A bounded **paper-trading** (simulated, no real orders) experiment on Polymarket's
5-minute "BTC Up or Down" markets. It only reads public data; there is no
authenticated or order-placing HTTP code in this repository.

> Status: retired. See [NOTE-RETIRED.md](NOTE-RETIRED.md).

## What it does

- Streams Polymarket's 60-second BTC/USD TWAP over the public websocket
  (`wss://ws-live-data.polymarket.com`).
- Every ~4 s it fetches the current 5-minute market from the Gamma API, the
  order books of both outcomes from the public CLOB `/book` endpoint, and the
  Coinbase BTC-USD ticker. Outbound URLs are restricted to an allow-list.
- An external agent writes decision files (`*.json`) into `<data_dir>/inbox/`.
  The runner validates each decision (freshness, probability range, budget cap,
  exit bounds) and simulates fills by walking the real order book, including
  Polymarket's fee curve. It never invents liquidity.
- Positions are closed by pre-committed take-profit / stop-loss levels or held to
  settlement, which is verified from Gamma (`closed` + `resolved` + exact payout).
- Every event is appended to a hash-chained ledger `<data_dir>/events.jsonl`
  (each entry carries the SHA-256 of the previous one); a live snapshot is
  written to `<data_dir>/state.json`.

Limits: 1000 USD virtual starting cash, one entry per round, at most 50 USD and
5% of cash per entry, 10 rounds (50 minutes) after the armed start time.

## Install

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

No environment variables or secrets are required.

## Run

```bash
python paper.py /path/to/data_dir
```

The runner warms up until `<data_dir>/arm.json` appears with a future start time
aligned to a 5-minute boundary, e.g. `{"start": 1757160000}`.

Decision file example (`<data_dir>/inbox/<name>.json`):

```json
{"epoch": 1757160300, "created_at": 1757160310.2, "p_up": 0.61,
 "action": "BUY", "side": "Up", "budget": 20, "max_price": 0.55,
 "take_profit": 0.7, "stop_loss": 0.4, "reason": "short rationale"}
```

`action` may be `BUY`, `SELL`, `HOLD` or `SKIP`.

## License

MIT, see [LICENSE](LICENSE).

---

## 繁體中文說明

這是 Polymarket「BTC 五分鐘漲跌」市場的**紙上交易（模擬，不會真的下單）**實驗，只讀公開資料，程式裡沒有任何需要登入或下單的請求。

- 透過公開 websocket 讀 60 秒 BTC 均價，並定期抓 Gamma 市場資料、CLOB 公開訂單簿、Coinbase 現價；對外網址有白名單限制。
- 外部代理把決策 JSON 放進 `<資料夾>/inbox/`，程式檢查後用真實訂單簿模擬成交（含手續費），並以 Gamma 的結算結果驗證輸贏。
- 所有事件寫進有雜湊鏈的 `events.jsonl`，即時狀態寫在 `state.json`。
- 虛擬本金 1000 美元、每回合最多進場一次、每次最多 50 美元且不超過現金 5%，共 10 回合。
- 不需要任何環境變數或金鑰。執行：`python paper.py <資料夾>`。此實驗已退役，僅供參考。
