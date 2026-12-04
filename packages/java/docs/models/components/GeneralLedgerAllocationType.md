# GeneralLedgerAllocationType

The method used to allocate an order item amount to a general ledger code. `FixedAmount` is a fixed amount, `Percentage` is a percentage of the order item amount, and `Remainder` is what is left after the fixed amounts.

## Example Usage

```java
import com.cvent.models.components.GeneralLedgerAllocationType;

GeneralLedgerAllocationType value = GeneralLedgerAllocationType.FIXED_AMOUNT;
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `FIXED_AMOUNT` | FixedAmount    |
| `PERCENTAGE`   | Percentage     |
| `REMAINDER`    | Remainder      |