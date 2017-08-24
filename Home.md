Welcome to the android-Pictute-to-Base64 wiki!

[Homepage](denisdavletshin.com)

## Example

`val base64 = PictureToBase64().convert(path)`

## Options

`maxWidth - default 0 (no max width)`

`maxHeight - default 0 (no max height)`

`crop - crop picture when exceed allowable sizes, default CENTER_CROP (NO_CROP, VERTICAL_CROP, HORIZONTAL_CROP, CENTER_CROP)`

`compressFormat - picture compress format, default COMPRESS_JPEG (COMPRESS_JPEG, COMPRESS_PNG)`

## Example

`val pictureToBase64 = PictureToBase64()`

`pictureToBase64.maxWidth = 400`

`pictureToBase64.maxHeight = 400`

`pictureToBase64.crop = pictureToBase64.HORIZONTAL_CROP`

`pictureToBase64.compressFormat = pictureToBase64.COMPRESS_PNG`

`val base64 = PictureToBase64().convert(path)`