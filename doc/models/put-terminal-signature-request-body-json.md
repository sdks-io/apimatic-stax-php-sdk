
# Put Terminal Signature Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PutTerminalSignatureRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `signature` | `?string` | Optional | - | getSignature(): ?string | setSignature(?string signature): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "signature": "string",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

