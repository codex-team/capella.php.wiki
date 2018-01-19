This class provides methods for applying filters.

#### Properties

| Property | Description |
| -------- | ----------- |
| `id`     | Image id    |
| `url`    | Base image URL |


#### `__constructor($id)`

Set class properties

| Parameter | Type     | Description |
| --------- | -------- | ----------- |
| `id`      | `string` | Image id received from the Capella |

#### `resize($width, $height = null)`

Add _resize_ filter to filters sequence

| Parameter | Type     | Description      |
| --------- | -------- | ---------------- |
| `width`   | `int`    | New image width  |
| `height`  | `int`    | _(optional)_ New image height. If not passed, image will be resized to fit passed width |

Return `CapellaImage` object with added filter

#### `crop($width, $height = null, $left = null, $top = null)`

Add _crop_ filter to filters sequence

| Parameter | Type     | Description      |
| --------- | -------- | ---------------- |
| `width`   | `int`    | Crop width       |
| `height`  | `int`    | _(optional)_ Crop height. If not passed, image will be resized to fit passed width |
| `left`    | `int`    | _(optional)_ X coordinate of top left corner of crop area. If not passed, image will be centred before crop |
| `top`     | `int`    | _(optional)_ Y coordinate of top left corner of crop area. If not passed, image will be centred before crop |

Return `CapellaImage` object with added filter

#### `pixelize($size)`

Add _pixelize_ filter to filters sequence

| Parameter | Type     | Description |
| --------- | -------- | ----------- |
| `size`    | `int`    | Pixels number on the longest side|

Return `CapellaImage` object with added filter

#### `clear()`

Clear filters sequence.

Return `CapellaImage` object with cleared filters

#### `url()`

Return URL to the image with applied filters.

Return `string`