This document describes the differences between how Agicash handles output amounts for sends and receives. The question explored is why `CashuSendQuote`s do not need to store output amounts for change.

## Receives/Swaps: Known Amounts Upfront

**For receives** (`cashu-receive-quote-service.ts:384-389`):
```typescript
const outputAmounts = getOutputAmounts(amountInCashuUnit, keys);
// Returns e.g., [512, 256, 128, 64, 32, 8] for 1000 sats

const result = await this.cashuReceiveQuoteRepository.processPayment({
  quote,
  keysetId,
  outputAmounts,  // Stored in DB
});
```

**For swaps** (`cashu-send-swap-service.ts:159-162`):
```typescript
outputAmounts = {
  send: getOutputAmounts(totalAmountToSend, keys),
  change: getOutputAmounts(amountToKeep, keys),
};
```

Both know the exact amounts beforehand, so they compute optimal denominations and store them.

---

## Send Change: Blank Outputs (NUT-08)

**For send change** (`cashu-send-quote-service.ts:415-424`):
```typescript
const amounts = sendQuote.numberOfChangeOutputs
  ? Array(sendQuote.numberOfChangeOutputs).fill(1)  // All 1s!
  : [];

const outputData = OutputData.createDeterministicData(
  amounts.length,
  wallet.seed,
  sendQuote.keysetCounter,
  keys,
  amounts,  // [1, 1, 1, 1, 1, ...] - placeholder amounts
);
```

---

## Why the Difference?

Send change is unpredictable because:

1. You select proofs that exceed the amount needed (e.g., 1500 sats to pay 1000)
2. The mint pays the Lightning invoice
3. The actual Lightning routing fee is only known after payment
4. Change = `proofs_sent - invoice_amount - actual_lightning_fee`

So you can't precompute change denominations. Instead, Cashu uses **blank outputs** (NUT-08):

1. You send blinded messages with placeholder amount `1`
2. The mint determines actual change after paying the invoice
3. The mint signs the blank outputs with real amounts embedded in the signatures
4. When you call `outputData[i].toProof(signature, keys)`, the amount comes from the mint's signature, not your placeholder

The signatures themselves encode the amounts. The mint essentially says "here's a signed token worth 256 sats" even though you sent a blind message claiming amount `1`.

---

## Summary

| Operation | Amount Known? | What's Stored | OutputData amounts |
|-----------|---------------|---------------|-------------------|
| Receive | Yes (invoice) | `outputAmounts: [512, 256, ...]` | Actual denominations |
| Swap | Yes (calculated) | `outputAmounts.send/change` | Actual denominations |
| Send change | No (depends on LN fee) | `numberOfChangeOutputs: 10` | `[1, 1, 1, ...]` placeholders |