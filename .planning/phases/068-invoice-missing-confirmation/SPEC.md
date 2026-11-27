# Invoice Missing Live Confirmation

## Goal

Run one live development trial for `invoice_missing-01` using the phase 067 candidate and explicit missing-lookup evidence.

## Acceptance criteria

- Only campaign `p02-dev-v5-invoice-missing`, case `invoice_missing-01`, trial 1 is selectable.
- The campaign has a one-call cap and uses the root accounted provider transport.
- The candidate manifest binds the committed P02 source, root guard, and phase 070 authorization.
- No other development case or holdout is opened; no retries; paid spend is zero.

## Stop conditions

Any mismatch, uncertainty, or non-OK response ends the attempt. The one-call allocation is then exhausted and the attempt is not replayed.
