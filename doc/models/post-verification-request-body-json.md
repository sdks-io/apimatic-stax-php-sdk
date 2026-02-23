
# Post Verification Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PostVerificationRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentMethodId` | `?string` | Optional | - | getPaymentMethodId(): ?string | setPaymentMethodId(?string paymentMethodId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "payment_method_id": "3a64f5ce-e2f7-4809-991e-45ac6e95e0ab",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

