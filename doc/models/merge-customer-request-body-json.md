
# Merge Customer Request Body Json

*This model accepts additional fields of type array.*

## Structure

`MergeCustomerRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `duplicates` | `?(string[])` | Optional | - | getDuplicates(): ?array | setDuplicates(?array duplicates): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "duplicates": [
    "7d29292f-b705-4d68-91ef-f85dc49a187b"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

