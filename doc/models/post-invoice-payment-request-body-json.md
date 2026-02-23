
# Post Invoice Payment Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PostInvoicePaymentRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentMethodId` | `?string` | Optional | - | getPaymentMethodId(): ?string | setPaymentMethodId(?string paymentMethodId): void |
| `applyBalance` | `?bool` | Optional | - | getApplyBalance(): ?bool | setApplyBalance(?bool applyBalance): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "payment_method_id": "00aa237f-4511-4727-b657-6f13f8497a82",
  "apply_balance": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

