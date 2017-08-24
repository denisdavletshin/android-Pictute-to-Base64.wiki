Welcome to the android-Pictute-to-Base64 wiki!

`val base64 = PictureToBase64().convert(path)`

`
val pictureToBase64 = PictureToBase64()
pictureToBase64.maxWidth = 400 // default 0
pictureToBase64.maxHeight = 400 // default 0
pictureToBase64.crop = pictureToBase64.HORIZONTAL_CROP // default CENTER_CROP
pictureToBase64.compressFormat = pictureToBase64.COMPRESS_PNG // default COMPRESS_JPEG
val base64 = PictureToBase64().convert(path)
`