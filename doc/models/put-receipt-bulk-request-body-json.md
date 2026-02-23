
# Put Receipt Bulk Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PutReceiptBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactionIds` | `?(string[])` | Optional | - | getTransactionIds(): ?array | setTransactionIds(?array transactionIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "f1dc205a-b708-421b-8fb7-db227a386486"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

