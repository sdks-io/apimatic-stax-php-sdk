
# Post File Request Body

*This model accepts additional fields of type array.*

## Structure

`PostFileRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `file` | `?string` | Optional | - | getFile(): ?string | setFile(?string file): void |
| `tag` | `?string` | Optional | - | getTag(): ?string | setTag(?string tag): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "file": "data:text/plain;name=string;base64,",
  "tag": "string",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

