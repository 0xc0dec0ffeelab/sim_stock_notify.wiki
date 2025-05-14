## 股價
如果你只需要保留 `symbol`（股票代碼）、`price`（股價）和 `ts`（時間戳），可以使用以下的 SQL 語句來建立資料表：

```sql
CREATE TABLE IF NOT EXISTS stock_prices (
    symbol VARCHAR(10) NOT NULL,
    price NUMERIC(12,4),
    ts TIMESTAMPTZ NOT NULL,
    UNIQUE(symbol, ts)
);
```

```sql
SELECT create_hypertable('stock_ticks', 'ts');
```

- 欄位解釋：

1. **`symbol VARCHAR(10) NOT NULL`**

   * 股票代碼（例如：AAPL、TSLA），最大長度為 10 個字元。
   * `NOT NULL` 表示這個欄位不能為空。

2. **`price NUMERIC(12,4)`**

   * 股票價格，允許最多 12 位數，其中 4 位是小數。
   * 例如：`1234.5678`

3. **`ts TIMESTAMPTZ NOT NULL`**

   * 時間戳，使用 `TIMESTAMPTZ` 類型，代表帶時區的時間戳記。
   * `NOT NULL` 表示這個欄位不能為空。

4. **`UNIQUE(symbol, ts)`**

   * 組合唯一約束，保證同一個 `symbol`（股票代碼）在同一個 `ts`（時間戳）下只能有一筆紀錄。



## 訂閱

```sql
CREATE TABLE subscriptions (
    user_id TEXT,
    stock_id TEXT,
    x_percent NUMERIC,
    y_minutes INT
);
```


## 註冊/登入
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```
> pgcrypto 或 uuid-ossp 產生 UUID。
