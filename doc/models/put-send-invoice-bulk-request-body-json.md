
# Put Send Invoice Bulk Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PutSendInvoiceBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `invoiceIds` | `?(string[])` | Optional | - | getInvoiceIds(): ?array | setInvoiceIds(?array invoiceIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "invoice_ids": [
    "b2306869-442a-421c-8b1e-87e1077724fe"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

