# Recorded-order cents reconciliation checks

This standalone Python reference checks the meaning of recorded order fields. It is an original educational worksheet, not production application source and not a marketplace integration. Leon Reed maintains Calculator Toolkit; AI assisted drafting, and the fixtures were independently checked. All numbers are synthetic integer cents.

## The invariant

Separate shipping collected from a buyer from postage paid by a seller. Keep recorded marketplace-remitted tax outside seller receipts. A recorded fee is an input here: this worksheet does not estimate current fees, select a category, or implement a live fee schedule. If an order uses different tax or remittance treatment, do not apply this bounded model without adjusting the fields.

The sample has item 4,500 cents, collected shipping 600, recorded tax 408, recorded fee 789 and postage 520. Buyer total is 5,508, seller receipts before deductions are 5,100 and proceeds after the stated deductions are 3,791. With known item cost 1,800, the arithmetic residual is 1,991. Unknown cost does not mean zero cost; it leaves profit unknown.

## Run the complete check

Save the block below as `recorded_order.py` and run `python recorded_order.py`. It uses the Python standard library only and performs no network request. Successful completion has no output. Assertions test the worked record, missing versus zero cost, a changed tax observation, a negative residual and invalid cent inputs.

```python
def reconcile(item, shipping_collected, recorded_tax, recorded_fee, postage_paid, cost=None):
    fields = [item, shipping_collected, recorded_tax, recorded_fee, postage_paid]
    if any(type(v) is not int or v < 0 for v in fields):
        raise ValueError("Use nonnegative integer cents")
    if cost is not None and (type(cost) is not int or cost < 0):
        raise ValueError("Cost must be unknown or nonnegative cents")
    receipts = item + shipping_collected
    proceeds = receipts - recorded_fee - postage_paid
    return dict(buyer_total=receipts+recorded_tax, receipts=receipts,
                proceeds=proceeds, profit=None if cost is None else proceeds-cost)

assert reconcile(4500,600,408,789,520,1800) == dict(buyer_total=5508,receipts=5100,proceeds=3791,profit=1991)
assert reconcile(4500,600,408,789,520)['profit'] is None
assert reconcile(4500,600,408,789,520,0)['profit'] == 3791
assert reconcile(4500,600,0,789,520)['proceeds'] == 3791
assert reconcile(100,0,0,80,50,40)['profit'] == -70
for bad in [True,1.5,-1]:
    try: reconcile(bad,0,0,0,0)
    except ValueError: pass
    else: raise AssertionError("invalid cents accepted")
```

## Interpret the output

This checks conservation of already recorded values; it cannot predict a payout, a refund adjustment or a marketplace's rate. Missing categories, tax treatment and seller adjustments belong in the source record rather than guessed defaults. Negative residuals are possible and are not silently clamped to zero.

For the separate task of exploring fee inputs in a browser, the [eBay fee calculator](https://calculator-toolkit.com/ebay-fee-calculator/) I maintain is a companion. It is not needed to reproduce these tests. Verify any live scenario against the actual transaction and current official terms.

## Reuse

The original code and explanatory text in this reference may be reused under MIT terms, copyright 2026 Leon Reed. It contains no customer records or private application code. This worksheet is independent of eBay and does not claim marketplace approval, financial advice, tax treatment or measured performance.
