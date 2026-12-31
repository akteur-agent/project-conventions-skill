# Money, payments, and trading

Read when a project represents financial amounts, processes payments, or places trades. Define the authoritative representation, precision, rounding, and audit requirements for the relevant assets and operations; small mistakes can cause financial or compliance harm.

## Amounts

- Do not use binary floating point as the authoritative representation for exact financial amounts or calculations where rounding errors affect outcomes. Use integer minor units or a suitable decimal/rational type according to the asset and operation.
- Record currency or asset and scale/precision wherever amounts are stored or exchanged. Do not assume every asset has the same smallest unit.
- Check numeric range and serialization behavior across the database, language runtimes, and clients. In JavaScript, integers beyond the safe range require `BigInt` or another exact representation.
- Use documented rounding rules at explicit boundaries. Verify allocation and split calculations preserve required totals and invariants.
- Choose JSON representation as part of the API contract. Strings can preserve large or exact values across clients; document units and parsing requirements if used.

## Payments

- Use a maintained payment provider or established payment library; do not implement payment protocols or cryptography from scratch.
- Make authorization, idempotency, retries, refunds, reconciliation, and failure states explicit. Do not retry an operation in a way that can charge twice.
- Use provider test environments for development and tests. Keep test and production credentials/endpoints separate.
- Record only data needed for reconciliation, support, and applicable obligations. Define access, retention, redaction, and integrity controls for payment logs.

## Automated trading

- Simulation or paper mode is useful for development. Any transition to live trading must be explicit, visible, and authorized by the account owner; never enable it on a user's behalf without authorization.
- Define and enforce risk limits appropriate to the strategy and account, such as per-order, daily, and drawdown limits, at a trusted execution boundary.
- Provide an independently effective control to stop new orders, and define whether it remains active after restart.
- Use unique idempotency identifiers and reconcile order status before retrying after timeouts or ambiguous responses.
- Fail closed when market or account data is missing, stale, or contradictory. Test boundary values, precision, rounding, limits, and recovery paths.
