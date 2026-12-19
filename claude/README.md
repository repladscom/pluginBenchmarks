# ChatGPT Ads Intelligence by Replads

Benchmarks for ChatGPT Ads (OpenAI Ads): CPC, CPM, CTR, and budget, by country, industry, and currency. Based on real campaign launches and updated weekly. Ask what advertisers pay for OpenAI advertising and what results they get. Check whether your own CPC or CTR sits in the typical range, and estimate traffic for a planned budget for ads in ChatGPT.

## What you can ask

- "What is the average CPC for ChatGPT Ads in the United States?"
- "Compare CPM across industries in euros."
- "My CTR is 1.2% in B2B software. Is that good?"

## Connect

1. Install the plugin.
2. Connect Replads when asked. A Replads page opens.
3. Sign in or create an account with Google or email, then choose **Allow**.

## What the plugin contains

- A skill that tells Claude how to read and explain the benchmarks.
- A connection to one remote MCP server, `https://api.replads.com/mcp`. It runs no local code.

| Tool | What it does | Access |
| --- | --- | --- |
| `list_benchmark_filters` | Lists accepted countries, industries and currencies | Read only |
| `get_benchmarks` | Returns benchmarks for the selected filters | Read only |

## Data

The plugin sends the selected filters (currency, country or region, industry) to the Replads server, together with the access token of your Replads account. It does not send your conversation or files, and it does not access your ad accounts. See the [privacy policy](https://web.replads.com/privacy-policy.html).

## Support

info@replads.com
