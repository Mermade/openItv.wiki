* Your `productionId` should be in the format `1_9855_0061.001`
* The playlist URL will be `http://old-origin-api.itv.com/playlist/itvonline/{platformId}/{productionId}`
* The `platformId` should be one of:
  * Android
  * Samsung
* You will need to supply a custom HTTP header `hmac` containing a computed token:

## Steps to calculate the `hmac` header token

1. Create a string
2. Set the string to the appropriate [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) value for your platformId
  1. Android: `eKoShKddidoeAn`
  2. Samsung: `aeaKuegnnadnau`
3. Append the `productionId` in the format `1/9855/0061#001`
4. Take the [SHA1](https://en.wikipedia.org/wiki/SHA-1) value of the string
5. Convert to hexadecimal
6. Uppercase the result

The `hmac` token for the above `productionId` on the `Android` platform should be `24B981ADD6D79F94044F362D26F9952BAB11DE63`

An example of calculating the `hmac` token and sending the playlist request in Node.js is in [playlist.js](https://github.com/Mermade/openItv/blob/master/playlist.js). Examples in other languages should be submitted as Pull-Requests or added to the Wiki.
