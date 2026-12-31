# MCP response samples

Market-data samples here are **synthetic**. Symbols, index names, dates, prices,
and volumes are invented; only the field structure follows the NSE MCP
responses. Values are random and not internally consistent (for example, a low
may exceed a high), so do not use them to test calculations.

`*_tools.json`, `*_prompts.json`, `*_resources.json`, and
`cm_prompt_market_wrap.txt` are server interface descriptions, not market data.

Object samples carry `"_synthetic": true`, which is not part of the real
response. Never commit recorded market data to this directory.
