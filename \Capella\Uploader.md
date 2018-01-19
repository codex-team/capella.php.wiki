Upload images to the Capella using cURL.

#### `upload($path)`
| Parameter | Type     | Description |
| --------- | -------- | ----------- |
| `path`    | `string` | Image URL of File path that should be uploaded to the Capella |


Return `stdClass` object if path is valid and Capella is accessible.

| Field     | Description |
| --------- | ----------- |
| `success` | Upload status |
| `message` | Error or success message |
| `id`      | Uploaded image id |
| `url`     | Uploaded image URL |

Throws the [`CapellaException`](\Capella\CapellaException) 
if passed `path` either invalid file link or inaccessible URL 
