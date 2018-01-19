This class provides two basic methods for working with [Capella API](https://github.com/codex-team/capella#readme).
 
 #### `static upload($path)`
 
 Upload an `Image file` or send an `Image URL` to the Capella.
 
| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `path`    | `string` | Image URL of File path that should be uploaded to the Capella |


Return [`CapellaImage`](\Capella\CapellaImage) object if upload was successful.
Otherwise throws the [`CapellaException`](\Capella\CapellaException).  

#### `static image($id)`

Get [`CapellaImage`](\Capella\CapellaImage) object with passed `$id`

| Parameter | Type     | Description |
| --------- | -------- | ----------- |
| `id`      | `string` | Image id received from the Capella |

Return the [`CapellaImage`](\Capella\CapellaImage) object.