# tradeos-strategies

Public strategy library for TradeOS.

## Purpose

This repository stores starter and community-contributed strategy specs for the TradeOS library sync pipeline.

## Contribution flow

1. Add or update a JSON file in `strategies/`.
2. Validate it against `_schema/strategy.schema.json`.
3. Open a review and keep node graphs reasonably small.
4. After merge, TradeOS nightly sync imports the library into the default workspace.

## Safety limits

- Hard validation via JSON Schema.
- Max 200 nodes and 400 edges.
- Allow-listed node types only.
- Soft recommendation: keep workflows below ~50 nodes for frontend performance.

## License

MIT
