
# Put Receipt Bulk Method Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PutReceiptBulkMethodRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactionIds` | `?(string[])` | Optional | - | getTransactionIds(): ?array | setTransactionIds(?array transactionIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "c29dcf19-ff14-4e95-840e-aa9ff5c44854"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

