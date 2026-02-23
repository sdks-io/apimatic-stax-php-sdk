
# Post Sms Receipt Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PostSmsReceiptRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `phone` | `?string` | Optional | - | getPhone(): ?string | setPhone(?string phone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "phone": "string",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

