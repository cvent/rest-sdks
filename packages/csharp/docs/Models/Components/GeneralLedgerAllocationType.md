# GeneralLedgerAllocationType

The method used to allocate an order item amount to a general ledger code. `FixedAmount` is a fixed amount, `Percentage` is a percentage of the order item amount, and `Remainder` is what is left after the fixed amounts.

## Example Usage

```csharp
using Cvent.SDK.Models.Components;

var value = GeneralLedgerAllocationType.FixedAmount;
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `FixedAmount` | FixedAmount   |
| `Percentage`  | Percentage    |
| `Remainder`   | Remainder     |