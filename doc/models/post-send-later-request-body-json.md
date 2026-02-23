
# Post Send Later Request Body Json

*This model accepts additional fields of type array.*

## Structure

`PostSendLaterRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sendAt` | `?DateTime` | Optional | - | getSendAt(): ?\DateTime | setSendAt(?\DateTime sendAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "send_at": "2026-02-19T11:30:08.0367268Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

