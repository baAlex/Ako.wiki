## Cafe
- From [Rec. ITU-T T.24](https://www.itu.int/net/itu-t/sigdb/genimage/T24-25.htm), 50% resized.
- [Uncompressed][1]: 3932.16 kB (3.9 MB), 1024x1280 px.

| 12:1 (327.74 kB) | 24:1 (163.12 kB) | 48:1 (81.86 kB) |
| ---------------- | ---------------- | --------------- |
| [![cafe-thumb-12](https://user-images.githubusercontent.com/6278300/163314607-5b6d2a36-0825-47ed-921c-bea1bf0bea43.png)][2] | [![cafe-thumb-24](https://user-images.githubusercontent.com/6278300/163314614-4f64cc19-5ae1-47e4-877a-dca7b27df758.png)][3] | [![cafe-thumb-48](https://user-images.githubusercontent.com/6278300/163314619-8096aa3b-1ae7-4c96-ab02-1848dff241b9.png)][4] |

```
convert CAFE.TIF -resize 50% +profile '*' -colorspace sRgb -depth 8 cafe.png
akoenc -r 48 -i cafe.png -o /tmp/cafe-48.ako
akoenc -r 24 -i cafe.png -o /tmp/cafe-24.ako
akoenc -r 12 -i cafe.png -o /tmp/cafe-12.ako
```

## Tractor
- From [UNISI & UNIFI Dataset, University of Siena](http://clem.dii.unisi.it/~vipp/datasets.html), 50% resized.
- [Uncompressed][5]: 12063.74 kB (12 MB), 1632x2464 px.

| 12:1 (973.95 kB) | 24:1 (506.31 kB) | 48:1 (252.05 kB) |
| ---------------- | ---------------- | ---------------- |
| [![tractor-thumb12](https://user-images.githubusercontent.com/6278300/163320662-eb990d27-3d95-4059-8002-dc6426640bd2.png)][6] | [![tractor-thumb24](https://user-images.githubusercontent.com/6278300/163320676-8c24c9dc-fcad-4834-9ff7-575425dc6ef8.png)][7] | [![tractor-thumb48](https://user-images.githubusercontent.com/6278300/163320856-f88460d1-fdd0-4640-add4-9dc67a3b9bdd.png)][8] |

```
convert DSC5634_273.TIF -resize 50% +profile '*' -colorspace sRgb -depth 8 tractor.png
akoenc --verbose -r 48 -i tractor.png -o /tmp/tractor-48.ako
akoenc --verbose -r 24 -i tractor.png -o /tmp/tractor-24.ako
akoenc --verbose -r 12 -i tractor.png -o /tmp/tractor-12.ako
```

____

[1]: https://user-images.githubusercontent.com/6278300/163313300-3123a313-134c-4d04-8c7d-57f64ce5dcb3.png
[2]: https://user-images.githubusercontent.com/6278300/163313563-27de4565-a0c1-4b5b-8fcb-565c1de7caf7.png
[3]: https://user-images.githubusercontent.com/6278300/163313671-b8ff9090-7d1f-4184-ab2f-699d66384c26.png
[4]: https://user-images.githubusercontent.com/6278300/163313720-99c4ea37-5480-42d2-9803-80aa3f6c6aeb.png

[5]: https://user-images.githubusercontent.com/6278300/163320329-2ca14c0c-d75e-4aa2-b2de-aa96a01908a2.png
[6]: https://user-images.githubusercontent.com/6278300/163320344-3241f9b7-5b71-4942-b58d-ef78ffed0e1f.png
[7]: https://user-images.githubusercontent.com/6278300/163320369-2e650566-408a-4999-9a09-2d0d8d7a2ca1.png
[8]: https://user-images.githubusercontent.com/6278300/163320386-249ca30c-3007-4b12-8b9f-026519dce9d7.png
