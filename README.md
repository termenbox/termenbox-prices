# termenbox-prices

One file, `prices.json`: per-token prices of AI models, which the [Termenbox](https://termenbox.dev) server reads to
turn token counts into dollars. It is not a general price service and carries no promise of accuracy.

- Built from two public lists, LiteLLM's `model_prices_and_context_window.json` (MIT) and OpenRouter's `/api/v1/models`,
  by the price-mirror script in the Termenbox ci repository. A model whose two prices are more than 10x apart is dropped.
- Updated only by pull request: the diff against the last file is the pull request body, and merging it publishes.
- Format: LiteLLM-shaped (dollars per token, keyed by a normalised model id such as `claude-sonnet-4-5`).
- Served at `https://raw.githubusercontent.com/termenbox/termenbox-prices/main/prices.json`.

Sources keep their own licences; prices are facts as published by the model providers. Check a provider's page
before relying on a figure for billing.

To report a problem, write to **security@termenbox.dev** for security matters, or ask in the
[product repository](https://github.com/termenbox/termenbox).
