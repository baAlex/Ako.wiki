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

____

[1]: https://user-images.githubusercontent.com/6278300/163313300-3123a313-134c-4d04-8c7d-57f64ce5dcb3.png
[2]: https://user-images.githubusercontent.com/6278300/163313563-27de4565-a0c1-4b5b-8fcb-565c1de7caf7.png
[3]: https://user-images.githubusercontent.com/6278300/163313671-b8ff9090-7d1f-4184-ab2f-699d66384c26.png
[4]: https://user-images.githubusercontent.com/6278300/163313720-99c4ea37-5480-42d2-9803-80aa3f6c6aeb.png