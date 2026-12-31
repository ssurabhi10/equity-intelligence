# Tool Schemas — NSE MCP Servers (verbatim from live `tools/list`)

Captured: 2026-12-26 via JSON-RPC `tools/list` against the raw endpoints.
Source files: `raw/bhav_tools.json`, `raw/cm_tools.json` (unedited server responses).

> Schema quirk (verified): **every parameter is listed in `required`**, yet tool
> descriptions document defaults — the servers use sentinel values:
> pass `0` for numeric defaults, `""` or `null` for string defaults, and
> `"today"` to omit a date. Treat "required" as "must be present in the
> arguments object", not "must be meaningful".

---


## Server: nse-bhavcopy (historical EOD) — 25 tools

### `compare_indices`

Parameters:

**indexNames**
- type `array`
  List of 2 to 10 NSE index names, case-insensitive. Example: ["Nifty 50", "Nifty Midcap 100", "NIFTY Smallcap 100"]
  items: `string`

**months**
- type `integer`
  Number of months to compare. 1–24. Default: 6. Pass 0 for default.

**date**
- type `string`
  End date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.


### `compare_stocks`

Parameters:

**symbols**
- type `array`
  List of NSE symbols to compare. Example: ["TCS", "INFY", "WIPRO"]. Max 10.
  items: `string`

**months**
- type `integer`
  Number of months to compare. 1–24. Default: 6


### `force_gc`

Parameters: none.


### `get_52_week_high_low`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: RELIANCE, TCS, INFY


### `get_bulk_quote`

Parameters:

**symbols**
- type `array`
  List of NSE symbols. Example: ["RELIANCE", "TCS", "INFY", "HDFCBANK"]. Max 50.
  items: `string`


### `get_cache_status`

Parameters: none.


### `get_corporate_actions`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: INFY, BRIGADE, RELIANCE

**fromDate**
- type `string`
  Start date yyyy-MM-dd. Default: 5 years ago.

**toDate**
- type `string`
  End date yyyy-MM-dd. Default: today.


### `get_index_history`

Parameters:

**indexName**
- type `string`
  NSE index name, case-insensitive. Examples: Nifty 50, Nifty Bank, Nifty IT, India VIX

**months**
- type `integer`
  Months to fetch in this chunk. Max 12. Default: 3. Pass 0 for default.

**endDate**
- type `string`
  End date for this chunk in yyyy-MM-dd format. Omit or pass 'today' for latest data. Pass next_end_date from a previous response to fetch older chunks.


### `get_index_movers`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.

**period**
- type `string`
  Period: 1D (default), 1W, 1M, 3M, 6M or 1Y.

**n**
- type `integer`
  Number of gainers and of losers to return. Default: 10, Max: 50. Pass 0 for default.

**scope**
- type `string`
  'equity' (default) for equity indices only, or 'all' for every index in the NSE file.


### `get_index_performance`

Parameters:

**indexName**
- type `string`
  NSE index name, case-insensitive. Examples: Nifty 50, Nifty Bank, Nifty IT, Nifty Midcap 100

**date**
- type `string`
  As-of date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.


### `get_index_snapshot`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.

**filter**
- type `string`
  Optional case-insensitive substring to match against index names. Omit or pass empty for all indices.


### `get_index_valuation`

Parameters:

**indexName**
- type `string`
  NSE index name, case-insensitive. Examples: Nifty 50, Nifty Bank, Nifty IT, Nifty Midcap 100

**months**
- type `integer`
  Look-back window in months. Default: 24. Max: 60. Pass 0 for default.

**date**
- type `string`
  As-of date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.


### `get_ltp_by_date`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: RELIANCE

**date**
- type `string`
  Date in yyyy-MM-dd format.


### `get_market_breadth`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Returns nearest trading day if holiday.


### `get_market_mood`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.


### `get_price_performance`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: HDFCBANK, WIPRO


### `get_stock_history`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Examples: RELIANCE, TCS, INFY, HDFCBANK, WIPRO

**months**
- type `integer`
  Months to fetch in this chunk. Max 3. Default: 3. Pass 0 for default.

**endDate**
- type `string`
  End date for this chunk in yyyy-MM-dd format. Omit or pass 'today' for latest data. Pass next_end_date from a previous response to fetch older chunks.


### `get_stock_vs_index`

Parameters:

**symbol**
- type `string`
  NSE stock symbol. Examples: RELIANCE, TCS, HDFCBANK

**indexName**
- type `string`
  Benchmark NSE index name, case-insensitive. Default: Nifty 50. Examples: Nifty 50, Nifty Bank, Nifty IT, Nifty 500

**months**
- type `integer`
  Number of months. 1–24. Default: 12. Pass 0 for default.

**date**
- type `string`
  End date in yyyy-MM-dd format. Omit or pass 'today' for the latest available day.


### `get_top_by_volume`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Use today's date for current data.

**n**
- type `integer`
  Number of stocks to return. Default: 10, Max: 50

**sortBy**
- type `string`
  Sort metric: 'volume' (traded quantity, default) or 'value' (turnover in ₹).


### `get_top_movers`

Parameters:

**date**
- type `string`
  Date in yyyy-MM-dd format. Use today's date for current data.

**n**
- type `integer`
  Number of stocks to return. Default: 10, Max: 50

**direction**
- type `string`
  Direction: 'gain' for top gainers, 'loss' for top losers.


### `get_volatility`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: TATASTEEL, BAJFINANCE

**days**
- type `integer`
  Number of trading days to analyse. Min: 10, Max: 252 (1 year). Default: 30


### `get_volume_analysis`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: RELIANCE, ICICIBANK

**days**
- type `integer`
  Number of trading days to analyse. Min: 5, Max: 252. Default: 30


### `moving_average`

Parameters:

**symbol**
- type `string`
  NSE stock symbol in uppercase. Example: HINDALCO

**days**
- type `integer`
  Number of trading days. Common values: 20, 50, 100, 200


### `nse_lookup_symbol`

Parameters:

**query**
- type `string`
  Partial symbol or keyword to search. Case-insensitive. Examples: 'HDFC', 'TATA', 'RELIANCE'


### `search_symbols`

Parameters:

**query**
- type `string`
  Search query — company name, partial symbol, or keyword. Examples: 'TATA', 'HDFC', 'BANK'



## Server: nse-cmmkt (live market) — 18 tools

### `cm_get_allstocks_status`

Parameters: none.


### `cm_get_bond_stocks`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 100, max 500). Pass 0 for default.

**symbolFilter**
- type `string`
  Symbol prefix filter. Empty string for all bonds.


### `cm_get_call_auction_stocks`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 100, max 500). Pass 0 for default.

**symbolFilter**
- type `string`
  Symbol prefix filter. Empty string for all call auction stocks.


### `cm_get_closing_bell`

Parameters: none.


### `cm_get_data_status`

Parameters: none.


### `cm_get_equity_stocks`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 100, max 500). Pass 0 for default.

**symbolFilter**
- type `string`
  Symbol prefix filter (e.g. 'RELI'). Empty string for all equity stocks.


### `cm_get_index_quote`

Parameters:

**indexName**
- type `string`
  Exact NSE live index name, case-insensitive (e.g. 'NIFTY 50', 'NIFTY BANK', 'INDIA VIX')


### `cm_get_live_gainers`

Parameters: none.


### `cm_get_live_indices`

Parameters:

**group**
- type `string`
  Index group: all (default), derivatives, broad, sectoral, strategy, thematic, fixed_income. Empty string for all.

**nameFilter**
- type `string`
  Case-insensitive text that the index name must contain (e.g. 'BANK', 'MIDCAP'). Empty string for no filter.


### `cm_get_live_losers`

Parameters: none.


### `cm_get_live_market_data`

Parameters:

**index**
- type `string`
  Variation type: 'gainers' or 'loosers'


### `cm_get_market_wrap`

Parameters: none.


### `cm_get_open_bell`

Parameters: none.


### `cm_get_sme_stocks`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 100, max 500). Pass 0 for default.

**symbolFilter**
- type `string`
  Symbol prefix filter. Empty string for all SME stocks.


### `cm_get_stock_quote`

Parameters:

**symbol**
- type `string`
  Exact NSE symbol (e.g. 'RELIANCE', 'TCS', 'INFY', '1048IIFL27')


### `nse_get_gainers`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 10, max 50). Pass 0 for default.


### `nse_get_losers`

Parameters:

**limit**
- type `integer`
  Max stocks to return (default 10, max 50). Pass 0 for default.


### `nse_get_market_movers`

Parameters:

**indexName**
- type `string`
  Index filter: null or empty for ALL securities (default), or NIFTY, BANKNIFTY, NIFTYNEXT50

**limit**
- type `integer`
  Max stocks per direction (default 10, max 50). Pass 0 for default.

