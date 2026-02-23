
# Post Credit Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PostCreditRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentMethodId` | `?string` | Optional | - | getPaymentMethodId(): ?string | setPaymentMethodId(?string paymentMethodId): void |
| `total` | `?float` | Optional | - | getTotal(): ?float | setTotal(?float total): void |
| `meta` | `?array` | Optional | - | getMeta(): ?array | setMeta(?array meta): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "payment_method_id": "c00a2852-cac9-48b2-ac7f-7a22243caae6",
  "total": 50.0,
  "meta": {},
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

